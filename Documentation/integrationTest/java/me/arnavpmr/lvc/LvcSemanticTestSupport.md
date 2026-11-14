# LvcSemanticTestSupport

> **Software Detailed Documentation:** [LvcSemanticTestSupport_SDD.md](./LvcSemanticTestSupport_SDD.md)  
> **Source File:** [LvcSemanticTestSupport.java](../../../../../../../src/integrationTest/java/me/arnavpmr/lvc/LvcSemanticTestSupport.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticTestSupport (Constructor)](#lvcsemantictestsupport-constructor)
- [validatedSingleSite](#validatedsinglesite)
- [finishSchematicBuild](#finishschematicbuild)
- [manifestWithObject](#manifestwithobject)
- [readOnlyCapturedChunk](#readonlycapturedchunk)
- [entityPayload](#entitypayload)
- [committedFiles](#committedfiles)
- [See Also](#see-also)


## Usage

`LvcSemanticTestSupport` holds the cross-suite fixtures of the semantic test pyramid: building a single-site project that has passed manifest validation, draining an incremental schematic build, building a manifest that references one specific chunk object, decoding the single chunk a capture produced, encoding a canonical entity tag, and listing the paths of a commit tree. It is package-private, stateless and never instantiated; callers reach it through a static wildcard import, for example `LvcSemanticCaptureScanIntegrationTest`, `LvcSemanticManifestIntegrationTest`, `LvcSemanticRepositoryLifecycleIntegrationTest` and `LvcRemoteSparsePlannerIntegrationTest`. The helpers only use the passed-in repository, capture result, or JGit objects  -  they create no world reader, no temporary directory and no repository of their own.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticTestSupport.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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

## LvcSemanticTestSupport (Constructor)

### Signature
```java
private LvcSemanticTestSupport()
```

### Description
Private no-op constructor; the class is a static helper namespace and is never instantiated.

### Parameters
None.

### Returns
`LvcSemanticTestSupport` instance.

---

## validatedSingleSite

### Signature
```java
static LvcManifest.Site validatedSingleSite(List<LvcManifest.Region> regions)
```

### Description
Wraps the regions in a `LvcManifest.Site("main", "Main", "minecraft:overworld", regions, Map.of())` inside `LvcManifest.create("Capture", ...)` and returns `manifest.sites().get(0)`. Because `LvcManifest.create` calls `validate()`, the returned site has already passed the site/region checks that `Site.validate()` otherwise exposes only privately. Blank ids or names, wrong vector lengths, non-positive region sizes and duplicate region ids fail with `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `regions` | `List<LvcManifest.Region>` | Sub-regions of the `main` site; non-null, each with non-blank `id`/`name`, a three-coordinate integer `min`, and a three-coordinate strictly positive `size`. |

### Returns
`LvcManifest.Site`  -  the validated `main` site of a one-site `"Capture"` manifest.

---

## finishSchematicBuild

### Signature
```java
static void finishSchematicBuild(LvcSemanticSchematicBuilder.BuildSession session) throws Exception
```

### Description
Drains an incremental build by calling `session.processNextChunk()` until `session.isComplete()` returns true; the session processes one chunk per call. `IOException` from reading or decoding an object propagates to the caller, and the loop is a no-op for a session that is already complete.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `session` | `LvcSemanticSchematicBuilder.BuildSession` | A session created by `LvcSemanticSchematicBuilder`; non-null and not required to be untouched. |

### Returns
`void`

---

## manifestWithObject

### Signature
```java
static LvcManifest manifestWithObject(String name, String objectId)
```

### Description
Creates a validated manifest named `name` whose single site `main` has one region `line` (`[0,0,0]`, size `[1,1,1]`) and one full hash, `"0,0,0"` mapped to `objectId`. The five-argument `Site` constructor defaults the tracked hashes to the same map, so both hash sets stay aligned as the manifest validation requires. `objectId` must be a full object id including the `sha256:` prefix (as produced by `LvcChunkStore.objectId`), otherwise `LvcManifest.create` throws `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `name` | `String` | Project name written to the manifest; non-blank. |
| `objectId` | `String` | Full chunk object id in `sha256:<hex>` form referenced by chunk key `"0,0,0"`. |

### Returns
`LvcManifest`  -  a validated manifest referencing exactly one chunk object.

---

## readOnlyCapturedChunk

### Signature
```java
static LvcChunk readOnlyCapturedChunk(Path repoDir, LvcCaptureEngine.Result result) throws Exception
```

### Description
Asserts that `result.fullHashes()` contains exactly one entry, takes that object id, reads its bytes with `LvcChunkStore.readObject(repoDir, objectId)` and decodes them with `LvcChunkCodec.decode`. Nothing is written, so the repository stays byte-identical for later assertions. A capture with zero or several chunks fails as `AssertionError`; a missing or undecodable object file fails with `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repoDir` | `Path` | Repository root that already contains the captured object under `objects/sha256/...`. |
| `result` | `LvcCaptureEngine.Result` | Capture result expected to reference exactly one chunk object. |

### Returns
`LvcChunk`  -  the decoded full-content chunk stored for the captured object.

---

## entityPayload

### Signature
```java
static byte[] entityPayload(String id, double x, double y, double z) throws Exception
```

### Description
Builds a `CompoundTag` with a string `id` and a `Pos` vector written through `NbtUtils.putVec3dCodec`, then encodes it with `LvcCanonicalNbt.encodeUnnamed` so identical entity data always produces identical bytes. The result is used as the payload of an `LvcChunk.EntityRecord`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `id` | `String` | Entity type id such as `"minecraft:armor_stand"`; stored verbatim. |
| `x` | `double` | Entity X position in world coordinates. |
| `y` | `double` | Entity Y position in world coordinates. |
| `z` | `double` | Entity Z position in world coordinates. |

### Returns
`byte[]`  -  canonical unnamed NBT bytes for the entity.

---

## committedFiles

### Signature
```java
static Set<String> committedFiles(Repository repository, RevCommit commit) throws Exception
```

### Description
Walks `commit.getTree()` recursively with a `TreeWalk` created in try-with-resources and collects each `getPathString()` into a `HashSet`, then returns a copy built with `Collectors.toSet()`. The result is the repository-relative path set of every file in the commit, which is what tests compare to prove no stray file entered a commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository backing the commit; the caller owns and closes it. |
| `commit` | `RevCommit` | Commit whose tree is listed. |

### Returns
`Set<String>`  -  repository-relative paths of all files in the commit tree.

---

## See Also

- **Software Detailed Design:** [LvcSemanticTestSupport_SDD.md](./LvcSemanticTestSupport_SDD.md)
