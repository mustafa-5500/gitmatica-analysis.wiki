# LvcSemanticMergeEngine — Software Detailed Design

> **API Documentation:** [LvcSemanticMergeEngine.md](./LvcSemanticMergeEngine.md)  
> **Source File:** [LvcSemanticMergeEngine.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcSemanticMergeEngine.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `merge()`](#5-merge)
- [6. `chooseManifestMetadata()`](#6-choosemanifestmetadata)
- [7. `mergeSite()`](#7-mergesite)
- [8. `resolvedSite()`](#8-resolvedsite)
- [9. `mergeChunkRef()`](#9-mergechunkref)
- [10. `resolveChunkRef()`](#10-resolvechunkref)
- [11. `chooseSameTrackedRef()`](#11-choosesametrackedref)
- [12. `mergeChunkContent()`](#12-mergechunkcontent)
- [13. `choosePayload()`](#13-choosepayload)
- [14. `chooseEntityPayload()`](#14-chooseentitypayload)
- [15. `canonicalState()`](#15-canonicalstate)
- [16. `trackedPayloadEquals()`](#16-trackedpayloadequals)
- [17. `entityPayloadEquals()`](#17-entitypayloadequals)
- [18. `compatibleChunks()`](#18-compatiblechunks)
- [19. `payloadsByMaskIndex()`](#19-payloadsbymaskindex)
- [20. `sameRefs()`](#20-samerefs)
- [21. `chunkRef()`](#21-chunkref)
- [22. `sitesById()`](#22-sitesbyid)


## Usage

`LvcSemanticMergeEngine` sits between [`LvcBranchMergeOps`](./LvcBranchMergeOps.md) and the storage layer: once the merge base is known and the fast-forward cases are excluded, `LvcBranchMergeOps.mergeBranch` calls `merge` to compute the semantic result before writing versioned files and creating the two-parent merge commit. It is never constructed; the private no-op constructor only makes the static-utility design explicit. The engine is stateless and holds no task handle or epoch guard  -  it runs synchronously to completion on the calling thread, performing blocking JGit tree reads and filesystem writes. The GUI merge workflow reaches it through `LvcBranchMergeOps.mergeBranch` from a Litematica scheduled-task callback (`LvcTaskBase` delivers callbacks through `Minecraft.getInstance().execute`), so the work happens on the client/task thread, and the callback's epoch check is the only cancellation boundary. The caller owns the open `Repository` and is responsible for serializing repository mutation around the call.

---

## 1. Overview

`LvcSemanticMergeEngine` implements the data side of a three-way LVC branch merge. Working from the merge base and the two tips, it reads each commit's `lvc.json`, chooses the side that owns manifest-level metadata, and then rebuilds the site list chunk reference by chunk reference. Chunk conflicts are resolved semantically at block level: positions whose tracked payload changed on only one side are taken from that side, and only positions changed differently on both sides require the caller's `LvcBranchMergeConflictResolution`. Chunks with incompatible dimensions or tracked masks fall back to whole-chunk resolution.

Two hashes drive every decision. The full hash identifies the hash content encoded by `LvcChunkCodec.encodeHashContent`  -  dimensions, mask, palette, block states, block-entity NBT, and entities. The tracked hash identifies the output of `encodeTrackedContent`, which covers canonical block states plus tracked block-entity content and omits entities, so changes to entity records alone never conflict; `chooseSameTrackedRef` and `chooseEntityPayload` implement that split. All objects the result references are materialized under `<repositoryDirectory>/objects/sha256/...` before the result is returned, and every write is content-addressed and idempotent.

Invariants: the result manifest keeps the metadata manifest's site order and each site's metadata, replacing only the hash maps through `LvcManifest.Site.withHashRefs`; the two hash maps of a merged site always share the same key set; input manifests and chunks are never mutated, because selected refs and payloads are immutable records. No `LvcManifest.validate()` call is made on the assembled result  -  its site metadata comes from manifests that were validated when read, and its hashes are computed by the engine itself.

Nested types: none. The compilation unit additionally declares five package-private top-level records after the class:

- `LvcSemanticMergeResult(LvcManifest manifest, int mergedChunks)`  -  output of `merge`; the count is the total of `LvcMergeSiteResult.mergedChunks` across sites.
- `LvcMergeSiteResult(Map<String, String> fullHashes, Map<String, String> trackedHashes, int mergedChunks)`  -  one site's merged refs and its merged-chunk count.
- `LvcMergeChunkResult(@Nullable LvcMergeChunkRef ref, boolean mergedChunk)`  -  per-chunk outcome; a null `ref` means the key is omitted from the merged site.
- `LvcMergeChunkRef(String fullHash, String trackedHash)`  -  value object for equality checks; record equality compares both hashes.
- `LvcMergeBlockPayload(String blockState, @Nullable byte[] blockEntityNbt)`  -  one tracked position's payload; its accessor returns a defensive clone of the NBT array.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticMergeEngine.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.git;
```

```java
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
import me.arnavpmr.lvc.storage.LvcManifestJsonCodec;
import java.io.IOException;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.BitSet;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.TreeMap;
import java.util.TreeSet;
import javax.annotation.Nullable;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import me.arnavpmr.lvc.LvcDiagnostics;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
import me.arnavpmr.lvc.storage.LvcSemanticRepository;
```

- JGit (`Repository`, `RevCommit`)  -  open repository handle and the base/current/source commits.
- Project model (`LvcChunk`, `LvcManifest`)  -  chunk payload model and the manifest/site hash maps being merged.
- Storage (`LvcChunkCodec`, `LvcChunkStore`, `LvcManifestJsonCodec`, `LvcSemanticRepository`)  -  chunk encoding and canonicalization, content-addressed object ids and writes, manifest JSON comparison, and commit manifest reads.
- Diagnostics (`LvcDiagnostics`)  -  debug traces for merged chunks and payload conflicts.
- JDK (`IOException`, `Path`, `ArrayList`, `Arrays`, `BitSet`, `HashMap`, `List`, `Map`, `Objects`, `TreeMap`, `TreeSet`)  -  checked I/O, path and collection types, mask traversal, and byte-array comparison.
- `javax.annotation.Nullable`  -  marks optional resolutions, sites, refs, and block-entity NBT.

`LvcSemanticRepository` is imported twice (the first and last import lines); duplicate single-type imports are legal Java, and the block above reproduces the source verbatim. No Minecraft, GUI, or task classes are imported, so the engine depends only on the model, storage, and JGit layers.

---

## 3. Class Declaration

```java
final class LvcSemanticMergeEngine
{
```

The class is package-private and `final`: it is not part of the mod's public surface, cannot be extended, and is never instantiated because of its private constructor. Its only entry point is the static `merge`, called from `LvcBranchMergeOps` in the same package.

---

## 4. Constructor

```java
private LvcSemanticMergeEngine()
```

The private no-op constructor enforces the static-utility design: there is no instance state, every helper is static, and no initialization or validation happens here. It throws nothing.

---

## 5. `merge()`

```java
static LvcSemanticMergeResult merge(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws IOException
```

Reads the three manifests with `LvcSemanticRepository.readCommitManifest` (which fails with `IOException` when a commit has no `lvc.json`), chooses metadata through `chooseManifestMetadata`, and indexes each manifest's sites with `sitesById`. It iterates `metadata.sites()` in that manifest's order, calls `mergeSite` for the corresponding site of each commit, rebuilds each entry with `templateSite.withHashRefs(siteMerge.fullHashes(), siteMerge.trackedHashes())`, and accumulates `mergedChunks`. The result is `new LvcManifest(metadata.format(), metadata.name(), metadata.content(), mergedSites)`; `LvcManifest`'s compact constructor discards the supplied `content` and substitutes `Content.defaultContent()`, and it copies the site list, but `validate()` is deliberately not called here. `LvcMergeConflictException` propagates on the first unresolved conflict and any manifest read, chunk read, codec, or object-write failure propagates as `IOException`, so no partial result is returned. Object files written before a later failure remain in the store; because they are content-addressed, a retry of the same merge reuses them.

---

## 6. `chooseManifestMetadata()`

```java
private static LvcManifest chooseManifestMetadata(LvcManifest baseManifest, LvcManifest currentManifest, LvcManifest sourceManifest, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws LvcMergeConflictException
```

Encodes all three manifests with `LvcManifestJsonCodec.encode` and compares the resulting strings. That encoder serializes `format`, `name`, and each site's `id`, `name`, `dimension`, `regions`, and `hash_index`, but omits `content` and both hash maps, so the comparison treats any site-membership or site-metadata edit as a change while ignoring chunk refs. Equal current/source JSON returns `currentManifest`; an unchanged current returns `sourceManifest`; an unchanged source returns `currentManifest`. If all three differ, a null resolution raises `MANIFEST_METADATA`, otherwise the switch returns `baseManifest` for `BASE`, `sourceManifest` for `INCOMING`, and `currentManifest` for `YOURS`. The chosen manifest's site list becomes the merge template, so its hash maps are overwritten per site and only its metadata survives.

---

## 7. `mergeSite()`

```java
private static LvcMergeSiteResult mergeSite(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, @Nullable LvcManifest.Site baseSite, @Nullable LvcManifest.Site currentSite, @Nullable LvcManifest.Site sourceSite, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws IOException
```

Handles the absent-base history first: neither side having the site yields empty maps and zero; a source-only site has its objects materialized from `sourceCommit` and is adopted; a current-only site, or two identical sites detected by `sameRefs`, is adopted from current after materializing from `currentCommit`; otherwise the two independently added sites conflict with `SITE_ADD`. When the base has the site but current or source lacks it, the method immediately delegates to `resolvedSite` with `SITE_DELETE`, so a one-sided deletion always needs a resolution at this level. For a normal three-way site it unions the chunk keys of all three `fullHashes` maps into a `TreeSet` and resolves each key through `chunkRef` and `mergeChunkRef`, skipping keys whose result ref is null and counting results whose `mergedChunk` flag is set. Accumulation uses `TreeMap`, so keys are processed in sorted order, but the returned `Map.copyOf` snapshots do not promise iteration order; refs and counts are returned in `LvcMergeSiteResult`.

---

## 8. `resolvedSite()`

```java
private static LvcMergeSiteResult resolvedSite(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, @Nullable LvcManifest.Site baseSite, @Nullable LvcManifest.Site currentSite, @Nullable LvcManifest.Site sourceSite, @Nullable LvcBranchMergeConflictResolution conflictResolution, LvcMergeConflictException.Reason reason, String conflictMessage) throws IOException
```

Throws `new LvcMergeConflictException(reason, conflictMessage)` when `conflictResolution` is null, which makes the routine reusable for both `SITE_ADD` and `SITE_DELETE`. Otherwise it selects the site and commit pair for the resolution (`BASE`/`baseSite`/`baseCommit`, `INCOMING`/`sourceSite`/`sourceCommit`, `YOURS`/`currentSite`/`currentCommit`) and calls `LvcMergeObjectResolver.ensureSiteObjects` to copy every full-hash object of the selected site into the working store from that commit. A null selected site is legal  -  it means the chosen side had deleted the site  -  and produces empty maps plus `mergedChunks = 0`, leaving the template site in the result with no chunk references. A non-null site contributes its `fullHashes()` and `trackedHashesForComparison()`, so legacy sites without tracked hashes are normalized to full hashes.

---

## 9. `mergeChunkRef()`

```java
private static LvcMergeChunkResult mergeChunkRef(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, String chunkKey, @Nullable LvcMergeChunkRef baseRef, @Nullable LvcMergeChunkRef currentRef, @Nullable LvcMergeChunkRef sourceRef, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws IOException
```

The first three checks are the standard three-way shortcuts on record equality of full and tracked hashes: equal current/source takes current, current equal to base takes source, and source equal to base takes current. Each shortcut calls `LvcMergeObjectResolver.ensureObject`, which first checks the working `objects/` file and otherwise copies the object from the commits in the order given (current, source, base for the first and third cases; source, current, base for the second). A chunk present in the base but null on exactly one side is a delete-versus-change conflict, routed to `resolveChunkRef` with `CHUNK_DELETE`. When the base is null (added on both branches) and tracked hashes match, `chooseSameTrackedRef` picks a side silently; differing tracked hashes raise `CHUNK_ADD`. With a base present, equal current/source tracked hashes mean the visible blocks agree and only the non-tracked payload differs, so one ref is selected; every remaining case calls `mergeChunkContent` and is wrapped with `mergedChunk = true`.

---

## 10. `resolveChunkRef()`

```java
private static LvcMergeChunkResult resolveChunkRef(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, @Nullable LvcMergeChunkRef baseRef, @Nullable LvcMergeChunkRef currentRef, @Nullable LvcMergeChunkRef sourceRef, @Nullable LvcBranchMergeConflictResolution conflictResolution, LvcMergeConflictException.Reason reason, String conflictMessage) throws IOException
```

Throws when `conflictResolution` is null, using the supplied reason and message. Otherwise it maps the resolution to a ref and commit and calls `LvcMergeObjectResolver.ensureObject` with the selected commit as primary and no secondary or fallback, which throws an `IOException` naming the object if none of the commit's trees contains it. The result always has `mergedChunk = false`; the ref can be null when the base side is chosen for a chunk that never existed in base, in which case the caller drops the key. This routine is used for delete/add conflicts and for incompatible chunk shapes.

---

## 11. `chooseSameTrackedRef()`

```java
private static LvcMergeChunkRef chooseSameTrackedRef(@Nullable LvcMergeChunkRef baseRef, LvcMergeChunkRef currentRef, LvcMergeChunkRef sourceRef)
```

Called only when current and source share a tracked hash but have different full hashes. If the current full hash still equals the base full hash, the current side's non-tracked payload is unchanged (or the chunk was added on both branches, where `baseRef` is null), so it returns the source ref; in every other case it returns the current ref. It performs no object materialization  -  that is left to the caller.

---

## 12. `mergeChunkContent()`

```java
private static LvcMergeChunkRef mergeChunkContent(Path repositoryDirectory, Repository repository, RevCommit baseCommit, RevCommit currentCommit, RevCommit sourceCommit, String chunkKey, LvcMergeChunkRef baseRef, LvcMergeChunkRef currentRef, LvcMergeChunkRef sourceRef, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws IOException
```

Reads the three chunks through `LvcMergeObjectResolver.readChunk`, which resolves `objects/sha256/xx/<hash>.lvcchunk` in the corresponding commit tree and throws when the object is missing. `compatibleChunks` must confirm identical dimensions and tracked mask; otherwise the method calls `resolveChunkRef` with `CHUNK_SHAPE` and returns that ref without re-encoding (the caller still reports the chunk as merged). It then builds `payloadsByMaskIndex` maps for all three chunks, walks the base mask in ascending bit order, calls `choosePayload` per tracked position, and appends the selected state in tracked-ordinal order plus a `BlockEntityRecord` whenever the selected payload has NBT. `chooseEntityPayload` supplies the entity list, `LvcChunk.fromTrackedContent` rebuilds the chunk from the base dimensions and mask, and `LvcChunkStore.objectId` over `encodeHashContent`/`encodeTrackedContent` produces the new full and tracked hashes. The storage-wrapped bytes are written with `LvcChunkStore.writeObjectIfMissing`, and a debug line records the chunk key and both hashes.

---

## 13. `choosePayload()`

```java
private static LvcMergeBlockPayload choosePayload(String chunkKey, int maskIndex, LvcMergeBlockPayload basePayload, LvcMergeBlockPayload currentPayload, LvcMergeBlockPayload sourcePayload, @Nullable LvcBranchMergeConflictResolution conflictResolution) throws LvcMergeConflictException
```

Computes `currentChanged` and `sourceChanged` with `trackedPayloadEquals`, which canonicalizes `minecraft:cave_air`/`minecraft:void_air` to `minecraft:air` and compares block-entity NBT bytes. If current and source agree, current wins; if current is unchanged from base, source wins; if source is unchanged, current wins. Only when both sides changed the same position does it branch: without a resolution it logs the three canonical states and block-entity presence flags and throws `BLOCK_PAYLOAD`; with a resolution it returns the entire selected side's payload. Because the unchanged checks precede the conflict branch, a resolution does not discard non-conflicting edits made elsewhere in the same chunk.

---

## 14. `chooseEntityPayload()`

```java
private static List<LvcChunk.EntityRecord> chooseEntityPayload(String chunkKey, LvcChunk baseChunk, LvcChunk currentChunk, LvcChunk sourceChunk, @Nullable LvcBranchMergeConflictResolution conflictResolution)
```

Entities are excluded from the tracked hash, so they are chosen rather than merged and never raise a conflict. With a non-null resolution the method returns the whole entity list of the selected side, even if all three sides agree, because the user's choice covers the chunk. Without a resolution it compares lists with `entityPayloadEquals`: source entities are used only when source changed and current did not; otherwise current entities are kept, and the both-changed case is logged at debug level with the current entity count. The returned list is the chunk's immutable list; `LvcChunk.fromTrackedContent` copies it into the merged chunk.

---

## 15. `canonicalState()`

```java
private static String canonicalState(LvcMergeBlockPayload payload)
```

Delegates to `LvcChunkCodec.canonicalTrackedBlockState`, the single canonicalization rule shared with chunk encoding: `minecraft:cave_air` and `minecraft:void_air` become `minecraft:air`, every other string is returned unchanged. The codec rejects a null state, so payloads must always carry a state. Keeping this in one delegate ensures payload comparison and hash computation cannot disagree.

---

## 16. `trackedPayloadEquals()`

```java
private static boolean trackedPayloadEquals(LvcMergeBlockPayload left, LvcMergeBlockPayload right)
```

Returns true when the canonical block states are equal and `Arrays.equals` accepts the two block-entity NBT arrays, with two nulls counting as equal. Non-null arrays are compared by content, not identity, and the accessor returns clones, so callers cannot mutate the underlying payload. A position with a block entity never equals one without, and two different NBT payloads at the same state compare unequal.

---

## 17. `entityPayloadEquals()`

```java
private static boolean entityPayloadEquals(List<LvcChunk.EntityRecord> left, List<LvcChunk.EntityRecord> right)
```

Compares list sizes first, then the `canonicalNbt()` bytes of each index in order; the first mismatch returns false. Comparison is order-sensitive by design, and `LvcChunk`'s constructor sorts entity records by unsigned byte order, so logically equal entity sets are represented identically. It is used only by `chooseEntityPayload` to decide whether a side's hidden entity payload changed.

---

## 18. `compatibleChunks()`

```java
private static boolean compatibleChunks(LvcChunk baseChunk, LvcChunk currentChunk, LvcChunk sourceChunk)
```

Returns true only when `sizeX`, `sizeY`, and `sizeZ` are equal across all three chunks and both current and source tracked masks equal the base mask (`BitSet.equals` compares set bits, not capacity). A false result means position-wise merging is meaningless, so `mergeChunkContent` routes the chunk to whole-chunk resolution with `CHUNK_SHAPE` instead of re-encoding it.

---

## 19. `payloadsByMaskIndex()`

```java
private static Map<Integer, LvcMergeBlockPayload> payloadsByMaskIndex(LvcChunk chunk)
```

First indexes every `BlockEntityRecord` by its absolute index, then walks the tracked mask with `nextSetBit`. For each set bit it creates a payload from `blockStateAtTrackedOrdinal(ordinal)`, where the ordinal counts set bits and therefore matches the chunk's block-state array, and from the block-entity NBT at that mask index, if present. The returned `HashMap` covers every set bit; positions without a block entity appear with null NBT. Chunk validation already guarantees unique block-entity indices, so indexed lookup is safe.

---

## 20. `sameRefs()`

```java
private static boolean sameRefs(LvcManifest.Site currentSite, LvcManifest.Site sourceSite)
```

Compares two sites only by `fullHashes()` and `trackedHashesForComparison()`, ignoring name, dimension, regions, and hash-index metadata because those are selected at the manifest level by `chooseManifestMetadata`. It is used when the base has no site: two branches that independently added the same site content are adopted as one site rather than reported as a conflict. Both arguments are expected non-null; the caller checks nulls before calling.

---

## 21. `chunkRef()`

```java
@Nullable
private static LvcMergeChunkRef chunkRef(LvcManifest.Site site, String key)
```

Looks up the key's full hash in `site.fullHashes()` and returns null when absent, which downstream code reads as "this commit has no chunk at this key". The tracked hash comes from `trackedHashesForComparison()` and falls back to the full hash when the tracked map has no entry, so a site whose tracked map is empty still compares by full hash. The result is a new immutable `LvcMergeChunkRef` value.

---

## 22. `sitesById()`

```java
private static Map<String, LvcManifest.Site> sitesById(LvcManifest manifest)
```

Builds a mutable `HashMap` from site id to site for one manifest. `LvcManifest.validate()` forbids duplicate ids, but if a duplicate ever reached this method the last occurrence would overwrite the earlier one. Callers use `get` and interpret null as the site being absent from that commit, which drives the add/delete branches of `mergeSite`.
