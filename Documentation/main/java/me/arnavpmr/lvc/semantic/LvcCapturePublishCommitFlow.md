# LvcCapturePublishCommitFlow

> **Software Detailed Documentation:** [LvcCapturePublishCommitFlow_SDD.md](./LvcCapturePublishCommitFlow_SDD.md)  
> **Source File:** [LvcCapturePublishCommitFlow.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcCapturePublishCommitFlow.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcCapturePublishCommitFlow (Constructor)](#lvccapturepublishcommitflow-constructor)
- [initProject](#initproject)
- [commitActiveSite](#commitactivesite)
- [updateActiveSiteAreas](#updateactivesiteareas)
- [readActiveSite](#readactivesite)
- [validatePlacementDimension](#validateplacementdimension)
- [normalizeCommitMessage](#normalizecommitmessage)
- [ActiveSite (record)](#activesite-record)
- [origin (ActiveSite)](#origin-activesite)
- [See Also](#see-also)


## Usage

`LvcCapturePublishCommitFlow` is the package-private bridge that lets `LvcSemanticProjectOperations` create, save and re-shape a semantic project on the server-authoritative world. The three committing operations run their capture and JGit work inside `LvcWorldAccess.runOnSemanticCaptureWorld`, build a `LvcWorldReader` through `LvcWorldBackend.resolve(...).createReader(...)`, and delegate the actual repository work to `LvcSemanticRepository`. `readActiveSite` loads the manifest plus the Litematica placement and rejects a world from the wrong dimension before any capture starts. All entry points are static, the class is not instantiable, and it is only reachable from `me.arnavpmr.lvc.semantic`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCapturePublishCommitFlow.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcCapturePublishCommitFlow.java
skinparam packageStyle rectangle

rectangle "LvcCapturePublishCommitFlow.java" <<FileLevel>> as file_LvcCapturePublishCommitFlow {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCapturePublishCommitFlow {
    component "LvcCapturePublishCommitFlow.java::<b>ActiveSite()</b>" <<FunctionLevel>> as m_1
    component "LvcCapturePublishCommitFlow.java::<b>LvcCapturePublishCommitFlow()</b>" <<FunctionLevel>> as m_2
    component "LvcCapturePublishCommitFlow.java::<b>commitActiveSite()</b>" <<FunctionLevel>> as m_3
    component "LvcCapturePublishCommitFlow.java::<b>initProject()</b>" <<FunctionLevel>> as m_4
    component "LvcCapturePublishCommitFlow.java::<b>normalizeCommitMessage()</b>" <<FunctionLevel>> as m_5
    component "LvcCapturePublishCommitFlow.java::<b>origin()</b>" <<FunctionLevel>> as m_6
    component "LvcCapturePublishCommitFlow.java::<b>readActiveSite()</b>" <<FunctionLevel>> as m_7
    component "LvcCapturePublishCommitFlow.java::<b>updateActiveSiteAreas()</b>" <<FunctionLevel>> as m_8
    component "LvcCapturePublishCommitFlow.java::<b>validatePlacementDimension()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "LvcUserActionException()" as ext_16
cloud "blockPosFromList()" as ext_1
cloud "commit()" as ext_9
cloud "commitSite()" as ext_5
cloud "createReader()" as ext_8
cloud "debug()" as ext_3
cloud "defaultSiteId()" as ext_12
cloud "dimensionId()" as ext_15
cloud "id()" as ext_10
cloud "placement()" as ext_6
cloud "readManifest()" as ext_11
cloud "requireSitePlacement()" as ext_13
cloud "resolve()" as ext_7
cloud "runOnSemanticCaptureWorld()" as ext_4
cloud "site()" as ext_2
cloud "updateSiteAreas()" as ext_14

m_1 <--> m_6
m_1 --> ext_1
m_3 <--> m_5
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_3 --> ext_7
m_3 --> ext_8
m_3 --> ext_9
m_4 --> ext_3
m_4 --> ext_10
m_4 --> ext_4
m_4 <--> m_4
m_4 --> ext_7
m_4 --> ext_8
m_4 --> ext_9
m_6 --> ext_1
m_6 <--> m_6
m_7 --> ext_11
m_7 --> ext_12
m_7 --> ext_2
m_7 --> ext_13
m_7 --> m_9
m_7 <--> m_1
m_8 <--> m_5
m_8 --> ext_3
m_8 --> ext_2
m_8 --> ext_4
m_8 --> ext_14
m_8 --> ext_6
m_8 --> ext_7
m_8 --> ext_8
m_8 --> ext_9
m_9 --> ext_15
m_9 --> ext_16
@enduml
```

PlantUML sources: [light theme](LvcCapturePublishCommitFlow_decomposition_light.puml) · [dark theme](LvcCapturePublishCommitFlow_decomposition_dark.puml)

---

## LvcCapturePublishCommitFlow (Constructor)

### Signature
```java
private LvcCapturePublishCommitFlow()
```

### Description
Private no-op constructor that prevents instantiation of this static flow helper.

### Parameters
None.

### Returns
`LvcCapturePublishCommitFlow` instance.

---

## initProject

### Signature
```java
static LvcSemanticRepository.CommitResult initProject(Path repositoryDirectory, String projectName,
                                                      LvcManifest.Site site,
                                                      LvcSitePlacement placement,
                                                      Level captureWorld,
                                                      LvcPlayerIdentity player) throws Exception
```

### Description
Performs the first commit of a new semantic project. Inside the authoritative-world action it calls `LvcSemanticRepository.initProject`, which captures the site from the world reader, writes `lvc.json` and the hash index, and commits the fixed message `Created Project`; a commit that unexpectedly has no changes is converted to `IOException` there. Start and completion are logged with `LvcDiagnostics.debug`, including the resulting commit id (or `<none>`).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Target repository directory; the caller has already created it after rejecting an existing path. |
| `projectName` | `String` | Display name passed to `LvcManifest.create`; must be non-blank. |
| `site` | `LvcManifest.Site` | Initial site geometry and id; regions are captured from the world. |
| `placement` | `LvcSitePlacement` | Origin and dimension used to map project coordinates into the world. |
| `captureWorld` | `Level` | World to capture; a `ServerLevel` makes the action run on the server thread. |
| `player` | `LvcPlayerIdentity` | Commit author identity. |

### Returns
`LvcSemanticRepository.CommitResult` with the captured manifest and the initial commit.

---

## commitActiveSite

### Signature
```java
static LvcSemanticRepository.CommitResult commitActiveSite(Path repositoryDirectory, ActiveSite activeSite,
                                                           Level captureWorld, LvcPlayerIdentity player,
                                                           String message) throws Exception
```

### Description
Saves a version of the active site. The message is normalized first, and a site with no regions is rejected with `IOException` (`Add at least one LVC sub-region before saving a version`) before the world is touched. Inside the authoritative-world action it calls `LvcSemanticRepository.commitSite`, which scans the world, skips the commit when tracked hashes and Git state are unchanged, and captures plus commits otherwise; the returned `CommitResult.commit()` is therefore nullable.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the active project repository. |
| `activeSite` | `ActiveSite` | Site context returned by `readActiveSite`; its manifest and placement are reused. |
| `captureWorld` | `Level` | World to scan and capture. |
| `player` | `LvcPlayerIdentity` | Commit author identity. |
| `message` | `String` | Commit message; non-null, trimmed, must not be blank. |

### Returns
`LvcSemanticRepository.CommitResult`; `commit()` is `null` when the save was a no-op.

---

## updateActiveSiteAreas

### Signature
```java
static LvcSemanticRepository.CommitResult updateActiveSiteAreas(Path repositoryDirectory, ActiveSite activeSite,
                                                                Level captureWorld,
                                                                List<LvcManifest.Region> updatedRegions,
                                                                LvcPlayerIdentity player, String message) throws Exception
```

### Description
Rewrites the active site's region list and commits the matching capture. The message is normalized, then `LvcSemanticRepository.updateSiteAreas` captures the updated geometry on the authoritative world, replaces the site's regions and hash references, writes the versioned project files, prunes replaced objects and commits. On completion the method logs the new region count read from the returned manifest; unlike `commitActiveSite` it has no empty-region guard of its own.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the active project repository. |
| `activeSite` | `ActiveSite` | Site context from `readActiveSite`; supplies manifest, site id and placement. |
| `captureWorld` | `Level` | World to capture the new geometry from. |
| `updatedRegions` | `List<LvcManifest.Region>` | Complete replacement region list, already built against the site origin. |
| `player` | `LvcPlayerIdentity` | Commit author identity. |
| `message` | `String` | Commit message; non-null, trimmed, must not be blank. |

### Returns
`LvcSemanticRepository.CommitResult` with the updated manifest; `commit()` is `null` when the working tree had no changes to commit.

---

## readActiveSite

### Signature
```java
static ActiveSite readActiveSite(Path repositoryDirectory, Level captureWorld) throws IOException
```

### Description
Loads the site used by save-version and update-areas: reads and hydrates the manifest, selects `LvcSemanticRepository.defaultSiteId`, resolves the Litematica placement with `LvcTrackingOverlayService.requireSitePlacement`, and validates the placement dimension against `captureWorld`. Missing manifests, missing placements and dimension mismatches surface as exceptions before any capture work is scheduled.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Root of the active project repository; non-null. |
| `captureWorld` | `Level` | World the operation will capture; only its dimension id is read here. |

### Returns
`ActiveSite` with the manifest, default site id, site and resolved placement.

---

## validatePlacementDimension

### Signature
```java
private static void validatePlacementDimension(LvcSitePlacement placement, Level captureWorld) throws IOException
```

### Description
Compares `LvcMinecraftWorldReader.dimensionId(captureWorld)` with `placement.dimension()` and throws `LvcUserActionException` with reason `WRONG_DIMENSION` when they differ. The message names both dimensions (`Active LVC site is in <placement> but current world is <world>`).

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `placement` | `LvcSitePlacement` | Placement whose recorded dimension is the expected one. |
| `captureWorld` | `Level` | World whose dimension id is checked. |

### Returns
`void`

---

## normalizeCommitMessage

### Signature
```java
private static String normalizeCommitMessage(String message)
```

### Description
Null-checks with `Objects.requireNonNull(message, "message")`, trims, and rejects an empty result with `IllegalArgumentException` (`Commit message must not be blank`). The trimmed value is the message that reaches the Git commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `message` | `String` | Raw user message to normalize. |

### Returns
Trimmed, non-empty commit message.

---

## ActiveSite (record)

### Signature
```java
record ActiveSite(LvcManifest manifest, String siteId,
                  LvcManifest.Site site, LvcSitePlacement placement)
```

### Description
Package-private value carrier returned by `readActiveSite` so the caller can reuse the already-loaded manifest, site id, site and placement across the save or update call. It declares no compact constructor; the implicit accessors return the stored references, and `site` is always the manifest's site for `siteId`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Hydrated manifest read from the repository. |
| `siteId` | `String` | Id of the active (default) site. |
| `site` | `LvcManifest.Site` | The manifest site resolved for `siteId`. |
| `placement` | `LvcSitePlacement` | Placement resolved from the loaded Litematica tracking placement. |

### Returns
`ActiveSite` instance.

---

## origin (ActiveSite)

### Signature
```java
BlockPos origin()
```

### Description
Converts `placement.origin()` to a `BlockPos` with `LvcProjectPositions.blockPosFromList`, giving callers the origin in Minecraft coordinates without re-reading the placement. `LvcSitePlacement` guarantees three integer coordinates, so the conversion only fails for a malformed placement list.

### Parameters
None.

### Returns
`BlockPos` of the placement origin.

---

## See Also

- **Software Detailed Design:** [LvcCapturePublishCommitFlow_SDD.md](./LvcCapturePublishCommitFlow_SDD.md)
