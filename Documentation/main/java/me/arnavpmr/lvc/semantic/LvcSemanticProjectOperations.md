# LvcSemanticProjectOperations

> **Software Detailed Documentation:** [LvcSemanticProjectOperations_SDD.md](./LvcSemanticProjectOperations_SDD.md)  
> **Source File:** [LvcSemanticProjectOperations.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectOperations.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticProjectOperations (Constructor)](#lvcsemanticprojectoperations-constructor)
- [createProject](#createproject)
- [createEmptyProject](#createemptyproject)
- [gitCommit](#gitcommit)
- [scanSemanticChanges](#scansemanticchanges)
- [preflightSemanticCheckout](#preflightsemanticcheckout)
- [preflightSemanticClearArea](#preflightsemanticcleararea)
- [clearSemanticArea](#clearsemanticarea)
- [readWorkingTreeChunk](#readworkingtreechunk)
- [exportCommitToLitematic](#exportcommittolitematic)
- [buildSemanticCommitSchematic](#buildsemanticcommitschematic)
- [updateSemanticAreas](#updatesemanticareas)
- [preflightSemanticActiveSite](#preflightsemanticactivesite)
- [syncPreflightMismatches](#syncpreflightmismatches)
- [readSemanticCommitSnapshot](#readsemanticcommitsnapshot)
- [readSemanticCommitChunkObjects](#readsemanticcommitchunkobjects)
- [readActiveSemanticProject](#readactivesemanticproject)
- [validateSemanticSiteReady](#validatesemanticsiteready)
- [validateSemanticPlacementDimension](#validatesemanticplacementdimension)
- [ActiveSemanticProject (Nested Record)](#activesemanticproject-nested-record)
- [SemanticCommitSnapshot (Nested Record)](#semanticcommitsnapshot-nested-record)
- [See Also](#see-also)


## Usage

`LvcSemanticProjectOperations` is the stateless façade for the semantic LVC project lifecycle: creating populated and empty repositories, saving a site version, scanning the world against HEAD, preflighting checkout and clear-area, clearing tracked blocks, exporting a commit as a Litematica schematic, and replacing a site's regions. Every member is static and the class is never instantiated, so the on-disk repository is the only state that survives between calls. `GuiLvcProjectBrowser` calls `createEmptyProject`, while the semantic integration tests call `createEmptyProject`, `buildSemanticCommitSchematic`, and `exportCommitToLitematic`; the other public methods expose the remaining editor and task operations on the same repository layout. Operations against an existing site that read or write the world require the Gitmatica tracking placement to be loaded in Litematica (resolved through the overlay service), and clear-area/preflight additionally require singleplayer or integrated-server authority.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticProjectOperations.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticProjectOperations.java
skinparam packageStyle rectangle

rectangle "LvcSemanticProjectOperations.java" <<FileLevel>> as file_LvcSemanticProjectOperations {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticProjectOperations {
    component "LvcSemanticProjectOperations.java::<b>ActiveSemanticProject()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticProjectOperations.java::<b>LvcSemanticProjectOperations()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticProjectOperations.java::<b>SemanticCommitSnapshot()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticProjectOperations.java::<b>buildSemanticCommitSchematic()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticProjectOperations.java::<b>clearSemanticArea()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticProjectOperations.java::<b>createEmptyProject()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticProjectOperations.java::<b>createProject()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticProjectOperations.java::<b>exportCommitToLitematic()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticProjectOperations.java::<b>gitCommit()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticProjectOperations.java::<b>preflightSemanticActiveSite()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticProjectOperations.java::<b>preflightSemanticCheckout()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticProjectOperations.java::<b>preflightSemanticClearArea()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticProjectOperations.java::<b>readActiveSemanticProject()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticProjectOperations.java::<b>readSemanticCommitChunkObjects()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticProjectOperations.java::<b>readSemanticCommitSnapshot()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticProjectOperations.java::<b>readWorkingTreeChunk()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticProjectOperations.java::<b>scanSemanticChanges()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticProjectOperations.java::<b>syncPreflightMismatches()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticProjectOperations.java::<b>updateSemanticAreas()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticProjectOperations.java::<b>validateSemanticPlacementDimension()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticProjectOperations.java::<b>validateSemanticSiteReady()</b>" <<FunctionLevel>> as m_21
  }
}

cloud "LvcEmptyProjectResult()" as ext_21
cloud "LvcExportResult()" as ext_34
cloud "LvcMinecraftWorldReader()" as ext_39
cloud "LvcProjectCreationResult()" as ext_31
cloud "LvcSemanticCheckoutPreflight()" as ext_45
cloud "LvcSemanticRestoreEngine()" as ext_7
cloud "LvcSemanticWorldClearResult()" as ext_12
cloud "LvcSitePlacement()" as ext_54
cloud "LvcUpdateAreasResult()" as ext_67
cloud "LvcUserActionException()" as ext_6
cloud "Site()" as ext_18
cloud "buildSchematic()" as ext_55
cloud "capturesBlockEntities()" as ext_60
cloud "changedChunks()" as ext_64
cloud "clean()" as ext_42
cloud "clear()" as ext_10
cloud "commit()" as ext_29
cloud "commitActiveSite()" as ext_37
cloud "commitBaseName()" as ext_32
cloud "compare()" as ext_41
cloud "computeTrackedHashesFromFullObjects()" as ext_40
cloud "countValidSelectionRegions()" as ext_22
cloud "createMainSiteFromSelection()" as ext_25
cloud "createReader()" as ext_59
cloud "createRegionsFromSelection()" as ext_65
cloud "createSitePlacement()" as ext_26
cloud "debug()" as ext_27
cloud "decode()" as ext_56
cloud "defaultSiteId()" as ext_47
cloud "dimensionId()" as ext_24
cloud "exists()" as ext_17
cloud "fromList()" as ext_8
cloud "info()" as ext_63
cloud "initEmptyProject()" as ext_20
cloud "initProject()" as ext_28
cloud "isSemanticProject()" as ext_1
cloud "mismatchedBlockStatePositions()" as ext_61
cloud "normalizeDisplayName()" as ext_14
cloud "objectRepositoryPath()" as ext_49
cloud "of()" as ext_19
cloud "origin()" as ext_9
cloud "path()" as ext_35
cloud "placement()" as ext_4
cloud "processNextStep()" as ext_11
cloud "put()" as ext_51
cloud "readActiveSite()" as ext_36
cloud "readCommitFile()" as ext_50
cloud "readCommitManifest()" as ext_53
cloud "readManifest()" as ext_46
cloud "readObject()" as ext_57
cloud "repositoryDirectory()" as ext_16
cloud "requireSitePlacement()" as ext_48
cloud "resolve()" as ext_58
cloud "resolveCommit()" as ext_52
cloud "resolveSemanticCaptureWorld()" as ext_23
cloud "resolveSemanticRestoreWorld()" as ext_2
cloud "restoredBlocks()" as ext_13
cloud "runOnSemanticCaptureWorld()" as ext_5
cloud "sample()" as ext_44
cloud "scanSite()" as ext_38
cloud "schedule()" as ext_62
cloud "seedTrackingOverlayOrigin()" as ext_30
cloud "site()" as ext_3
cloud "updateActiveSiteAreas()" as ext_66
cloud "validateProjectName()" as ext_15
cloud "withSamples()" as ext_43
cloud "writeDeterministic()" as ext_33

m_4 <--> m_15
m_5 --> ext_1
m_5 --> ext_2
m_5 <--> m_13
m_5 --> m_21
m_5 --> ext_3
m_5 --> m_20
m_5 --> ext_4
m_5 --> ext_5
m_5 --> ext_6
m_5 --> ext_7
m_5 --> ext_8
m_5 --> ext_9
m_5 <--> m_16
m_5 --> ext_10
m_5 --> ext_11
m_5 --> ext_12
m_5 --> ext_13
m_6 --> ext_14
m_6 --> ext_15
m_6 --> ext_16
m_6 --> ext_17
m_6 --> ext_18
m_6 --> ext_19
m_6 --> ext_20
m_6 --> ext_21
m_7 --> ext_14
m_7 --> ext_22
m_7 --> ext_16
m_7 --> ext_17
m_7 --> ext_23
m_7 --> ext_24
m_7 --> ext_25
m_7 --> ext_26
m_7 --> ext_27
m_7 --> ext_9
m_7 --> ext_28
m_7 --> ext_29
m_7 --> ext_30
m_7 --> ext_31
m_8 <--> m_15
m_8 --> ext_32
m_8 --> ext_33
m_8 --> ext_34
m_8 --> ext_35
m_9 --> ext_23
m_9 --> ext_36
m_9 --> ext_37
m_9 --> ext_29
m_10 --> ext_1
m_10 --> ext_2
m_10 <--> m_13
m_10 --> m_21
m_10 --> ext_3
m_10 --> m_20
m_10 --> ext_4
m_10 --> ext_5
m_10 --> ext_38
m_10 --> ext_39
m_10 --> ext_40
m_10 --> ext_41
m_10 --> ext_42
m_10 --> ext_43
m_10 --> ext_44
m_10 --> m_18
m_10 --> ext_45
m_11 <--> m_10
m_12 <--> m_10
m_13 --> ext_1
m_13 --> ext_46
m_13 --> ext_47
m_13 --> ext_3
m_13 --> ext_48
m_13 --> m_1
m_14 --> ext_49
m_14 --> ext_50
m_14 --> ext_51
m_15 --> ext_52
m_15 --> ext_53
m_15 --> ext_47
m_15 --> ext_3
m_15 --> ext_54
m_15 --> ext_19
m_15 <--> m_14
m_15 --> ext_55
m_15 --> m_3
m_16 --> ext_56
m_16 --> ext_57
m_17 --> ext_1
m_17 --> ext_23
m_17 --> ext_46
m_17 --> ext_47
m_17 --> ext_3
m_17 --> ext_48
m_17 --> ext_24
m_17 --> ext_6
m_17 --> ext_5
m_17 --> ext_58
m_17 --> ext_38
m_17 --> ext_59
m_17 --> ext_40
m_17 --> ext_60
m_17 --> ext_41
m_18 --> ext_61
m_18 --> ext_3
m_18 --> ext_4
m_18 --> ext_62
m_18 --> ext_63
m_18 --> ext_64
m_19 --> ext_1
m_19 --> ext_23
m_19 --> ext_36
m_19 --> ext_65
m_19 --> ext_9
m_19 --> ext_3
m_19 --> ext_66
m_19 --> ext_67
m_19 --> ext_29
m_20 --> ext_24
m_20 --> ext_6
@enduml
```

PlantUML sources: [light theme](LvcSemanticProjectOperations_decomposition_light.puml) · [dark theme](LvcSemanticProjectOperations_decomposition_dark.puml)

---

## Fields

- `PREFLIGHT_MISMATCH_SAMPLE_LIMIT` (`int`)  -  Maximum number of mismatch samples attached to a preflight scan result; literal value `8`.

---

## LvcSemanticProjectOperations (Constructor)

### Signature
```java
private LvcSemanticProjectOperations()
```

### Description
Private empty constructor that makes this static utility class non-instantiable. It has no side effects and no initialization work.

### Parameters
None.

### Returns
`LvcSemanticProjectOperations` instance.

---

## createProject

### Signature
```java
public static LvcProjectCreationResult createProject(Path gameRunDirectory, String repositoryName, LvcPlayerIdentity player,
                                              Level world, AreaSelection selection) throws Exception
```

### Description
Creates a new populated semantic project. The method normalizes the project name, requires at least one valid Litematica selection box, rejects an already existing repository directory, creates the directory, and delegates the initial capture and commit to `LvcCapturePublishCommitFlow.initProject`. The selection's effective origin and the capture world's dimension id become the site's placement, whose origin is then seeded into the tracking-overlay registry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gameRunDirectory` | `Path` | Minecraft game run directory; the repository is created under `gitmatica-projects/<name>` beneath it. |
| `repositoryName` | `String` | Requested project name; `null`/blank becomes `lvc-project-<epochMillis>`, while path separators, control characters, `.`, `..`, and absolute paths are rejected. |
| `player` | [`LvcPlayerIdentity`](../LvcPlayerIdentity.md) | Player identity recorded as the author of the initial commit. |
| `world` | `Level` | Current level; used to resolve the semantic capture world and to derive the site dimension id. |
| `selection` | `AreaSelection` | Litematica area selection supplying the site boxes and effective origin; it must contain at least one valid box. |

### Returns
`LvcProjectCreationResult`  -  the created repository directory and the initial commit id.

---

## createEmptyProject

### Signature
```java
public static LvcEmptyProjectResult createEmptyProject(Path gameRunDirectory, String repositoryName,
                                                               String dimensionId) throws Exception
```

### Description
Creates a semantic repository whose single site `main` has no regions and no tracked chunks. The name is normalized and re-validated, the dimension id must not be blank, an existing directory is rejected, and `LvcSemanticRepository.initEmptyProject` writes `lvc.json` plus an empty hash index and initializes Git on branch `main` without creating a commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `gameRunDirectory` | `Path` | Minecraft game run directory; the repository is created under `gitmatica-projects/<name>` beneath it. |
| `repositoryName` | `String` | Requested project name; normalized the same way as in `createProject` and then required to be non-blank. |
| `dimensionId` | `String` | Dimension id recorded on the site, for example `minecraft:overworld`; blank input throws `IllegalArgumentException`. |

### Returns
`LvcEmptyProjectResult`  -  the created repository directory and the normalized project name.

---

## gitCommit

### Signature
```java
@Nullable
public static RevCommit gitCommit(Path repositoryDirectory, String projectName, LvcPlayerIdentity player, Level world,
                           @Nullable AreaSelection currentSelectionFallback, boolean ignoreEntities, String message) throws Exception
```

### Description
Commits the active site's current world content. It resolves the capture world, loads the hydrated manifest, the default site, and that site's loaded tracking placement via `LvcCapturePublishCommitFlow.readActiveSite`, then delegates to `commitActiveSite`, which trims and validates the message, rejects a site with no regions, and captures and commits through the capture-world dispatch. The return value is `null` when the delegate finds that the working tree already matches the stored tracked hashes and reports no changes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `projectName` | `String` | Unused; retained from the earlier call signature and accepted only for call-site compatibility. |
| `player` | [`LvcPlayerIdentity`](../LvcPlayerIdentity.md) | Player identity recorded as the commit author. |
| `world` | `Level` | Current level; used to resolve the capture world and to validate the placement dimension. |
| `currentSelectionFallback` | `AreaSelection` | Unused and may be `null`; no fallback selection is consulted. |
| `ignoreEntities` | `boolean` | Unused; entity handling is decided by the capture flow. |
| `message` | `String` | Commit message; trimmed by the delegate, which rejects a blank value with `IllegalArgumentException`. |

### Returns
`RevCommit`  -  the new commit, or `null` when the active site already matches the stored tracked hashes (hence the `@Nullable` annotation).

---

## scanSemanticChanges

### Signature
```java
public static LvcSemanticScanResult scanSemanticChanges(Path repositoryDirectory, Level world) throws Exception
```

### Description
Scans the active site's world blocks and compares them against the repository's stored chunk objects. The method requires a semantic project (`lvc.json`) and a loaded tracking placement, rejects a dimension mismatch with `LvcUserActionException(WRONG_DIMENSION)`, and runs `LvcCaptureEngine.scanSite` on the capture world. Expected tracked hashes are recomputed from the stored full objects with block entities included only when the resolved `LvcWorldBackend` captures them, so the comparison uses the same fidelity as the reader.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `world` | `Level` | Current level; used to resolve the capture world and to validate the placement dimension. |

### Returns
`LvcSemanticScanResult`  -  unchanged/changed/added/removed chunk counts plus the number of chunks the reader could not read; the sample list is empty.

---

## preflightSemanticCheckout

### Signature
```java
public static LvcSemanticCheckoutPreflight preflightSemanticCheckout(Path repositoryDirectory, Level world) throws Exception
```

### Description
Preflights a semantic checkout by delegating to `preflightSemanticActiveSite` with the checkout-specific error message. The preflight requires integrated-server authority, a non-empty region list, and a matching placement dimension; mismatching chunks are sampled (up to `PREFLIGHT_MISMATCH_SAMPLE_LIMIT`) when the scan reports no unknown chunks, and mismatched block-state positions are queued for authoritative client sync.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `world` | `Level` | Current level, from which the semantic restore world is resolved. |

### Returns
`LvcSemanticCheckoutPreflight`  -  the scan result (possibly carrying samples) and the site's region count.

---

## preflightSemanticClearArea

### Signature
```java
public static LvcSemanticCheckoutPreflight preflightSemanticClearArea(Path repositoryDirectory, Level world) throws Exception
```

### Description
Preflights a Clear Area operation. It runs the same `preflightSemanticActiveSite` path as the checkout preflight and differs only in the `IOException` message used when the directory is not a semantic project. The returned scan reports the site's divergence from HEAD plus its region count, and mismatched positions are queued for client sync.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `world` | `Level` | Current level, from which the semantic restore world is resolved. |

### Returns
`LvcSemanticCheckoutPreflight`  -  the scan result (possibly carrying samples) and the site's region count.

---

## clearSemanticArea

### Signature
```java
public static LvcSemanticWorldClearResult clearSemanticArea(Path repositoryDirectory, Level world) throws Exception
```

### Description
Clears the active site by replacing every tracked block position with `minecraft:air`. It validates the project, the non-empty region list, and the placement dimension, then builds a `LvcSemanticRestoreEngine` with `Options.clear()`, a working-tree chunk reader, and no-op mutation/position callbacks, and drains every engine step on the server-authoritative world. The engine also clears live entities in the tracked area and queues a client sync for the cleared positions.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `world` | `Level` | Current level, from which the semantic restore world is resolved; it must be server-authoritative. |

### Returns
`LvcSemanticWorldClearResult`  -  the site's region count and the number of block positions actually cleared.

---

## readWorkingTreeChunk

### Signature
```java
private static LvcChunk readWorkingTreeChunk(Path repositoryDirectory, String objectId) throws IOException
```

### Description
Reads one chunk object from the repository working tree with `LvcChunkStore.readObject` and decodes it with `LvcChunkCodec.decode`. It is the chunk reader supplied to the clear-area restore engine.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `objectId` | `String` | Chunk object id in `sha256:<64 hex characters>` form. |

### Returns
`LvcChunk`  -  the decoded chunk; a missing or malformed object fails with `IOException`.

---

## exportCommitToLitematic

### Signature
```java
public static LvcExportResult exportCommitToLitematic(Path repositoryDirectory, String commitId, Path outputDirectory) throws IOException
```

### Description
Builds the schematic for a commit and writes it as a `.litematic` file. The base name is `<project name>-<first 8 characters of the commit id>`, the file name is sanitized and given the `.litematic` extension when absent, and an existing target file is overwritten.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `commitId` | `String` | Ref name or object id resolved by `LvcGitTreeReader.resolveCommit`; blank or unknown ids fail with `IOException`. |
| `outputDirectory` | `Path` | Directory that receives the file; created if it does not exist. |

### Returns
`LvcExportResult`  -  the path of the written file and its file name.

---

## buildSemanticCommitSchematic

### Signature
```java
public static LitematicaSchematic buildSemanticCommitSchematic(Path repositoryDirectory, String commitId) throws IOException
```

### Description
Reads the commit's manifest and chunk objects directly from the Git tree and builds a `LitematicaSchematic` through `LvcSemanticSchematicBuilder`. The site is placed at origin `(0, 0, 0)` so the schematic is position-independent, and nothing is written to disk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `commitId` | `String` | Ref name or object id resolved by `LvcGitTreeReader.resolveCommit`; blank or unknown ids fail with `IOException`. |

### Returns
`LitematicaSchematic`  -  the schematic assembled from the commit's chunk objects; the site must have at least one region.

---

## updateSemanticAreas

### Signature
```java
public static LvcUpdateAreasResult updateSemanticAreas(Path repositoryDirectory, LvcPlayerIdentity player,
                                                               Level world, AreaSelection selection, String message) throws Exception
```

### Description
Replaces the active site's regions with the boxes of `selection`. New regions are derived relative to the active placement origin, reusing the id of an existing region when its name and relative bounds match, and `LvcCapturePublishCommitFlow.updateActiveSiteAreas` then recaptures the site and commits the updated manifest. The returned commit is `null` when the delegate reports no Git changes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `player` | [`LvcPlayerIdentity`](../LvcPlayerIdentity.md) | Player identity recorded as the commit author. |
| `world` | `Level` | Current level; used to resolve the capture world and to validate the placement dimension. |
| `selection` | `AreaSelection` | New Litematica selection; its boxes replace the site's regions and must yield at least one region. |
| `message` | `String` | Commit message; trimmed by the delegate, which rejects a blank value with `IllegalArgumentException`. |

### Returns
`LvcUpdateAreasResult`  -  the new commit (or `null` when nothing changed) and the resulting region count from the updated manifest.

---

## preflightSemanticActiveSite

### Signature
```java
private static LvcSemanticCheckoutPreflight preflightSemanticActiveSite(Path repositoryDirectory, Level world,
                                                                                       String nonSemanticError) throws Exception
```

### Description
Shared implementation of both preflights. It rejects non-semantic directories with `IOException(nonSemanticError)`, resolves the restore world (which throws `LvcUserActionException(NO_AUTHORITATIVE_WORLD)` without server authority), loads the active site and placement, requires at least one region, and rejects a dimension mismatch. It then scans with `LvcMinecraftWorldReader`, compares against tracked hashes recomputed from the stored full objects, and, when the result is dirty with no unknown chunks, attaches up to eight samples and calls `syncPreflightMismatches`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `world` | `Level` | Current level, from which the semantic restore world is resolved. |
| `nonSemanticError` | `String` | Message used by the `IOException` thrown when the directory is not a semantic LVC project. |

### Returns
`LvcSemanticCheckoutPreflight`  -  the comparison result (with samples when applicable) and the site's region count.

---

## syncPreflightMismatches

### Signature
```java
private static void syncPreflightMismatches(Path repositoryDirectory, ActiveSemanticProject project, Level authoritativeWorld,
                                            Map<String, String> expectedTrackedHashes,
                                            LvcCaptureEngine.Result scan,
                                            LvcSemanticScanResult result) throws IOException
```

### Description
Best-effort client synchronization of preflight mismatches. It asks `LvcSemanticScanMismatchSampler.mismatchedBlockStatePositions` for the differing block-state positions and, if the world is a `ServerLevel` and the set is non-empty, schedules `LvcAuthoritativeClientSyncTask.schedule` and logs an info line with the position and chunk counts. It returns without effect for non-server worlds or empty position sets.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository, used to read stored chunks for the comparison. |
| `project` | `ActiveSemanticProject` | Active site bundle (manifest, site id, site, placement) being preflighted. |
| `authoritativeWorld` | `Level` | World the scan ran against; client sync is scheduled only when this is a `ServerLevel`. |
| `expectedTrackedHashes` | `Map<String, String>` | Tracked hashes recomputed from the repository, keyed by chunk key. |
| `scan` | `LvcCaptureEngine.Result` | Scan result holding the observed tracked hashes and unknown chunk keys. |
| `result` | `LvcSemanticScanResult` | Aggregated comparison used for the diagnostic counters. |

### Returns
`void`

---

## readSemanticCommitSnapshot

### Signature
```java
private static SemanticCommitSnapshot readSemanticCommitSnapshot(Path repositoryDirectory, String commitId) throws IOException
```

### Description
Opens the repository with JGit and reads a commit's data straight from its Git tree. It resolves the commit with `LvcGitTreeReader.resolveCommit`, reads and hydrates the commit manifest, selects the default site, preloads every chunk object referenced by the site, and builds the schematic at origin `(0, 0, 0)`. A chunk object that is referenced by the manifest but absent from the tree throws `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |
| `commitId` | `String` | Ref name or object id to resolve; trimmed by `resolveCommit`, blank or unknown ids fail with `IOException`. |

### Returns
`SemanticCommitSnapshot`  -  commit id, hydrated manifest, selected site id and site, and the built schematic.

---

## readSemanticCommitChunkObjects

### Signature
```java
private static Map<String, byte[]> readSemanticCommitChunkObjects(Repository repository, RevCommit commit,
                                                                  LvcManifest.Site site) throws IOException
```

### Description
Reads every chunk object referenced by `site.fullHashes()` from the commit tree through `LvcGitTreeReader.readCommitFile` and collects the raw blobs by object id. A referenced object path that is absent from the tree throws an `IOException` naming the commit and the object path; the returned map is an immutable copy.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository positioned at the commit. |
| `commit` | `RevCommit` | Commit whose tree is read. |
| `site` | `LvcManifest.Site` | Site whose `fullHashes()` values are the object ids to load. |

### Returns
`Map<String, byte[]>`  -  immutable map from chunk object id to raw blob bytes.

---

## readActiveSemanticProject

### Signature
```java
private static ActiveSemanticProject readActiveSemanticProject(Path repositoryDirectory) throws IOException
```

### Description
Loads the active semantic project as a single bundle. It rejects non-semantic directories, reads and hydrates the working-tree manifest, selects the default site with `LvcSemanticRepository.defaultSiteId`, and requires that site's loaded tracking placement through `LvcTrackingOverlayService.requireSitePlacement` (which throws `LvcUserActionException(MISSING_PLACEMENT)` when no placement is loaded).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the semantic repository. |

### Returns
`ActiveSemanticProject`  -  hydrated manifest, selected site id, site record, and resolved placement.

---

## validateSemanticSiteReady

### Signature
```java
private static void validateSemanticSiteReady(LvcManifest.Site site) throws IOException
```

### Description
Rejects a site that has no tracked sub-regions, throwing `IOException("LVC project has no tracked sub-regions")`. It prevents checkout and clear-area operations from running against an empty site.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site whose `regions()` list is checked. |

### Returns
`void`

---

## validateSemanticPlacementDimension

### Signature
```java
private static void validateSemanticPlacementDimension(LvcSitePlacement placement, Level world) throws IOException
```

### Description
Compares the world's dimension id, from `LvcMinecraftWorldReader.dimensionId`, with `placement.dimension()` and throws `LvcUserActionException(WRONG_DIMENSION)` naming both ids when they differ.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Placement supplying the expected dimension id. |
| `world` | `Level` | Level supplying the actual dimension id. |

### Returns
`void`

---

## ActiveSemanticProject (Nested Record)

### Signature
```java
private record ActiveSemanticProject(LvcManifest manifest, String siteId,
                                     LvcManifest.Site site, LvcSitePlacement placement)
```

### Description
Private immutable carrier for the active project: the hydrated manifest, the selected site id, the site record, and its resolved placement. It is created only by `readActiveSemanticProject` and consumed by the clear-area and preflight paths; the component accessors are implicit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | [`LvcManifest`](../model/LvcManifest.md) | Manifest as read from the working tree, with hash indexes hydrated. |
| `siteId` | `String` | Id of the default site selected from the manifest. |
| `site` | `LvcManifest.Site` | The selected site record. |
| `placement` | [`LvcSitePlacement`](../model/LvcSitePlacement.md) | Placement resolved from the loaded Litematica tracking placement. |

### Returns
`ActiveSemanticProject` instance.

---

## SemanticCommitSnapshot (Nested Record)

### Signature
```java
private record SemanticCommitSnapshot(String commitId, LvcManifest manifest,
                                      String siteId, LvcManifest.Site site,
                                      LitematicaSchematic schematic)
```

### Description
Private immutable carrier for everything read from one commit: the commit id, the hydrated manifest from the commit tree, the selected site id and site, and the schematic built from the commit's chunk objects. It is created only by `readSemanticCommitSnapshot` and consumed by the export and schematic entry points; the component accessors are implicit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `commitId` | `String` | Full commit name returned by the resolved `RevCommit`. |
| `manifest` | [`LvcManifest`](../model/LvcManifest.md) | Manifest read from the commit tree, with hash indexes hydrated from that same tree. |
| `siteId` | `String` | Id of the default site selected from the commit manifest. |
| `site` | `LvcManifest.Site` | The selected site record. |
| `schematic` | `LitematicaSchematic` | Schematic built from the site's chunk objects at origin `(0, 0, 0)`. |

### Returns
`SemanticCommitSnapshot` instance.

---

## See Also

- **Software Detailed Design:** [LvcSemanticProjectOperations_SDD.md](./LvcSemanticProjectOperations_SDD.md)
