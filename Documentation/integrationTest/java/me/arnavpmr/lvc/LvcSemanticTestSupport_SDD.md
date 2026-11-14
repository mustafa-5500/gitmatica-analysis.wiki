# LvcSemanticTestSupport — Software Detailed Design

> **API Documentation:** [LvcSemanticTestSupport.md](./LvcSemanticTestSupport.md)  
> **Source File:** [LvcSemanticTestSupport.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticTestSupport.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Constructor](#4-constructor)
- [5. `validatedSingleSite()`](#5-validatedsinglesite)
- [6. `finishSchematicBuild()`](#6-finishschematicbuild)
- [7. `manifestWithObject()`](#7-manifestwithobject)
- [8. `readOnlyCapturedChunk()`](#8-readonlycapturedchunk)
- [9. `entityPayload()`](#9-entitypayload)
- [10. `committedFiles()`](#10-committedfiles)


## Usage

The semantic suites all need the same three things before they can assert anything: a manifest that has passed validation, a way to read the object a capture just produced back into a `LvcChunk`, and a way to see which files a commit added. This class supplies those fixtures so the suites stay focused on their own scenario. It is called synchronously from the semantic suites (`LvcSemanticCaptureScanIntegrationTest`, `LvcSemanticManifestIntegrationTest`, `LvcSemanticRepositoryLifecycleIntegrationTest`, `LvcSemanticChunkStorageIntegrationTest`, `LvcRemoteSparsePlannerIntegrationTest`), all of which run under the plain `integrationTest` JVM with no client, world or tick thread. The helpers hold no state; every repository and object store is passed in by the caller and remains owned by it.

---

## 1. Overview

`LvcSemanticTestSupport` exists because two pieces of production behaviour are only reachable indirectly in tests. First, `LvcManifest.Site.validate()` is private, so a test cannot validate a hand-built site directly; `validatedSingleSite` and `manifestWithObject` go through `LvcManifest.create(...)`, which runs the full manifest and site validation and returns only validated state. Second, a capture result only exposes object ids, not content, so `readOnlyCapturedChunk` bridges from `LvcCaptureEngine.Result` through `LvcChunkStore.readObject` to `LvcChunkCodec.decode` without touching the repository.

The remaining helpers remove boilerplate rather than protect an invariant: `finishSchematicBuild` drains an incremental `LvcSemanticSchematicBuilder.BuildSession` one chunk at a time until completion, `entityPayload` produces canonical unnamed NBT for an entity record so equal payloads hash equally, and `committedFiles` lists a commit tree to prove a commit contains exactly the expected paths. The implicit contract across all methods is that nothing mutates a repository: reads go through the public store API, and the manifest helpers operate purely in memory.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticTestSupport.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: integrationTest/java/me/arnavpmr/lvc/LvcSemanticTestSupport.java
skinparam packageStyle rectangle

rectangle "LvcSemanticTestSupport.java" <<FileLevel>> as file_LvcSemanticTestSupport {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticTestSupport {
    component "LvcSemanticTestSupport.java::<b>LvcSemanticTestSupport()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticTestSupport.java::<b>committedFiles()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticTestSupport.java::<b>entityPayload()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticTestSupport.java::<b>finishSchematicBuild()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticTestSupport.java::<b>manifestWithObject()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticTestSupport.java::<b>readOnlyCapturedChunk()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticTestSupport.java::<b>validatedSingleSite()</b>" <<FunctionLevel>> as m_7
  }
}

cloud "Region()" as ext_8
cloud "Site()" as ext_7
cloud "assertEquals()" as ext_9
cloud "create()" as ext_5
cloud "decode()" as ext_10
cloud "encodeUnnamed()" as ext_2
cloud "isComplete()" as ext_3
cloud "next()" as ext_1
cloud "of()" as ext_6
cloud "processNextChunk()" as ext_4
cloud "readObject()" as ext_11

m_2 --> ext_1
m_3 --> ext_2
m_4 --> ext_3
m_4 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_8
m_6 --> ext_9
m_6 --> ext_1
m_6 --> ext_10
m_6 --> ext_11
m_7 --> ext_5
m_7 --> ext_6
m_7 --> ext_7
@enduml
```

PlantUML sources: [light theme](LvcSemanticTestSupport_decomposition_light.puml) · [dark theme](LvcSemanticTestSupport_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc;
```

```java
import static me.arnavpmr.lvc.LvcIntegrationFixtures.objectId;

import java.nio.file.Path;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.stream.Collectors;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.world.phys.Vec3;
import org.eclipse.jgit.lib.Repository;
import org.eclipse.jgit.revwalk.RevCommit;
import org.eclipse.jgit.treewalk.TreeWalk;
import fi.dy.masa.malilib.util.nbt.NbtUtils;
import me.arnavpmr.lvc.capture.LvcCaptureEngine;
import me.arnavpmr.lvc.model.LvcChunk;
import me.arnavpmr.lvc.model.LvcManifest;
import me.arnavpmr.lvc.semantic.LvcSemanticSchematicBuilder;
import me.arnavpmr.lvc.storage.LvcCanonicalNbt;
import me.arnavpmr.lvc.storage.LvcChunkCodec;
import me.arnavpmr.lvc.storage.LvcChunkStore;
```

- `java.nio.file.Path`, `java.util.List`, `java.util.Map`, `java.util.Set`, `java.util.HashSet`, `java.util.stream.Collectors`  -  repository paths, region lists, empty hash maps, and the path set built from the tree walk.
- `net.minecraft.nbt.CompoundTag`, `net.minecraft.world.phys.Vec3`, `fi.dy.masa.malilib.util.nbt.NbtUtils`  -  constructing the entity tag and writing its `Pos` vector.
- `org.eclipse.jgit.lib.Repository`, `org.eclipse.jgit.revwalk.RevCommit`, `org.eclipse.jgit.treewalk.TreeWalk`  -  listing the files of a commit tree.
- `me.arnavpmr.lvc.capture.LvcCaptureEngine`  -  the `Result` record that carries the captured `fullHashes` map.
- `me.arnavpmr.lvc.model.LvcChunk`, `me.arnavpmr.lvc.model.LvcManifest`  -  the decoded chunk returned by `readOnlyCapturedChunk` and the manifest/site/region types built by the two manifest helpers.
- `me.arnavpmr.lvc.semantic.LvcSemanticSchematicBuilder`  -  the `BuildSession` that `finishSchematicBuild` drains.
- `me.arnavpmr.lvc.storage.LvcCanonicalNbt`, `LvcChunkCodec`, `LvcChunkStore`  -  canonical entity encoding, chunk decoding, and object-byte reads.
- The static import `LvcIntegrationFixtures.objectId` is declared but not referenced by any method in this file; the manifest helpers take an already-computed id from their caller, which usually obtains it from `LvcIntegrationFixtures.objectId(bytes)`.

---

## 3. Class Declaration

```java
final class LvcSemanticTestSupport
{
```

A package-private `final` class with no superclass or interfaces, reachable only from suites in `me.arnavpmr.lvc` and from suites that import it statically. All members are static, so no instance state or lifecycle exists.

---

## 4. Constructor

```java
private LvcSemanticTestSupport()
```

Empty private constructor that prevents instantiation; it documents that the class is a namespace of helpers rather than a fixture object that tests construct and reuse.

---

## 5. `validatedSingleSite()`

```java
static LvcManifest.Site validatedSingleSite(List<LvcManifest.Region> regions)
```

Builds a one-site manifest named `"Capture"` whose only site is `("main", "Main", "minecraft:overworld", regions, Map.of())`  -  the five-argument `Site` constructor, so the hash index defaults to `LvcContentFormat.defaultHashIndexPath("main")` and both hash maps start empty. It then calls `LvcManifest.create(...)`, which runs `validate()` over the project name, the content block, every site and every region, and returns `manifest.sites().get(0)`. The method therefore hands back a site that has passed region-id uniqueness, three-coordinate vector and positive-size checks, which a test could not reach directly because `Site.validate()` is private; invalid input surfaces as `IllegalArgumentException` from `create`.

---

## 6. `finishSchematicBuild()`

```java
static void finishSchematicBuild(LvcSemanticSchematicBuilder.BuildSession session) throws Exception
```

Implements the drain loop that `BuildSession` requires: `processNextChunk()` handles exactly one chunk reference per call, so the helper loops while `!session.isComplete()`. Each call decodes one stored object through the session's `ChunkObjectReader` and populates the schematic, so an `IOException` from a missing or corrupt object propagates unchanged and leaves the session partially applied, which is acceptable because tests abandon the session on failure. An already complete session makes the loop body run zero times.

---

## 7. `manifestWithObject()`

```java
static LvcManifest manifestWithObject(String name, String objectId)
```

Constructs `LvcManifest.create(name, List.of(new LvcManifest.Site("main", "Main", "minecraft:overworld", List.of(new LvcManifest.Region("line", "Line", List.of(0, 0, 0), List.of(1, 1, 1))), Map.of("0,0,0", objectId))))`. The single chunk key `"0,0,0"` is a valid `LvcChunkCoordinate` string, and the value must satisfy the manifest's hash rule (`sha256:` prefix), which is why callers pass `LvcIntegrationFixtures.objectId(...)` or another `LvcChunkStore.objectId` result. Validation also parses the chunk key as an `LvcChunkCoordinate` and re-checks the hash prefix, and region `line` happens to cover that chunk, so the result reads as a realistic one-chunk project. Pruning and lifecycle tests use it when they need a manifest that references an object which may or may not exist on disk.

---

## 8. `readOnlyCapturedChunk()`

```java
static LvcChunk readOnlyCapturedChunk(Path repoDir, LvcCaptureEngine.Result result) throws Exception
```

First asserts `result.fullHashes().size() == 1` via `IntegrationTestSupport.assertEquals`, then takes `result.fullHashes().values().iterator().next()` as the object id. It reads the object bytes with `LvcChunkStore.readObject(repoDir, objectId)`  -  the public store path `objects/sha256/<prefix>/<hex>.lvcchunk`  -  and decodes them with `LvcChunkCodec.decode`. The one-chunk precondition is deliberate: a result with several chunks would make "the captured chunk" ambiguous, and a result with none would fail on `next()`, so the assertion converts both into a readable failure. The method writes nothing, so it is safe to call before further capture or commit steps.

---

## 9. `entityPayload()`

```java
static byte[] entityPayload(String id, double x, double y, double z) throws Exception
```

Creates an empty `CompoundTag`, writes the type id under `"id"`, and writes the position under `"Pos"` with `NbtUtils.putVec3dCodec(tag, new Vec3(x, y, z), "Pos")`, matching the layout the entity NBT normalizer expects. It then returns `LvcCanonicalNbt.encodeUnnamed(tag)`, so the bytes are canonical: list/tag ordering is deterministic and two entities with the same id and position serialize identically. That determinism is what lets tests compare full-hash changes caused by entity content rather than by NBT layout.

---

## 10. `committedFiles()`

```java
static Set<String> committedFiles(Repository repository, RevCommit commit) throws Exception
```

Opens a `TreeWalk` on the commit's tree inside try-with-resources, enables `setRecursive(true)` so nested directories are flattened, and adds `treeWalk.getPathString()` for each entry until the walk is exhausted. The paths are accumulated in a `HashSet` and then re-collected with `Collectors.toSet()` before returning, giving the caller an independent set with no view of the tree walk. The caller keeps ownership of the `Repository`; this method closes only its own walker.
