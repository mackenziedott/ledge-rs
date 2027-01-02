# Commit-graph cache under `_ledge/gc/`

- **Status:** Draft, for review
- **Date:** 2027-01-02
- **Crates:** `ledge-rs-core` (`gc`, `commit_graph`, `history`, `merge`, `commit`, `refs`, `fsck`, `cache`, `settings`)
- **Issue:** [#414](https://github.com/guarapiche-labs/ledge-rs/issues/414) (`v0.3 ecosystem and catalogs`). Follows Decision 5 of [design 0027](0027-gc-checkpoints.md#the-commit-graph) (`#269`) and builds on designs [0008](0008-path-history.md), [0016](0016-collected-commits.md), [0022](0022-ahead-behind.md), and [ADR 0010](../adr/0010-storage-format-v1.md). (`0029` is reserved by [#422](https://github.com/guarapiche-labs/ledge-rs/pull/422); `0030` by [#427](https://github.com/guarapiche-labs/ledge-rs/pull/427).)

## Problem

Today, every history walk in `ledge-rs-core` follows parents by reading one immutable commit JSON object at a time from `_ledge/commits/<xx>/<id>`:

- [`log`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/commit.rs) reads commits sequentially along the first-parent chain because each parent id is only known after reading its child.
- [`history` / `history_page`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/history.rs) fetches full commit JSONs even for commits that did not change `path`.
- [`merge_base` / `ahead_behind`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/merge.rs) (backing `/compare/{spec}/counts` and the UI Overview, [design 0022](0022-ahead-behind.md)) and `resolve_named_full` (`~N` / `^N` in [`refs.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/refs.rs)) walk parent links sequentially on cold caches.
- [`gc`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/gc.rs) re-reads commit JSONs for all listed commits on every run just to recover `(parents, tree)` (and, for graph maintenance, `generation` and `time_ms`).

On object storage with ~15 ms per GET, walking 500 uncached commits takes seconds of sequential round trips. As recorded in [design 0027](0027-gc-checkpoints.md#the-commit-graph) (Decision 5, `#269`), a sorted binary commit-graph file under `_ledge/gc/` lets ledge answer parent, tree, generation, and timestamp lookups in memory from one cached object while leaving commits and write paths untouched.

## Design

### Storage layout under `_ledge/gc/`

The commit graph is a pure cache stored under `_ledge/gc/`, keeping `FORMAT = 1` ([ADR 0010](../adr/0010-storage-format-v1.md)) and its golden fixtures untouched:

- **Pointer:** `_ledge/gc/commit-graph.json`, updated only by compare-and-swap (`put_if_match` with the previously read `Version` when replacing an existing pointer — even if corrupt or mismatched — and create-if-absent only when no pointer existed):
  ```json
  {
    "format": 1,
    "created_ms": 1798400000000,
    "segment_key": "_ledge/gc/commit-graph/01jxyz….cg",
    "commit_count": 100000,
    "byte_len": 8801076,
    "hash": "<64-char lowercase hex BLAKE3 matching the segment footer>",
    "updated_ms": 1798486400000
  }
  ```
  `created_ms` is copied from `RepoConfig.created_ms` so a graph from a deleted-and-recreated or restored repository is rejected.
- **Unreferenced-segment tracking:** `_ledge/gc/commit-graph-dead.json` (updated by CAS during non-dry-run `gc`, mirroring `dead-tokens.json` in `gc.rs`) records first-seen-unreferenced timestamps for `.cg` objects so `opts.grace` is measured from **when a segment became unreferenced**, never from its creation time.
- **Immutable segment:** `_ledge/gc/commit-graph/<ulid>.cg`, written *before* moving the pointer.
- **Absent pointer is normal:** a repository before its first `gc` (including the `format_v1` golden fixture) has no `_ledge/gc/commit-graph.json` and is completely healthy.

#### Pointer validation rules

Before opening `segment_key`, readers and `fsck` validate:

- valid JSON decoding into `CommitGraphPointer`;
- `format == 1` (if `format > 1`, readers fall back silently and `gc` does **not** overwrite the pointer during rolling upgrades; see *Safety, failure modes, and `fsck`*);
- `created_ms == RepoConfig.created_ms`;
- `segment_key` is strictly under `_ledge/gc/commit-graph/` with a single `<ulid>.cg` filename component (no `..`, no extra `/`, never fetching an arbitrary key);
- `hash` is 64-character lowercase hex;
- `commit_count >= 1` and `commit_count <= 0x7FFF_FFFE`;
- `byte_len` matches the actual object size (checked via `Store::get_stream` metadata or `head` **before** buffering bytes into memory), the decoded header/table equation, and `hash` matches the segment footer BLAKE3.

### Binary segment format

All integers are little-endian. Parsing uses pure slice indexing with `#![forbid(unsafe_code)]`.

#### Header (1,044 bytes)

| Offset | Field | Type | Rule |
| ---: | --- | --- | --- |
| 0 | `magic` | `[u8; 4]` | Must equal `b"LDCG"` |
| 4 | `version` | `u32` | Must equal `1` |
| 8 | `flags` | `u32` | Must equal `0` (reserved) |
| 12 | `count` | `u32` | Number of commit records (`1..=0x7FFF_FFFE`) |
| 16 | `extra_parents_count` | `u32` | Number of entries in the extra-parents table (`<= 0x7FFF_FFFE`) |
| 20 | `fanout` | `[u32; 256]` | Cumulative count of commits whose first ID byte `<= i`; monotonic non-decreasing, `fanout[255] == count`, and verified against actual `records[i].id[0]` counts during decode |

The 256-entry fanout table narrows binary search over the sorted commit records to a ~1/256th slice in O(1).

#### Commit table (`count * 88` bytes)

Records are strictly sorted by the 32-byte `CommitId` (no duplicates).

| Offset | Field | Type | Rule |
| ---: | --- | --- | --- |
| 0 | `id` | `[u8; 32]` | Raw `CommitId` bytes |
| 32 | `tree` | `[u8; 32]` | Raw root `TreeId` bytes |
| 64 | `generation` | `u64` | Commit generation (`>= 1`) |
| 72 | `time_ms` | `i64` | Commit timestamp, Unix milliseconds |
| 80 | `parent1_idx` | `u32` | `NO_PARENT` (`0x7FFF_FFFF`) for root commits, else `parents[0]` index (`< count`) |
| 84 | `parent2_or_extra` | `u32` | See encoding below |

`parent1_idx` / `parent2_or_extra` validity rules (unambiguous because `count <= 0x7FFF_FFFE` and `extra_parents_count <= 0x7FFF_FFFE`):

- If `parent1_idx == NO_PARENT`: `parent2_or_extra` **must** also equal `NO_PARENT` (0-parent root commit).
- If `parent1_idx < count`:
  - `parent2_or_extra == NO_PARENT`: 1-parent commit.
  - `parent2_or_extra < count` (bit 31 = `0`): 2-parent merge holding `parents[1]` index directly.
  - `parent2_or_extra` in `count..0x7FFF_FFFF` (bit 31 = `0`): **invalid** (rejected).
  - Bit 31 = `1` (`0x8000_0000 | offset`, `offset < extra_parents_count`): octopus merge with `>= 3` parents; `parents[1..]` start at `extra_parents[offset]`.

#### Extra-parents table (`extra_parents_count * 4` bytes)

Sequence of `u32` commit indices for `parents[1..]` of commits with 3 or more parents. Every entry has index `val & 0x7FFF_FFFF < count`. The final parent in each run has bit 31 set (`0x8000_0000 | idx`).

To prevent ambiguous encodings and quadratic-time DoS during validation or walks, extra-parents runs must be:

- of length `>= 2` (so bit 31 is clear on the first entry and set on the last entry; 2-parent merges use `parent2_or_extra` inline),
- **disjoint and contiguous** in commit-table order (`offset` equals the running cursor starting at `0`), and
- consuming **exactly** `extra_parents_count` entries by the end of the commit table (no unreferenced trailing bytes).

This guarantees validation runs in strict O(`count + extra_parents_count`) time.

#### Footer (32 bytes)

BLAKE3 digest computed over `header || records || extra_parents`.

#### Exact length check (checked `u64` arithmetic)

Before slicing or allocating, compute using checked `u64` arithmetic:

```text
expected = 1044u64
    .checked_add((count as u64).checked_mul(88)?)?
    .checked_add((extra_parents_count as u64).checked_mul(4)?)?
    .checked_add(32)?;
```

Reject if `expected != actual_len as u64` (preventing overflow on 32-bit targets and rejecting legal-looking `u32` counts that exceed the file).

#### Ancestry-closure and generation invariants

- **Ancestry closure:** A commit is written to the segment only if all of its parents are also in the segment and valid. Any commit with a missing/corrupt parent, `generation == 0`, or inconsistent generation (`generation != 1 + max(parent.generation)`, `1` for roots, matching `fsck.rs`) is omitted along with all of its descendants, so every stored parent index is total (`< count`) and reads fall back cleanly to `commit_info(id)`.
- **Generation & acyclicity check on decode:** Every commit `i` must satisfy `records[i].generation == 1 + max(records[p].generation for p in parents(i))` (with `generation == 1` for root commits). This simultaneously proves the encoded graph is acyclic and matches `model.rs` / `fsck.rs`.

#### Storage footprint

| Commits | Segment size (approx., no octopus merges) |
| ---: | ---: |
| 10,000 | ~0.88 MB |
| 100,000 | ~8.8 MB |
| 1,000,000 | ~88 MB |

### How `gc` builds and maintains the graph

Writers (`commit`, `merge`, `commit_changes`, `revert`) never read or write `_ledge/gc/commit-graph*`, so there is zero write-path contention.

1. `gc` reads `_ledge/gc/commit-graph.json` (retaining its `Version` if present). If the pointer reports `format > 1` (written by a newer `ledge` during a rolling upgrade), `gc` logs a warning and leaves the pointer and segments untouched. Otherwise, if valid, it loads the segment.
2. When building `CommitLinks` for listed commits under `_ledge/commits/` (extended to carry `generation` and `time_ms` alongside `(parents, tree)`), `gc` reuses entries from the valid loaded graph and calls `commit_info(id)` (at `SCAN_CONCURRENCY`, widened to `pub(crate)`) only for commits absent from the graph.
3. `gc` computes the ancestry-closed set of valid commits (excluding corrupt commits, missing parents, and invalid generations, and transitively their descendants).
4. If `dry_run` is `false` and the new ancestry-closed set is non-empty (`count >= 1`) and differs from the loaded valid graph (or the previous pointer/segment was missing, corrupt, or had a mismatched `created_ms`):
   - build a new sorted immutable `.cg` segment;
   - write `_ledge/gc/commit-graph/<ulid>.cg` *before* updating the pointer;
   - update `_ledge/gc/commit-graph.json` via `put_if_match` with the previously read `Version` (or create-if-absent if no pointer existed).
   - Comparing the ancestry-closed sets (rather than checking whether any ungraphed key exists under `_ledge/commits/`) prevents infinite rebuild loops when an unreachable commit is permanently corrupt or missing a parent.
   - Transient graph-write errors log `tracing::warn!` and do not abort `gc`'s primary deletions.
5. If two `gc` runs race on the pointer CAS, the loser abandons its pointer update; its deletions remain correct, and its unreferenced `.cg` segment is tracked and cleaned up later.
6. **Unreferenced segment cleanup (after step 4):** `gc` re-reads `_ledge/gc/commit-graph.json` immediately before cleanup. If reading/decoding returns a non-`NotFound` error (or reports `format > 1`), cleanup is skipped. Otherwise, any `.cg` file under `_ledge/gc/commit-graph/` that is neither the currently pointed-to segment nor the segment just written in step 4 is recorded in `_ledge/gc/commit-graph-dead.json` with its first-seen-unreferenced timestamp (`now_ms`), and deleted only once `now_ms - first_seen_ms >= opts.grace`. Live segments are never deleted immediately after replacement even if they were written more than `opts.grace` ago.
7. When `opts.dry_run` is `true`, `gc` never writes or deletes graph files or `commit-graph-dead.json`.
8. **Retired commits ([design 0016](0016-collected-commits.md)):** Retired commit JSONs remain immutable under `_ledge/commits/`. `gc` still excludes retired IDs via `gc_retired_set` when retiring unreachable trees, and graph entries never bypass `is_retired` checks on ref writers.

### In-memory caching and resource bounds

- **Pointer cache:** `Repository::Inner` keeps a lightweight pointer cache `Mutex<Option<(Instant, Option<CommitGraphPointer>)>>` refreshed every `SETTINGS_TTL` (10 s), mirroring `protection` in [`repo.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo.rs). Cleared by `destroy()` and `forget_cached_settings()` in [`settings.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/settings.rs).
- **Shared byte-bounded [`Cache`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/cache.rs):** `CommitGraph` stores the validated raw `Bytes` directly (no duplicate parsed `Vec` allocation), so its decoded weight is simply `byte_len + ENTRY_OVERHEAD` (noting `moka` saturates weights at `u32::MAX`). Stored in the shared `Cache` keyed by `(ns, hash)`.
- **Oversized-graph guard:** Using `Cache::max_bytes` (via `stats().max_bytes` or a `pub(crate)` getter), if `ptr.byte_len > max_bytes / 2`, readers skip loading it whole. During load, readers use `Store::get_stream` (or `head`) and reject if the actual object length exceeds `max_bytes / 2` before buffering, preventing a tampered `ptr.byte_len` from causing OOM. Fanout-indexed HTTP range reads for very large graphs are left as a follow-up.
- **Single-flight loading and negative caching:** Cold loads serialize behind a `tokio::sync::Mutex` with a double-checked `Cache` lookup so concurrent readers issue only 1 GET per `(ns, hash)`. Failed loads (missing, corrupt, oversized) are negatively cached alongside the pointer cache entry until the next `SETTINGS_TTL` refresh, avoiding repeated GET storms against a damaged segment.
- **Per-operation snapshot:** Each read operation snapshots `Option<Arc<CommitGraph>>` once at entry to avoid per-hop locking and mixing segments mid-walk.

### Accelerated read paths

Every reader treats the graph as an optional hint and falls back seamlessly to `commit_info(id)` whenever a commit is missing from the graph or the graph is unavailable/invalid:

- **`merge_base` / `merge_base_with` and `ahead_behind`** (`merge.rs`; `relation::ahead_behind` is already generic over `links: F`): resolve `(generation, parents)` from the snapshotted `CommitGraph` in memory (after checking `pending` in `merge_base_with`), fetching `commit_info(id)` only for commits absent from the graph.
- **`resolve_named_full` (`~N` / `^N`)** (`refs.rs`): walk parent indices in memory; fall back to `commit_info(id)` for commits newer than the graph.
- **`log(ref, limit)`** (`commit.rs`): walk any ungraphed tip commits serially via `commit_info(id)` until hitting a commit present in the graph, then walk the graph in memory to collect the remaining `CommitId`s (up to `limit`) with zero sequential hops and fetch their full `Commit` JSONs concurrently with `buffered(SCAN_CONCURRENCY)` (preserving order without re-sorting).
- **`history` / `history_page`** (`history.rs`): look up `tree` and `parent` from the graph whenever available (checking the graph for `parent` even when `id` itself is ungraphed), and call `commit_info(id)` only for commits where `path_changed(...)` returns `true`.
- **`gc`** (`gc.rs`): reuse `(parents, tree, generation, time_ms)` from the loaded graph instead of re-reading already-graphed commit JSONs.

### Safety, failure modes, and `fsck`

| Case | Read path | `fsck` |
| --- | --- | --- |
| No `_ledge/gc/commit-graph.json` | Fallback to `commit_info` | Healthy (no problem) |
| Corrupt pointer JSON, invalid `segment_key`, or `ptr.commit_count`/`byte_len`/`hash` mismatch | `tracing::warn!`, negative-cached, fallback | Reports `CommitGraphCorrupt` |
| Missing `.cg` segment | `tracing::warn!`, negative-cached, fallback | Re-reads pointer (retries if pointer moved); reports `CommitGraphCorrupt` only if still missing |
| Truncated/bit-flipped `.cg` segment or tampered `byte_len` | Rejected before buffering if oversized; else `tracing::warn!`, fallback | Reports `CommitGraphCorrupt` |
| Invalid magic/flags, bad fanout (or mismatch vs records), unsorted IDs, invalid `parent1_idx`/`parent2_or_extra`, invalid extra-parents run, or `generation != 1 + max(parent.generation)` | `tracing::warn!`, negative-cached, fallback | Reports `CommitGraphCorrupt` |
| Unknown format `version` / `format > 1` (rolling upgrade) | `tracing::warn!`, fallback (`gc` leaves pointer untouched) | Logs warning (does not report corrupt for newer format) |
| `created_ms` mismatch (recreated/restored repo) | `tracing::warn!`, fallback | Reports `CommitGraphCorrupt` |
| Graphed commit disagrees with stored `Commit` (`parents`, `tree`, `generation`, `time_ms`) | N/A (not re-checked on read) | Reports `CommitGraphCorrupt` for reachable commits checked during `fsck` |
| Concurrent `gc` pointer CAS race | Always points to a valid immutable segment | Healthy |
| Crash after writing `.cg`, before pointer CAS | Old pointer stays active; orphan `.cg` tracked and cleaned after `opts.grace` from first-seen-unreferenced | Healthy |
| Commits newer than graph | Seamless fallback to `commit_info(id)` | Healthy |
| Retired commits ([design 0016](0016-collected-commits.md)) | Ref writers still check `is_retired`; graph never bypasses it | Healthy |

**`fsck` integration:** [`fsck`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/fsck.rs) bypasses `Cache`, reads `_ledge/gc/commit-graph.json` (if present) and its referenced `.cg` segment (stream-checking `byte_len` and BLAKE3 up to a dedicated safety cap, or skipping with a warning if over that cap), runs full structural validation, and cross-checks reachable graphed commits against the real `Commit` records it already loads. If a segment is missing, `fsck` re-reads `commit-graph.json` once to rule out a concurrent `gc` swap before reporting `ProblemKind::CommitGraphCorrupt` (`"commit-graph-corrupt"`). `ALL_KINDS` in `fsck.rs` grows from 12 to 13 entries.

**SemVer note:** `ProblemKind` is currently exhaustive in `0.1.x` (planned to become `#[non_exhaustive]` in `#386` for `0.2.0`). Adding `ProblemKind::CommitGraphCorrupt` is therefore a breaking change (`feat(core)!:`) unless it lands after `#386`.

### Tests planned for implementation

- **Equivalence on random DAGs** (linear, branches, 2-parent merges, octopus merges, multiple roots, resets, newer ungraphed commits on top of graphed tips): `log`, `history_page`, `merge_base`, `ahead_behind`, `resolve` (`~N` / `^N`), and `gc` return identical results with and without the commit graph.
- **Request-count and concurrency tests:** on a 500-commit linear history after `gc`:
  - `merge_base`, `ahead_behind`, and `resolve("main~400")` perform 0 commit-JSON GETs (2 GETs cold: pointer + segment; 0 warm).
  - `log("main", 100)` executes commit-JSON GETs concurrently (verified with an in-flight counter asserting peak concurrency > 1), including when 1–2 ungraphed commits sit on top of the graphed tip.
  - `history` on a rarely changed path skips commit JSONs for non-matching commits (and uses the graph for `parent` even when `id` is ungraphed).
  - A second `gc` reads 0 already-graphed commit JSONs and skips rewriting when the ancestry-closed set is unchanged (even if an unreachable corrupt commit exists under `_ledge/commits/`).
- **Binary validation & corruption tests:** bit-flips in pointer, header, fanout, record, extra-parents, and footer; corrupt pointer JSON; tampered `byte_len` smaller than actual object; bad `segment_key` (`../`); invalid `parent1_idx`/`parent2_or_extra` combos; 1-entry, overlapping, and non-terminating extra-parents runs; `count * 88` overflow; fanout-vs-record mismatch; invalid `generation` omission without infinite rebuild; unknown newer `format > 1` left untouched by `gc`; `created_ms` mismatch.
- **Lifecycle & race tests:** concurrent `gc` runs, crash before pointer CAS, segment replacement while a segment is >`grace` old (verifying active/recently-replaced segments survive until `grace` elapses *since becoming unreferenced*), concurrent `fsck` during pointer swap, negative caching on corrupt segment, and `destroy()`/`forget_cached_settings()` clearing the pointer cache.
- **Oversized-graph & `Cache` tests:** segment larger than `Cache::max_bytes / 2` is skipped without buffering or evicting the cache; inserting a graph near `max_bytes / 2` into a full cache retains it without thrashing; concurrent cold reads coalesce to 1 GET.
- **`format_v1` golden fixture:** remains unmodified and green.

## Alternatives considered

- **Storing full `Commit` metadata (messages, authors, signatures) in the graph:** Bloats the file with variable-length text and slows `merge_base` / `ahead_behind`. Fixed-width 88-byte records plus parallel `commit_info` fetches in `log` keep the segment compact and fast.
- **Split / incremental commit-graph chains (like Git split commit-graph or design 0027's delta segments):** Adds cross-segment index translation and chain-management complexity. A single immutable `.cg` segment is <9 MB at 100k commits; split chains can be introduced in `version = 2` if repos grow past ~1M commits.
- **Updating the graph on every commit/merge:** Turns `_ledge/gc/commit-graph.json` into a single-key CAS hotspot for writers. `gc`-only rebuilds keep write paths lock-free.
- **Parquet format:** Rejected for the same reasons as [design 0027](0027-gc-checkpoints.md) Decision 1 (keeps Arrow out of `ledge-rs-core`; random hashes do not compress).
- **Inline 32-byte parent `CommitId`s instead of `u32` indices:** Inflates each record from 88 to 152 bytes (+73%) and replaces O(1) slice indexing per hop with O(log N) binary search.
- **Weak generation check (`parent.generation < child.generation`) instead of exact `== 1 + max(...)`:** Weak check proves acyclicity but allows silently wrong generation numbers; checking exact `==` matches `model.rs` and `fsck.rs` at zero extra cost.

## Open questions (for Gian)

1. **Single segment vs split/delta chain:** Confirm starting with one immutable `.cg` segment rebuilt by `gc` (`version = 1`), leaving split chains for a future `version = 2` if commit counts exceed ~1M.
2. **Sequencing with `#269` (GC checkpoints):** Confirm whether `#414` can be implemented independently after `#420` merges (sharing the `_ledge/gc/` pointer + immutable segment conventions) or should wait for `#269` Part 2.
3. **`ProblemKind::CommitGraphCorrupt` and `0.2.0`:** Confirm adding `ProblemKind::CommitGraphCorrupt` alongside or after `#386` makes `ProblemKind` `#[non_exhaustive]`.
4. **Oversized-graph policy:** Confirm storing raw validated `Bytes` inside the shared `Cache` and skipping whole-file loading when `byte_len > Cache::max_bytes / 2`.
5. **Directory naming symmetry:** `0027` uses plural `_ledge/gc/checkpoints/`; confirm whether singular `_ledge/gc/commit-graph/` is fine or plural `_ledge/gc/commit-graphs/` is preferred.

## Sources

No lakeFS material is involved.

| Source | Accessed | What it informed |
| --- | --- | --- |
| [Git `commit-graph` format](https://git-scm.com/docs/commit-graph-format) | 2027-01-02 | Sorted OID fanout table, fixed-width records, generation numbers, extra-parents table idea |
| [Design 0027](0027-gc-checkpoints.md) (Decision 5, `#269`) | 2027-01-02 | `_ledge/gc/` layout, crash-safe pointer-last writes, GC ownership, no-Parquet decision |
| Designs [0008](0008-path-history.md), [0016](0016-collected-commits.md), [0022](0022-ahead-behind.md); [ADR 0010](../adr/0010-storage-format-v1.md) | 2027-01-02 | Path history, retired-commit safety, generation-based `ahead_behind`, `FORMAT = 1` compatibility |
| `ledge-rs-core`: [`gc.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/gc.rs), [`history.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/history.rs), [`relation.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/relation.rs), [`merge.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/merge.rs), [`commit.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/commit.rs), [`refs.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/refs.rs), [`fsck.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/fsck.rs), [`cache.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/cache.rs), [`settings.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/repo/settings.rs), [`store.rs`](https://github.com/guarapiche-labs/ledge-rs/blob/main/crates/ledge-rs-core/src/store.rs) | 2027-01-02 | Current walk sites, `dead-tokens.json` grace semantics, `Cache` budget, `Store::get_stream`, `ProblemKind`, `RepoConfig.created_ms` |

- [x] I did not consult lakeFS source code (any version) for this design.
