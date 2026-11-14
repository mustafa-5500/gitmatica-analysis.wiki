# LvcCommitChunkCache

> **Software Detailed Documentation:** [LvcCommitChunkCache_SDD.md](./LvcCommitChunkCache_SDD.md)  
> **Source File:** [LvcCommitChunkCache.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcCommitChunkCache.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcCommitChunkCache (Constructor)](#lvccommitchunkcache-constructor)
- [LvcCommitChunkCache (Constructor, capacities)](#lvccommitchunkcache-constructor-capacities)
- [read](#read)
- [stats](#stats)
- [lruMap](#lrumap)
- [Stats (record)](#stats-record)
- [CommitObjectKey (record)](#commitobjectkey-record)
- [See Also](#see-also)


## Usage

`LvcCommitChunkCache` is a package-private, bounded, two-level cache over the chunk payloads stored in one Git repository, used by the restore-oriented tasks so a chunk shared by many commits is decoded only once. `LvcSemanticCheckoutTask.PreparedCheckout` builds one alongside its `Git`/`RevWalk` and reads through it for the whole checkout (preflight comparisons and apply), and `LvcSemanticDiscardTask` builds one in `init()` and reads through it for the discard. The cache borrows the caller's open `Repository` and never closes it; it is not synchronized, so a single instance must stay within the task that created it. Its hit/miss counters are exposed through [`stats`](#stats) purely for the completion diagnostics line.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCommitChunkCache.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

```plantuml
@startuml

'
' Light theme
'

'
' Colors
'
!$color_bg = "#FFFFFF"
!$color_fg = "#000000"
!$color_arrow = "#6b7280"

!$color_primary = "#333333"
!$color_sydd_bg = "#f0f7ff"
!$color_sydd_border = "#a9baccff"
!$color_sydd_main_border = "#2b6cb0"

!$color_srs_bg = "#fffbea"
!$color_srs_border = "#b7791f"

!$color_component_bg = "#e2e8f0"
!$color_component_border = "#4a5568"
!$color_external_component_bg = "#8eb2c0"
!$color_external_component_border = "#355360"

skinparam {
  BackgroundColor $color_bg

  DefaultFontName "Segoe UI"
  DefaultFontColor $color_fg

  ArrowColor $color_arrow
  ArrowFontSize 10
  ArrowFontStyle bold

  RectangleBackgroundColor $color_bg
  RectangleBorderColor $color_primary
  RectangleBorderThickness 2

  ComponentBackgroundColor $color_sydd_bg
  ComponentBorderColor $color_sydd_main_border
  ComponentBorderThickness 2

  ComponentStereotypeFontColor $color_fg
  Shadowing false
}

skinparam rectangle<<ZC>> {
  BackgroundColor $color_bg
  BorderColor $color_primary
  BorderThickness 2
}

skinparam rectangle<<SyDD>> {
  BackgroundColor $color_sydd_bg
  BorderColor $color_sydd_border
  BorderThickness 2
  BorderStyle dashed
}

skinparam rectangle<<SyDDMain>> {
  FontStyle plain
  BackgroundColor $color_sydd_bg
  BorderColor $color_sydd_main_border
  BorderThickness 2
  BorderStyle solid
}

skinparam rectangle<<SRS>> {
  BackgroundColor $color_srs_bg
  BorderColor $color_srs_border
  BorderThickness 2
  BorderStyle solid
}

skinparam rectangle<<SRSMain>> {
  FontStyle plain
  BackgroundColor $color_srs_bg
  BorderColor $color_srs_border
  BorderThickness 2
  BorderStyle solid
}

skinparam component<<External>> {
  BackgroundColor $color_external_component_bg
  BorderColor $color_external_component_border
  BorderThickness 2
  BorderStyle dashed
}


skinparam rectangle<<FileLevel>> {
  BackgroundColor #dbeafe
  BorderColor #2b6cb0
  BorderThickness 2
}
skinparam rectangle<<ClassLevel>> {
  BackgroundColor #eff6ff
  BorderColor #5b7fb6
  BorderThickness 1
}
skinparam component<<FunctionLevel>> {
  BackgroundColor #f8fbff
  BorderColor #6b8bbd
  BorderThickness 1
}

hide stereotype
left to right direction
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcCommitChunkCache.java
skinparam packageStyle rectangle

rectangle "LvcCommitChunkCache.java" <<FileLevel>> as file_LvcCommitChunkCache {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCommitChunkCache {
    component "LvcCommitChunkCache.java::<b>CommitObjectKey()</b>" <<FunctionLevel>> as m_1
    component "LvcCommitChunkCache.java::<b>LvcCommitChunkCache()</b>" <<FunctionLevel>> as m_2
    component "LvcCommitChunkCache.java::<b>Stats()</b>" <<FunctionLevel>> as m_3
    component "LvcCommitChunkCache.java::<b>lruMap()</b>" <<FunctionLevel>> as m_4
    component "LvcCommitChunkCache.java::<b>read()</b>" <<FunctionLevel>> as m_5
    component "LvcCommitChunkCache.java::<b>removeEldestEntry()</b>" <<FunctionLevel>> as m_6
    component "LvcCommitChunkCache.java::<b>stats()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "decode()" as ext_3
cloud "objectRepositoryPath()" as ext_2
cloud "put()" as ext_4
cloud "readCommitFile()" as ext_1

m_2 <--> m_4
m_4 <--> m_6
m_5 --> m_1
m_5 --> ext_1
m_5 --> ext_2
m_5 --> ext_3
m_5 --> ext_4
m_7 --> m_3
@enduml
```

PlantUML sources: [light theme](LvcCommitChunkCache_decomposition_light.puml) · [dark theme](LvcCommitChunkCache_decomposition_dark.puml)

---

## Fields

- `DEFAULT_MAX_COMMIT_ENTRIES` (`int`)  -  Capacity of the per-commit cache: `4096` entries. Used by the one-argument constructor.
- `DEFAULT_MAX_OBJECT_ENTRIES` (`int`)  -  Capacity of the per-object cache: `4096` entries. Used by the one-argument constructor.
- `repository` (`Repository`)  -  Borrowed JGit repository handle; must stay open for the cache's lifetime. Final and null-checked.
- `chunksByCommitObject` (`Map<CommitObjectKey, LvcChunk>`)  -  Access-ordered LRU map keyed by the private `(commitId, objectId)` record; caches "this object as resolved from this commit". Final.
- `chunksByObjectId` (`Map<String, LvcChunk>`)  -  Access-ordered LRU map keyed by object id alone; exploits Git content addressing so the same object decoded through different commits is shared. Final.
- `commitHits` (`int`)  -  Number of [`read`](#read) calls served by `chunksByCommitObject` without touching the repository.
- `objectHits` (`int`)  -  Number of calls that missed the commit-level map but were served by `chunksByObjectId` after the object bytes were read.
- `misses` (`int`)  -  Number of calls that had to decode object bytes into a chunk.

---

## LvcCommitChunkCache (Constructor)

### Signature
```java
LvcCommitChunkCache(Repository repository)
```

### Description
The single-argument constructor used by callers: it delegates to the private bounded constructor with `DEFAULT_MAX_COMMIT_ENTRIES` and `DEFAULT_MAX_OBJECT_ENTRIES`, so both caches hold at most 4096 entries. It applies no policy of its own and does not touch the repository.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository whose objects are read on cache misses; must not be `null`. |

### Returns
`LvcCommitChunkCache` instance.

---

## LvcCommitChunkCache (Constructor, capacities)

### Signature
```java
private LvcCommitChunkCache(Repository repository, int maxCommitEntries, int maxObjectEntries)
```

### Description
The real initializer, kept private so the cache capacities stay an implementation detail: callers can only reach it through the one-argument constructor, which supplies the two constants. It null-checks the repository and creates both maps with [`lruMap`](#lrumap) using the supplied capacities; `read`, `stats`, and the eviction policy are identical regardless of the capacities, so the overload exists only to keep the constructor surface minimal and the defaults in one place.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository used for object reads; must not be `null`. |
| `maxCommitEntries` | `int` | Maximum entries kept in the per-commit cache; also the initial capacity hint (`min(maxCommitEntries, 256)`). |
| `maxObjectEntries` | `int` | Maximum entries kept in the per-object cache. |

### Returns
`LvcCommitChunkCache` instance.

---

## read

### Signature
```java
LvcChunk read(RevCommit commit, String objectId) throws IOException
```

### Description
Resolves a chunk payload through two cache levels. It builds the private key `(commit.getName(), objectId)`, returns the cached chunk and counts a commit hit if present, and otherwise reads the object file from the commit tree with `LvcGitTreeReader.readCommitFile(repository, commit, LvcChunkStore.objectRepositoryPath(objectId))`. A `null` result — the path does not exist in that commit — throws `IOException("Commit " + commit.getName() + " is missing LVC object: " + objectId)`. On success it looks the object id up in the second cache: a hit counts an object hit, a miss decodes with `LvcChunkCodec.decode(bytes)`, stores the decoded chunk, and counts a miss; in both cases the chunk is then stored under the commit/object key.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commit` | `RevCommit` | Commit whose tree is searched; its `getName()` forms half of the cache key. |
| `objectId` | `String` | Chunk object id (`sha256:<hex>`) from the manifest's full hashes; converted to a repository path by `LvcChunkStore.objectRepositoryPath`. |

### Returns
[`LvcChunk`](../model/LvcChunk.md) — the decoded chunk, either from a cache or freshly decoded. Throws `IOException` when the commit does not contain the object or the codec rejects its bytes.

---

## stats

### Signature
```java
Stats stats()
```

### Description
Returns an immutable snapshot of the three counters and the current size of both caches (`chunksByCommitObject.size()`, `chunksByObjectId.size()`). It does not reset the counters and does not touch the LRU ordering, so calling it from a diagnostics path is side-effect free. Used by the checkout and discard tasks when logging their completion line.

### Parameters
None.

### Returns
`Stats` — hit/miss counters plus the live entry counts.

---

## lruMap

### Signature
```java
private static <K, V> Map<K, V> lruMap(int maxEntries)
```

### Description
Factory for the bounded maps: a `LinkedHashMap` with access order enabled (`0.75F` load factor, initial capacity `Math.min(maxEntries, 256)`) and an overridden `removeEldestEntry` that evicts once `size() > maxEntries`. Access order is what makes it an LRU rather than insertion-order cache: every `get` moves the entry to the tail, so the least recently read chunk is evicted first. The anonymous subclass captures `maxEntries` from the factory parameter.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `maxEntries` | `int` | Maximum size before eviction; also bounds the initial capacity to 256. |

### Returns
`Map<K, V>` — an empty access-ordered map bounded to `maxEntries` entries.

---

## Stats (record)

### Signature
```java
record Stats(int commitHits, int objectHits, int misses, int commitEntries, int objectEntries)
```

### Description
Read-only snapshot returned by [`stats`](#stats). It has no compact constructor, so the values are exactly the counters and cache sizes at the moment of the call; `commitEntries` and `objectEntries` are the current LRU sizes and can be below the configured maxima at any time. The record is package-private and its accessors are the implicit component accessors.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitHits` | `int` | Reads served entirely from the per-commit cache. |
| `objectHits` | `int` | Reads that paid for the object file but reused a decoded chunk. |
| `misses` | `int` | Reads that decoded a chunk payload. |
| `commitEntries` | `int` | Current entry count of the per-commit LRU. |
| `objectEntries` | `int` | Current entry count of the per-object LRU. |

### Returns
`Stats` record instance.

---

## CommitObjectKey (record)

### Signature
```java
private record CommitObjectKey(String commitId, String objectId)
```

### Description
Value key for the first-level cache, matching one object id as addressed from one commit's tree. The generated `equals`/`hashCode` compare both components, so entries only collide when the same commit is asked for the same object; the canonical constructor applies no validation, and both components come from non-null sources (`RevCommit.getName()` and the manifest's object id). Declared private because the key is never exposed to callers.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Full hexadecimal commit name from `RevCommit.getName()`, identifying the commit whose tree is searched. |
| `objectId` | `String` | Chunk object id (`sha256:<hex>`) requested from that commit. |

### Returns
`CommitObjectKey` record instance.

---

## See Also

- **Software Detailed Design:** [LvcCommitChunkCache_SDD.md](./LvcCommitChunkCache_SDD.md)
