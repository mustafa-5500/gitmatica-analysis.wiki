# LvcSemanticMergeEngine

> **Software Detailed Documentation:** [LvcSemanticMergeEngine_SDD.md](./LvcSemanticMergeEngine_SDD.md)  
> **Source File:** [LvcSemanticMergeEngine.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcSemanticMergeEngine.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticMergeEngine (Constructor)](#lvcsemanticmergeengine-constructor)
- [merge](#merge)
- [chooseManifestMetadata](#choosemanifestmetadata)
- [mergeSite](#mergesite)
- [resolvedSite](#resolvedsite)
- [mergeChunkRef](#mergechunkref)
- [resolveChunkRef](#resolvechunkref)
- [chooseSameTrackedRef](#choosesametrackedref)
- [mergeChunkContent](#mergechunkcontent)
- [choosePayload](#choosepayload)
- [chooseEntityPayload](#chooseentitypayload)
- [canonicalState](#canonicalstate)
- [trackedPayloadEquals](#trackedpayloadequals)
- [entityPayloadEquals](#entitypayloadequals)
- [compatibleChunks](#compatiblechunks)
- [payloadsByMaskIndex](#payloadsbymaskindex)
- [sameRefs](#samerefs)
- [chunkRef](#chunkref)
- [sitesById](#sitesbyid)
- [See Also](#see-also)


## Usage

`LvcSemanticMergeEngine` performs the three-way semantic merge that turns two LVC branches plus their merge base into one merged `LvcManifest`. It is a package-private static utility: the entry point is `merge`, which [`LvcBranchMergeOps`](./LvcBranchMergeOps.md) calls with the base, current, and source commits and an optional [`LvcBranchMergeConflictResolution`](./LvcBranchMergeConflictResolution.md). Callers must supply an open JGit `Repository` for `repositoryDirectory`; the usual flow calls `merge` once with a null resolution to detect the first conflict, then again with the user's resolution. The same source file also declares the package-private records `LvcSemanticMergeResult`, `LvcMergeSiteResult`, `LvcMergeChunkResult`, `LvcMergeChunkRef`, and `LvcMergeBlockPayload`, whose components are read through implicit record accessors and described in the SDD.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticMergeEngine.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcSemanticMergeEngine.java
skinparam packageStyle rectangle

rectangle "LvcSemanticMergeEngine.java" <<FileLevel>> as file_LvcSemanticMergeEngine {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticMergeEngine {
    component "LvcSemanticMergeEngine.java::<b>LvcMergeBlockPayload()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticMergeEngine.java::<b>LvcMergeChunkRef()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticMergeEngine.java::<b>LvcMergeChunkResult()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticMergeEngine.java::<b>LvcMergeSiteResult()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticMergeEngine.java::<b>LvcSemanticMergeEngine()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticMergeEngine.java::<b>LvcSemanticMergeResult()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticMergeEngine.java::<b>blockEntityNbt()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticMergeEngine.java::<b>canonicalState()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticMergeEngine.java::<b>chooseEntityPayload()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticMergeEngine.java::<b>chooseManifestMetadata()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticMergeEngine.java::<b>choosePayload()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticMergeEngine.java::<b>chooseSameTrackedRef()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticMergeEngine.java::<b>chunkRef()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticMergeEngine.java::<b>compatibleChunks()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticMergeEngine.java::<b>entityPayloadEquals()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticMergeEngine.java::<b>merge()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticMergeEngine.java::<b>mergeChunkContent()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticMergeEngine.java::<b>mergeChunkRef()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticMergeEngine.java::<b>mergeSite()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticMergeEngine.java::<b>payloadsByMaskIndex()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticMergeEngine.java::<b>resolveChunkRef()</b>" <<FunctionLevel>> as m_21
    component "LvcSemanticMergeEngine.java::<b>resolvedSite()</b>" <<FunctionLevel>> as m_22
    component "LvcSemanticMergeEngine.java::<b>sameRefs()</b>" <<FunctionLevel>> as m_23
    component "LvcSemanticMergeEngine.java::<b>sitesById()</b>" <<FunctionLevel>> as m_24
    component "LvcSemanticMergeEngine.java::<b>trackedPayloadEquals()</b>" <<FunctionLevel>> as m_25
  }
}

cloud "BlockEntityRecord()" as ext_18
cloud "LvcManifest()" as ext_16
cloud "LvcMergeConflictException()" as ext_6
cloud "blockEntities()" as ext_29
cloud "blockState()" as ext_2
cloud "blockStateAtTrackedOrdinal()" as ext_31
cloud "canonicalNbt()" as ext_12
cloud "canonicalTrackedBlockState()" as ext_1
cloud "debug()" as ext_4
cloud "encode()" as ext_5
cloud "encodeHashContent()" as ext_20
cloud "encodeStorageBytes()" as ext_24
cloud "encodeTrackedContent()" as ext_22
cloud "ensureObject()" as ext_25
cloud "ensureSiteObjects()" as ext_27
cloud "entities()" as ext_3
cloud "fromTrackedContent()" as ext_19
cloud "id()" as ext_14
cloud "index()" as ext_30
cloud "objectId()" as ext_21
cloud "of()" as ext_26
cloud "put()" as ext_28
cloud "readChunk()" as ext_17
cloud "readCommitManifest()" as ext_13
cloud "sizeX()" as ext_8
cloud "sizeY()" as ext_9
cloud "sizeZ()" as ext_10
cloud "trackedHashesForComparison()" as ext_7
cloud "trackedMask()" as ext_11
cloud "withHashRefs()" as ext_15
cloud "writeObjectIfMissing()" as ext_23

m_1 <--> m_7
m_8 --> ext_1
m_8 --> ext_2
m_9 --> ext_3
m_9 <--> m_15
m_9 --> ext_4
m_10 --> ext_5
m_10 --> ext_6
m_11 <--> m_25
m_11 --> ext_4
m_11 <--> m_8
m_11 <--> m_7
m_11 --> ext_6
m_13 --> ext_7
m_13 --> m_2
m_14 --> ext_8
m_14 --> ext_9
m_14 --> ext_10
m_14 --> ext_11
m_15 --> ext_12
m_16 --> ext_13
m_16 <--> m_10
m_16 <--> m_24
m_16 <--> m_19
m_16 --> ext_14
m_16 --> ext_15
m_16 --> m_6
m_16 --> ext_16
m_17 --> ext_17
m_17 <--> m_14
m_17 <--> m_21
m_17 <--> m_20
m_17 --> ext_11
m_17 <--> m_9
m_17 <--> m_11
m_17 --> ext_2
m_17 <--> m_7
m_17 --> ext_18
m_17 --> ext_19
m_17 --> ext_8
m_17 --> ext_9
m_17 --> ext_10
m_17 --> ext_20
m_17 --> ext_21
m_17 --> ext_22
m_17 --> ext_23
m_17 --> ext_24
m_17 --> ext_4
m_17 --> m_2
m_18 --> ext_25
m_18 --> m_3
m_18 <--> m_21
m_18 <--> m_12
m_18 <--> m_17
m_19 --> m_4
m_19 --> ext_26
m_19 --> ext_27
m_19 --> ext_7
m_19 <--> m_23
m_19 <--> m_22
m_19 --> ext_14
m_19 <--> m_13
m_19 <--> m_18
m_19 --> ext_28
m_20 --> ext_11
m_20 --> ext_29
m_20 --> ext_28
m_20 --> ext_30
m_20 --> ext_12
m_20 <--> m_1
m_20 --> ext_31
m_21 --> ext_6
m_21 --> ext_25
m_21 --> m_3
m_22 --> ext_6
m_22 --> ext_27
m_22 --> m_4
m_22 --> ext_26
m_22 --> ext_7
m_23 --> ext_7
m_24 --> ext_28
m_24 --> ext_14
m_25 <--> m_8
m_25 <--> m_7
@enduml
```

PlantUML sources: [light theme](LvcSemanticMergeEngine_decomposition_light.puml) · [dark theme](LvcSemanticMergeEngine_decomposition_dark.puml)

---

## LvcSemanticMergeEngine (Constructor)

### Signature
```java
private LvcSemanticMergeEngine()
```

### Description
Private no-op constructor that prevents instantiation; every operation of the class is static.

### Parameters
None.

### Returns
`LvcSemanticMergeEngine` instance.

---

## merge

### Signature
```java
static LvcSemanticMergeResult merge(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws IOException
```

### Description
Performs the three-way semantic merge of two LVC branches: it reads the three commit manifests, selects manifest metadata, merges each site's chunk references, and returns the merged manifest plus the number of chunks that went through content merging. Chunk objects selected or produced along the way are materialized under `repositoryDirectory/objects` so the caller can immediately write the manifest and hash indexes. Unresolved conflicts are thrown as [`LvcMergeConflictException`](./LvcMergeConflictException.md); missing manifests, missing objects, and I/O failures surface as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | LVC Git working-tree root; merged chunk objects are written below `objects/` here, and packed objects are looked up here first. |
| `repository` | `Repository` | Open JGit repository for the same working tree; used to read commit manifests and chunk files. The caller owns its lifecycle. |
| `baseCommit` | `RevCommit` | Merge-base commit; must not be null and must contain `lvc.json`. |
| `currentCommit` | `RevCommit` | Target-branch tip; the `YOURS` side of every conflict. |
| `sourceCommit` | `RevCommit` | Branch being merged; the `INCOMING` side. |
| `conflictResolution` | `@Nullable LvcBranchMergeConflictResolution` | Optional side selection applied at every conflict; null makes the first conflict abort the merge. |

### Returns
`LvcSemanticMergeResult`  -  the merged manifest and the total count of chunks treated as merged.

---

## chooseManifestMetadata

### Signature
```java
private static LvcManifest chooseManifestMetadata(LvcManifest baseManifest, LvcManifest currentManifest, LvcManifest sourceManifest, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws LvcMergeConflictException
```

### Description
Chooses which side supplies manifest-level metadata by comparing the JSON produced by `LvcManifestJsonCodec.encode` for base, current, and source. The encoding covers `format`, `name`, and each site's `id`, `name`, `dimension`, `regions`, and `hash_index`, but not the hash maps or `content`, so a change limited to chunk refs never conflicts here and site membership changes do. Equal current/source returns current, an unchanged current adopts source, an unchanged source keeps current; anything else raises `MANIFEST_METADATA` unless the resolution selects `BASE`, `INCOMING`, or `YOURS`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `baseManifest` | `LvcManifest` | Manifest read from the merge base. |
| `currentManifest` | `LvcManifest` | Manifest read from the target branch tip. |
| `sourceManifest` | `LvcManifest` | Manifest read from the branch being merged. |
| `conflictResolution` | `@Nullable LvcBranchMergeConflictResolution` | Optional side selection used only when all three JSON encodings differ. |

### Returns
Chosen `LvcManifest`; its `sites()` list orders the merge and its `format` and `name` seed the result.

---

## mergeSite

### Signature
```java
private static LvcMergeSiteResult mergeSite(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, @Nullable LvcManifest.Site baseSite, @Nullable LvcManifest.Site currentSite, @Nullable LvcManifest.Site sourceSite, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws IOException
```

### Description
Merges the chunk references of one site across the three commits. If the base has no such site, it adopts the only side present, accepts identical refs on both sides, and otherwise raises `SITE_ADD`; if the base has the site but either side lacks it, it delegates to `resolvedSite` with `SITE_DELETE`. For a three-way site it unions chunk keys from all three `fullHashes` maps, resolves each key with `chunkRef` and `mergeChunkRef`, and returns new immutable full/tracked hash maps plus the count of merged chunks.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Object-store root used when selected chunks must be materialized. |
| `repository` | `Repository` | Open repository whose commit trees supply chunk objects. |
| `baseCommit` | `RevCommit` | Commit whose tree supplies base chunk objects. |
| `currentCommit` | `RevCommit` | Commit whose tree supplies current-side chunk objects. |
| `sourceCommit` | `RevCommit` | Commit whose tree supplies source-side chunk objects. |
| `baseSite` | `@Nullable LvcManifest.Site` | Site from the base manifest, or null when the base has no site with this id. |
| `currentSite` | `@Nullable LvcManifest.Site` | Site from the current manifest, or null when deleted or never added. |
| `sourceSite` | `@Nullable LvcManifest.Site` | Site from the source manifest, or null when deleted or never added. |
| `conflictResolution` | `@Nullable LvcBranchMergeConflictResolution` | Optional side selection forwarded to site and chunk conflict handlers. |

### Returns
`LvcMergeSiteResult`  -  merged `fullHashes` and `trackedHashes` map copies plus the site's merged-chunk count.

---

## resolvedSite

### Signature
```java
private static LvcMergeSiteResult resolvedSite(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, @Nullable LvcManifest.Site baseSite, @Nullable LvcManifest.Site currentSite, @Nullable LvcManifest.Site sourceSite, @Nullable LvcBranchMergeConflictResolution conflictResolution, LvcMergeConflictException.Reason reason, String conflictMessage) throws IOException
```

### Description
Applies a whole-site conflict resolution. Without a resolution it throws `LvcMergeConflictException` with the supplied `reason` and `conflictMessage`; with one it selects the site and commit for `BASE`, `INCOMING`, or `YOURS`, ensures that site's objects are materialized from the selected commit, and returns the selected site's refs with `mergedChunks` zero. A null selected site (the chosen side deleted it) produces empty maps, so the site stays in the merged manifest with no chunk references.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Object-store root for materialized site objects. |
| `repository` | `Repository` | Open repository used to read the selected site's objects. |
| `baseCommit` | `RevCommit` | Commit backing the `BASE` choice. |
| `currentCommit` | `RevCommit` | Commit backing the `YOURS` choice. |
| `sourceCommit` | `RevCommit` | Commit backing the `INCOMING` choice. |
| `baseSite` | `@Nullable LvcManifest.Site` | Base site, null when absent from base. |
| `currentSite` | `@Nullable LvcManifest.Site` | Current site, null when absent from current. |
| `sourceSite` | `@Nullable LvcManifest.Site` | Source site, null when absent from source. |
| `conflictResolution` | `@Nullable LvcBranchMergeConflictResolution` | Side selection; null means report the conflict instead of resolving it. |
| `reason` | `LvcMergeConflictException.Reason` | Reason attached to the exception when no resolution is supplied. |
| `conflictMessage` | `String` | Human-readable message attached to the exception. |

### Returns
`LvcMergeSiteResult`  -  the selected site's full and tracked hash maps and zero merged chunks.

---

## mergeChunkRef

### Signature
```java
private static LvcMergeChunkResult mergeChunkRef(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, String chunkKey, @Nullable LvcMergeChunkRef baseRef, @Nullable LvcMergeChunkRef currentRef, @Nullable LvcMergeChunkRef sourceRef, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws IOException
```

### Description
Applies the per-chunk three-way rules and returns the chosen ref with a `mergedChunk` flag. Equal current/source refs, an unchanged current, or an unchanged source resolve to the other side directly; a chunk missing on exactly one side raises `CHUNK_DELETE`; equal tracked hashes with different full hashes pick one side via `chooseSameTrackedRef`; and only a genuine tracked-content conflict, or a both-added chunk with different tracked hashes (`CHUNK_ADD`), reaches `mergeChunkContent`. Shortcut paths call `LvcMergeObjectResolver.ensureObject` so the referenced object exists in the working store, and only the content-merge path sets `mergedChunk` to true.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Object-store root for copied or newly written chunk objects. |
| `repository` | `Repository` | Open repository used when an object must be copied from a commit tree. |
| `baseCommit` | `RevCommit` | Base commit, used as object source and fallback. |
| `currentCommit` | `RevCommit` | Current commit for object materialization. |
| `sourceCommit` | `RevCommit` | Source commit for object materialization. |
| `chunkKey` | `String` | Chunk-coordinate key used only in conflict messages. |
| `baseRef` | `@Nullable LvcMergeChunkRef` | Base chunk ref, null when the base has no chunk at this key. |
| `currentRef` | `@Nullable LvcMergeChunkRef` | Current chunk ref, null when current deleted it. |
| `sourceRef` | `@Nullable LvcMergeChunkRef` | Source chunk ref, null when source deleted it. |
| `conflictResolution` | `@Nullable LvcBranchMergeConflictResolution` | Optional side selection for delete/add conflicts. |

### Returns
`LvcMergeChunkResult`  -  the selected or merged ref (nullable when the base choice is absent) and the merged-chunk flag.

---

## resolveChunkRef

### Signature
```java
private static LvcMergeChunkResult resolveChunkRef(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, @Nullable LvcMergeChunkRef baseRef, @Nullable LvcMergeChunkRef currentRef, @Nullable LvcMergeChunkRef sourceRef, @Nullable LvcBranchMergeConflictResolution conflictResolution, LvcMergeConflictException.Reason reason, String conflictMessage) throws IOException
```

### Description
Resolves a chunk conflict by taking the `BASE`, `INCOMING`, or `YOURS` ref and commit according to the resolution, and throws `LvcMergeConflictException` with `reason` and `conflictMessage` when no resolution is supplied. The chosen object is materialized from the corresponding commit; a null chosen ref (for example `BASE` for a chunk absent from base) yields a null result ref and drops the key from the merged site. The result always carries `mergedChunk` false.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Object-store root for the selected object. |
| `repository` | `Repository` | Open repository used to read the selected object from the commit. |
| `baseCommit` | `RevCommit` | Commit backing the `BASE` choice. |
| `currentCommit` | `RevCommit` | Commit backing the `YOURS` choice. |
| `sourceCommit` | `RevCommit` | Commit backing the `INCOMING` choice. |
| `baseRef` | `@Nullable LvcMergeChunkRef` | Base ref, possibly null. |
| `currentRef` | `@Nullable LvcMergeChunkRef` | Current ref, possibly null. |
| `sourceRef` | `@Nullable LvcMergeChunkRef` | Source ref, possibly null. |
| `conflictResolution` | `@Nullable LvcBranchMergeConflictResolution` | Side selection; null throws. |
| `reason` | `LvcMergeConflictException.Reason` | Reason for the thrown exception. |
| `conflictMessage` | `String` | Message for the thrown exception. |

### Returns
`LvcMergeChunkResult`  -  the chosen ref (nullable) with `mergedChunk` false.

---

## chooseSameTrackedRef

### Signature
```java
private static LvcMergeChunkRef chooseSameTrackedRef(@Nullable LvcMergeChunkRef baseRef, LvcMergeChunkRef currentRef, LvcMergeChunkRef sourceRef)
```

### Description
Chooses between two refs that have equal tracked hashes but different full hashes. If current's full hash still equals the base full hash, only the source side changed the non-tracked payload, so the source ref is returned; otherwise the current ref wins. Only `baseRef` may be null, in which case current is returned.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `baseRef` | `@Nullable LvcMergeChunkRef` | Base ref, null for a chunk added on both branches. |
| `currentRef` | `LvcMergeChunkRef` | Current-side ref with the shared tracked hash. |
| `sourceRef` | `LvcMergeChunkRef` | Source-side ref with the shared tracked hash. |

### Returns
`LvcMergeChunkRef`  -  the source ref when only source differs from base, otherwise the current ref.

---

## mergeChunkContent

### Signature
```java
private static LvcMergeChunkRef mergeChunkContent(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, String chunkKey, LvcMergeChunkRef baseRef, LvcMergeChunkRef currentRef, LvcMergeChunkRef sourceRef, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws IOException
```

### Description
Rebuilds a chunk from the three inputs and writes the result into the object store. It reads the three chunks and requires equal dimensions and tracked masks; when they differ it delegates to `resolveChunkRef` with `CHUNK_SHAPE` and returns that ref without rebuilding. Otherwise it chooses a payload for every set bit of the base mask, rebuilds the chunk with `LvcChunk.fromTrackedContent`, and derives new full and tracked object ids by hashing the encoded hash content and tracked content. The storage-wrapped object is written with `LvcChunkStore.writeObjectIfMissing`, so re-merging identical content is idempotent.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Object-store root; the merged object is written here. |
| `repository` | `Repository` | Open repository used to read the three source chunks. |
| `baseCommit` | `RevCommit` | Commit containing the base chunk object. |
| `currentCommit` | `RevCommit` | Commit containing the current chunk object. |
| `sourceCommit` | `RevCommit` | Commit containing the source chunk object. |
| `chunkKey` | `String` | Chunk key used in conflict messages and the debug trace. |
| `baseRef` | `LvcMergeChunkRef` | Base ref; its full hash identifies the base chunk object. |
| `currentRef` | `LvcMergeChunkRef` | Current ref; its full hash identifies the current chunk object. |
| `sourceRef` | `LvcMergeChunkRef` | Source ref; its full hash identifies the source chunk object. |
| `conflictResolution` | `@Nullable LvcBranchMergeConflictResolution` | Optional side selection for shape and tracked-payload conflicts. |

### Returns
`LvcMergeChunkRef`  -  the new full/tracked hash pair, or the ref selected when the chunk shape is incompatible.

---

## choosePayload

### Signature
```java
private static LvcMergeBlockPayload choosePayload(String chunkKey, int maskIndex, LvcMergeBlockPayload basePayload, LvcMergeBlockPayload currentPayload, LvcMergeBlockPayload sourcePayload, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws LvcMergeConflictException
```

### Description
Selects the tracked payload for one mask index using a three-way rule over canonical block states and block-entity NBT bytes. Agreeing sides, or a side unchanged from base, resolve without a conflict; when both sides changed the same position, a null resolution raises `BLOCK_PAYLOAD` after logging the three states and block-entity presence, while a non-null resolution takes the whole chosen side. Because the unchanged checks run first, non-conflicting edits still merge per position even when a resolution is active.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkKey` | `String` | Chunk key used in the conflict message and debug log. |
| `maskIndex` | `int` | Absolute chunk index (set bit of the tracked mask) being merged. |
| `basePayload` | `LvcMergeBlockPayload` | Payload at this index in the base chunk. |
| `currentPayload` | `LvcMergeBlockPayload` | Payload at this index in the current chunk. |
| `sourcePayload` | `LvcMergeBlockPayload` | Payload at this index in the source chunk. |
| `conflictResolution` | `@Nullable LvcBranchMergeConflictResolution` | Side selection for a true payload conflict; null throws. |

### Returns
`LvcMergeBlockPayload`  -  the selected block state and its optional block-entity NBT.

---

## chooseEntityPayload

### Signature
```java
private static List<LvcChunk.EntityRecord> chooseEntityPayload(String chunkKey, LvcChunk baseChunk, LvcChunk currentChunk, LvcChunk sourceChunk, @Nullable LvcBranchMergeConflictResolution conflictResolution)
```

### Description
Selects the entity list for a merged chunk. Entities are not covered by the tracked hash, so this never raises a conflict: with any resolution the chosen side's entire list is returned, and without one the source list is used only when source changed and current did not; otherwise current is kept and the both-changed case is logged.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunkKey` | `String` | Chunk key used in the both-changed debug log. |
| `baseChunk` | `LvcChunk` | Base chunk supplying the comparison entity list. |
| `currentChunk` | `LvcChunk` | Current chunk, the default and `YOURS` source. |
| `sourceChunk` | `LvcChunk` | Source chunk, the `INCOMING` source. |
| `conflictResolution` | `@Nullable LvcBranchMergeConflictResolution` | If non-null, selects the entire entity list from that side. |

### Returns
`List<LvcChunk.EntityRecord>`  -  the chosen entity records for the merged chunk.

---

## canonicalState

### Signature
```java
private static String canonicalState(LvcMergeBlockPayload payload)
```

### Description
Returns the comparison form of a payload's block state by delegating to `LvcChunkCodec.canonicalTrackedBlockState`, which normalizes `minecraft:cave_air` and `minecraft:void_air` to `minecraft:air` and leaves other states unchanged. A null state fails inside the codec.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `payload` | `LvcMergeBlockPayload` | Payload whose block state should be canonicalized. |

### Returns
`String`  -  the canonical tracked block-state string.

---

## trackedPayloadEquals

### Signature
```java
private static boolean trackedPayloadEquals(LvcMergeBlockPayload left, LvcMergeBlockPayload right)
```

### Description
Reports whether two payloads are semantically the same tracked content: canonical block states must match and the block-entity NBT arrays must be byte-equal, with two nulls treated as equal by `Arrays.equals`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `left` | `LvcMergeBlockPayload` | First payload. |
| `right` | `LvcMergeBlockPayload` | Second payload. |

### Returns
`boolean`  -  true when canonical states and block-entity NBT bytes agree.

---

## entityPayloadEquals

### Signature
```java
private static boolean entityPayloadEquals(List<LvcChunk.EntityRecord> left, List<LvcChunk.EntityRecord> right)
```

### Description
Compares two entity lists by size and then by per-index `canonicalNbt()` bytes. The comparison is order-sensitive, but `LvcChunk` byte-sorts its entity records in the constructor, so equal entity content is represented in the same order.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `left` | `List<LvcChunk.EntityRecord>` | First entity list. |
| `right` | `List<LvcChunk.EntityRecord>` | Second entity list. |

### Returns
`boolean`  -  true when both lists hold the same NBT records in the same order.

---

## compatibleChunks

### Signature
```java
private static boolean compatibleChunks(LvcChunk baseChunk, LvcChunk currentChunk, LvcChunk sourceChunk)
```

### Description
Returns true only when all three chunks have the same X, Y, and Z dimensions and the same tracked mask, which is the precondition for merging block states position by position. A false result routes the chunk to whole-chunk resolution with `CHUNK_SHAPE`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `baseChunk` | `LvcChunk` | Base chunk whose dimensions and mask are the reference. |
| `currentChunk` | `LvcChunk` | Current chunk to compare. |
| `sourceChunk` | `LvcChunk` | Source chunk to compare. |

### Returns
`boolean`  -  true when dimensions and tracked masks are identical across all three chunks.

---

## payloadsByMaskIndex

### Signature
```java
private static Map<Integer, LvcMergeBlockPayload> payloadsByMaskIndex(LvcChunk chunk)
```

### Description
Builds a lookup from absolute chunk index to tracked payload for one chunk. It first indexes `blockEntities()` by `index()`, then walks the tracked mask in ascending order, pairing `blockStateAtTrackedOrdinal(ordinal)` with the block-entity NBT at that index; the returned `HashMap` has an entry for every set bit, and entries without a block entity carry null NBT.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `chunk` | `LvcChunk` | Chunk to project into per-position payloads. |

### Returns
`Map<Integer, LvcMergeBlockPayload>`  -  payload by absolute mask index for every tracked position.

---

## sameRefs

### Signature
```java
private static boolean sameRefs(LvcManifest.Site currentSite, LvcManifest.Site sourceSite)
```

### Description
Compares two sites by `fullHashes()` and `trackedHashesForComparison()` only, ignoring site name, dimension, regions, and hash-index metadata, which are chosen at the manifest level. It is used to treat two independently added sites with identical content as a clean add.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `currentSite` | `LvcManifest.Site` | Current-side site; must not be null. |
| `sourceSite` | `LvcManifest.Site` | Source-side site; must not be null. |

### Returns
`boolean`  -  true when both hash maps (full and tracked-for-comparison) are equal.

---

## chunkRef

### Signature
```java
@Nullable
private static LvcMergeChunkRef chunkRef(LvcManifest.Site site, String key)
```

### Description
Builds the comparison ref for a chunk key from a site's hash maps, returning null when the key has no full hash. The tracked hash is read from `trackedHashesForComparison()` and falls back to the full hash, so a site whose tracked map is empty still compares by full hash.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site whose maps are queried; must not be null. |
| `key` | `String` | Chunk-coordinate key as stored in the manifest. |

### Returns
`LvcMergeChunkRef`  -  the full/tracked ref, or null when the site has no full hash for the key.

---

## sitesById

### Signature
```java
private static Map<String, LvcManifest.Site> sitesById(LvcManifest manifest)
```

### Description
Indexes a manifest's sites by `id()` into a `HashMap`. Manifest validation forbids duplicate site ids, but if a duplicate were present the last site would win; callers use `get` and treat null as "site absent from this commit".

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Manifest whose sites should be indexed; must not be null. |

### Returns
`Map<String, LvcManifest.Site>`  -  mutable map from site id to site.

---

## See Also

- **Software Detailed Design:** [LvcSemanticMergeEngine_SDD.md](./LvcSemanticMergeEngine_SDD.md)
