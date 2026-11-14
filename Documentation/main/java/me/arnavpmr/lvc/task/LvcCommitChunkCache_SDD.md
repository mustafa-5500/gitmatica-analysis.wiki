# LvcCommitChunkCache — Software Detailed Design

> **API Documentation:** [LvcCommitChunkCache.md](./LvcCommitChunkCache.md)  
> **Source File:** [LvcCommitChunkCache.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcCommitChunkCache.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. Constructor (capacities)](#6-constructor-capacities)
- [7. `read()`](#7-read)
- [8. `stats()`](#8-stats)
- [9. `lruMap()`](#9-lrumap)


## Usage

`LvcCommitChunkCache` is created inside an operation that needs to read many chunk payloads from Git history: `LvcSemanticCheckoutTask.PreparedCheckout` constructs one when it opens its `Git`/`RevWalk`, and `LvcSemanticDiscardTask` constructs one in `init()` before resolving the commit. Both keep the cache for the lifetime of the operation and pass it to `LvcSemanticRestoreEngine` (or the preflight comparators) as the chunk reader, so the same instance serves the read-only preflight and the write phase. Because it borrows the repository and only reads immutable `LvcChunk` values, it neither closes the repository nor needs to invalidate anything when the task ends — the whole cache is discarded with the task. It is read from the thread that runs the owning task and is not thread-safe.

---

## 1. Overview

Restoring a semantic site walks two manifests: the current commit's and the target commit's. Both describe chunk payloads by content-addressed object id, and a site that changed little between two versions references mostly the same objects. A naive reader would re-open the commit tree and re-decode every referenced chunk twice — once per commit during preflight, again during apply — even though the bytes are identical. `LvcCommitChunkCache` removes that work with two cache levels that answer different questions:

- `chunksByCommitObject` answers "which chunk does this commit give me for this object id". It is keyed by the private `CommitObjectKey(String commitId, String objectId)` record and is consulted first, avoiding a tree walk entirely on repeat reads.
- `chunksByObjectId` answers "what does this object id decode to". Because Git object ids are content hashes, the same id in two different commits is the same payload, so the decoded `LvcChunk` is shared across commits.

The read path therefore has three outcomes, tracked by the three counters: a commit-cache hit increments `commitHits`; a commit miss followed by an object-cache hit increments `objectHits` after paying for the tree walk and object read; a full miss decodes the bytes, increments `misses`, and fills the object cache. Every successful read then fills the commit cache, so migrating between branches converges to commit hits quickly.

Both maps are bounded at 4096 entries by default and evict in least-recently-used order, which matters because a `LvcChunk` carries a palette, a per-block state-index array, and block-entity/entity lists; the bound keeps a large history walk from growing the heap without limit. The maps hold references only, so evicting a chunk does not invalidate values already handed to callers. `LvcChunk` copies its mutable inputs in its constructor and exposes no mutators, so the same instance can safely be returned from both levels and shared across commits.

Nested types:

- `Stats`  -  package-private `record Stats(int commitHits, int objectHits, int misses, int commitEntries, int objectEntries)` returned by `stats()`; no compact constructor, no constants.
- `CommitObjectKey`  -  private `record CommitObjectKey(String commitId, String objectId)` used only as the first-level map key.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCommitChunkCache.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.task;
```

```java
import me.arnavpmr.lvc.git.LvcGitTreeReader;
import java.io.IOException;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Objects;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
```

- `LvcGitTreeReader`  -  `readCommitFile`, the tree-path lookup that returns `null` for a missing object.
- `IOException`  -  the read signature and the "commit is missing LVC object" failure.
- `LinkedHashMap`, `Map`, `Objects`  -  the access-ordered bounded maps, their interface type, and the repository null check.
- `Repository`, `RevCommit`  -  the borrowed JGit repository and the commit whose tree is read.
- `LvcChunk`  -  the cached value type.
- `LvcChunkCodec`, `LvcChunkStore`  -  payload decoding and the repository-relative object path used for the tree lookup.

---

## 3. Class Declaration

```java
final class LvcCommitChunkCache
{
```

`final` and package-private: a helper with no inheritance or extension point, constructible only from `me.arnavpmr.lvc.task`, and deliberately not exposed as API. It has no superclass beyond `Object`, no interfaces, and no static mutable state (only the two capacity constants); all caching lives in instance fields, so creating a second cache for a second operation is the expected usage and there is nothing to reset between tasks.

---

## 4. Instance Fields

```java
private static final int DEFAULT_MAX_COMMIT_ENTRIES;
private static final int DEFAULT_MAX_OBJECT_ENTRIES;
private final Repository repository;
private final Map<CommitObjectKey, LvcChunk> chunksByCommitObject;
private final Map<String, LvcChunk> chunksByObjectId;
private int commitHits;
private int objectHits;
private int misses;
```

| Field | Type | Description |
|-------|------|-------------|
| `DEFAULT_MAX_COMMIT_ENTRIES` | `int` | `4096` — capacity passed by the one-argument constructor to the per-commit map. |
| `DEFAULT_MAX_OBJECT_ENTRIES` | `int` | `4096` — capacity passed by the one-argument constructor to the per-object map. |
| `repository` | `Repository` | Borrowed repository handle; read in `read()` and never closed here. |
| `chunksByCommitObject` | `Map<CommitObjectKey, LvcChunk>` | First-level access-ordered LRU keyed by `(commit id, object id)`; the only map `read()` queries before touching Git. |
| `chunksByObjectId` | `Map<String, LvcChunk>` | Second-level access-ordered LRU keyed by object id; shares decoded payloads across commits. |
| `commitHits` | `int` | Monotonic count of first-level hits. Incremented in `read()`. |
| `objectHits` | `int` | Monotonic count of second-level hits after a successful object read. |
| `misses` | `int` | Monotonic count of decodes; also the number of object-cache insertions. |

---

## 5. Constructor

```java
LvcCommitChunkCache(Repository repository)
```

The caller-facing constructor, used by the checkout and discard tasks. It delegates immediately to the private capacity-taking constructor with `DEFAULT_MAX_COMMIT_ENTRIES` and `DEFAULT_MAX_OBJECT_ENTRIES`, so both maps are bounded at 4096. It performs no caching policy or I/O itself; passing `null` is caught by the delegated constructor's `Objects.requireNonNull(repository, "repository")`.

---

## 6. Constructor (capacities)

```java
private LvcCommitChunkCache(Repository repository, int maxCommitEntries, int maxObjectEntries)
```

The initializing constructor. It stores `repository` after the null check and creates `chunksByCommitObject = lruMap(maxCommitEntries)` and `chunksByObjectId = lruMap(maxObjectEntries)`. Both maps start empty; counters start at zero. Keeping it private means capacities cannot be chosen from outside the class, which protects the default memory bound; the overload exists only so the one-argument constructor can supply the constants. The capacities are not validated here: a negative value fails inside the `LinkedHashMap` constructor.

---

## 7. `read()`

```java
LvcChunk read(RevCommit commit, String objectId) throws IOException
```

The whole cache protocol in one method:

1. Build `CommitObjectKey(commit.getName(), objectId)` and look it up in `chunksByCommitObject`; on a hit increment `commitHits` and return the cached chunk. No Git access occurs on this path.
2. Read the object through `LvcGitTreeReader.readCommitFile(repository, commit, LvcChunkStore.objectRepositoryPath(objectId))`. `readCommitFile` returns `null` when the path is absent from the commit's tree; in that case throw `IOException("Commit " + commit.getName() + " is missing LVC object: " + objectId)`. This is the failure path for a manifest that references an object the commit does not contain.
3. Look up `objectId` in `chunksByObjectId`. On a hit increment `objectHits`; on a miss decode with `LvcChunkCodec.decode(bytes)`, put the result in the object cache, and increment `misses`.
4. Put the resolved chunk in `chunksByCommitObject` under the key from step 1 and return it.

Both `put` calls go through access-ordered maps, so a returned entry becomes the most recently used and survives longer. Note that the object cache is filled only on decode; an `objectHits` read still refills the commit cache, which is what keeps repeated `(commit, object)` pairs off the Git path.

---

## 8. `stats()`

```java
Stats stats()
```

Builds `new Stats(commitHits, objectHits, misses, chunksByCommitObject.size(), chunksByObjectId.size())`. It is a pure snapshot: no counter reset, no eviction, no cache lookup, so the owning task can log it at any point (the checkout and discard tasks call it once at completion). Because entries can be evicted between reads, the two entry counts are current sizes, not totals, and `commitHits + objectHits + misses` is the total number of `read` calls served.

---

## 9. `lruMap()`

```java
private static <K, V> Map<K, V> lruMap(int maxEntries)
```

Creates the bounded map used for both levels. It is a `LinkedHashMap` constructed with initial capacity `Math.min(maxEntries, 256)`, load factor `0.75F`, and `accessOrder = true`, wrapped in an anonymous subclass that overrides `removeEldestEntry(Map.Entry<K, V> eldest)` to return `size() > maxEntries`. Access order is essential: `get` and `put` move an entry to the tail, so eviction removes the chunk that has gone unread the longest, and the recently used preflight payloads survive into the apply phase. Capping the initial capacity at 256 avoids allocating a large table for a small cache while the eviction threshold still honours the requested maximum.
