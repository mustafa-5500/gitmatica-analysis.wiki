# LvcSemanticRepository

> **Software Detailed Documentation:** [LvcSemanticRepository_SDD.md](./LvcSemanticRepository_SDD.md)  
> **Source File:** [LvcSemanticRepository.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcSemanticRepository.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticRepository (Constructor)](#lvcsemanticrepository-constructor)
- [isSemanticProject](#issemanticproject)
- [initProject](#initproject)
- [initProjectFromCapture](#initprojectfromcapture)
- [initEmptyProject](#initemptyproject)
- [commitSite](#commitsite)
- [commitSiteFromCapture](#commitsitefromcapture)
- [updateSiteAreas](#updatesiteareas)
- [updateSiteAreasFromCapture](#updatesiteareasfromcapture)
- [readManifest](#readmanifest)
- [readCommitManifest](#readcommitmanifest)
- [hydrateHashIndexes](#hydratehashindexes)
- [computeTrackedHashesFromFullObjects](#computetrackedhashesfromfullobjects)
- [computeTrackedHashesFromFullObjects (includeBlockEntities)](#computetrackedhashesfromfullobjects-includeblockentities)
- [countBlockEntityRecords](#countblockentityrecords)
- [saveVersionHasNoCommitChanges](#saveversionhasnocommitchanges)
- [writeVersionedProjectFiles](#writeversionedprojectfiles)
- [commitSemanticFiles](#commitsemanticfiles)
- [hashIndexesLastModified](#hashindexeslastmodified)
- [writeHashIndexes](#writehashindexes)
- [totalHashRefs](#totalhashrefs)
- [defaultSiteId](#defaultsiteid)
- [logSerializedContentIgnored](#logserializedcontentignored)
- [contentSummary](#contentsummary)
- [resolveVersionedPath](#resolveversionedpath)
- [initGitRepository](#initgitrepository)
- [CommitResult](#commitresult)
- [EmptyProjectResult](#emptyprojectresult)
- [HashIndexReader](#hashindexreader)
- [See Also](#see-also)


## Usage

`LvcSemanticRepository` is the static facade for the semantic LVC repository layout: a `lvc.json` manifest that holds project and site metadata, one `indexes/<site>.lvcidx` hash index per site, and content-addressed chunk objects under `objects/sha256/`. The semantic task layer (`LvcSemanticInitProjectTask`, `LvcSemanticCommitTask`, `LvcSemanticScanTask`) and `LvcSemanticProjectOperations` call it to create projects, capture and commit a site, update sub-regions, read a manifest from the working tree or from a commit, and derive comparison hashes; `LvcSemanticProjectEditor` reuses `writeVersionedProjectFiles`, while `LvcBranchMergeOps` also builds commits from `MANIFEST` and the storage pathspec constants. Every method is static and blocking, has no internal locking, and expects the caller to serialize mutating operations against the same repository directory.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticRepository.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcSemanticRepository.java
skinparam packageStyle rectangle

rectangle "LvcSemanticRepository.java" <<FileLevel>> as file_LvcSemanticRepository {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticRepository {
    component "LvcSemanticRepository.java::<b>CommitResult()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticRepository.java::<b>EmptyProjectResult()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticRepository.java::<b>LvcSemanticRepository()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticRepository.java::<b>commitSemanticFiles()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticRepository.java::<b>commitSite()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticRepository.java::<b>commitSiteFromCapture()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticRepository.java::<b>computeTrackedHashesFromFullObjects()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticRepository.java::<b>contentSummary()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticRepository.java::<b>countBlockEntityRecords()</b>" <<FunctionLevel>> as m_9
    component "LvcSemanticRepository.java::<b>defaultSiteId()</b>" <<FunctionLevel>> as m_10
    component "LvcSemanticRepository.java::<b>hashIndexesLastModified()</b>" <<FunctionLevel>> as m_11
    component "LvcSemanticRepository.java::<b>hydrateHashIndexes()</b>" <<FunctionLevel>> as m_12
    component "LvcSemanticRepository.java::<b>initEmptyProject()</b>" <<FunctionLevel>> as m_13
    component "LvcSemanticRepository.java::<b>initGitRepository()</b>" <<FunctionLevel>> as m_14
    component "LvcSemanticRepository.java::<b>initProject()</b>" <<FunctionLevel>> as m_15
    component "LvcSemanticRepository.java::<b>initProjectFromCapture()</b>" <<FunctionLevel>> as m_16
    component "LvcSemanticRepository.java::<b>isSemanticProject()</b>" <<FunctionLevel>> as m_17
    component "LvcSemanticRepository.java::<b>logSerializedContentIgnored()</b>" <<FunctionLevel>> as m_18
    component "LvcSemanticRepository.java::<b>readCommitManifest()</b>" <<FunctionLevel>> as m_19
    component "LvcSemanticRepository.java::<b>readManifest()</b>" <<FunctionLevel>> as m_20
    component "LvcSemanticRepository.java::<b>resolveVersionedPath()</b>" <<FunctionLevel>> as m_21
    component "LvcSemanticRepository.java::<b>saveVersionHasNoCommitChanges()</b>" <<FunctionLevel>> as m_22
    component "LvcSemanticRepository.java::<b>totalHashRefs()</b>" <<FunctionLevel>> as m_23
    component "LvcSemanticRepository.java::<b>updateSiteAreas()</b>" <<FunctionLevel>> as m_24
    component "LvcSemanticRepository.java::<b>updateSiteAreasFromCapture()</b>" <<FunctionLevel>> as m_25
    component "LvcSemanticRepository.java::<b>writeHashIndexes()</b>" <<FunctionLevel>> as m_26
    component "LvcSemanticRepository.java::<b>writeVersionedProjectFiles()</b>" <<FunctionLevel>> as m_27
  }
}

cloud "LvcManifest()" as ext_21
cloud "blockEntities()" as ext_17
cloud "captureSite()" as ext_5
cloud "commitFilePatterns()" as ext_1
cloud "create()" as ext_23
cloud "debug()" as ext_16
cloud "decode()" as ext_9
cloud "encode()" as ext_36
cloud "encodeTrackedBlockStateContent()" as ext_12
cloud "encodeTrackedContent()" as ext_11
cloud "getValue()" as ext_8
cloud "hasLegacySerializedContent()" as ext_26
cloud "hasUncommittedChanges()" as ext_31
cloud "id()" as ext_18
cloud "init()" as ext_25
cloud "normalize()" as ext_30
cloud "objectId()" as ext_13
cloud "of()" as ext_2
cloud "pruneChangedObjects()" as ext_7
cloud "put()" as ext_14
cloud "read()" as ext_19
cloud "readCommitFile()" as ext_28
cloud "readCommitTextFile()" as ext_27
cloud "readObject()" as ext_10
cloud "readString()" as ext_29
cloud "resolve()" as ext_24
cloud "scanSite()" as ext_4
cloud "site()" as ext_3
cloud "trackedHashesForComparison()" as ext_15
cloud "validate()" as ext_22
cloud "withHashRefs()" as ext_20
cloud "withRegions()" as ext_32
cloud "withSite()" as ext_33
cloud "withSiteHashRefs()" as ext_6
cloud "write()" as ext_34
cloud "writeString()" as ext_35

m_4 --> ext_1
m_4 --> ext_2
m_5 --> ext_3
m_5 --> ext_4
m_5 <--> m_22
m_5 --> m_1
m_5 --> ext_5
m_5 <--> m_6
m_6 --> ext_6
m_6 --> m_27
m_6 --> ext_7
m_6 <--> m_4
m_6 --> m_1
m_7 --> ext_8
m_7 --> ext_9
m_7 --> ext_10
m_7 --> ext_11
m_7 --> ext_12
m_7 --> ext_13
m_7 --> ext_14
m_7 --> ext_15
m_7 --> ext_16
m_9 --> ext_9
m_9 --> ext_10
m_9 --> ext_17
m_10 --> ext_18
m_11 <--> m_21
m_12 --> ext_19
m_12 --> ext_9
m_12 --> ext_16
m_12 --> ext_20
m_12 --> ext_21
m_12 --> ext_22
m_13 --> ext_23
m_13 --> ext_2
m_13 --> m_27
m_13 --> m_14
m_13 --> m_2
m_14 --> ext_24
m_14 --> ext_25
m_15 --> ext_23
m_15 --> ext_2
m_15 --> ext_5
m_15 --> ext_6
m_15 --> ext_18
m_15 --> m_27
m_15 <--> m_4
m_15 --> m_1
m_16 --> ext_23
m_16 --> ext_2
m_16 --> ext_6
m_16 --> ext_18
m_16 --> m_27
m_16 <--> m_4
m_16 --> m_1
m_17 --> ext_24
m_18 --> ext_26
m_18 --> ext_16
m_19 --> ext_27
m_19 --> m_18
m_19 --> ext_9
m_19 <--> m_12
m_19 --> ext_28
m_19 --> ext_16
m_19 <--> m_23
m_19 <--> m_8
m_20 --> ext_29
m_20 --> ext_24
m_20 --> m_18
m_20 --> ext_9
m_20 <--> m_12
m_20 <--> m_21
m_20 --> ext_16
m_20 <--> m_23
m_20 <--> m_8
m_21 --> ext_30
m_21 --> ext_24
m_22 <--> m_7
m_22 --> ext_31
m_22 --> ext_16
m_22 --> ext_18
m_24 --> ext_3
m_24 --> ext_32
m_24 --> ext_5
m_24 <--> m_25
m_25 --> ext_3
m_25 --> ext_32
m_25 --> ext_33
m_25 --> ext_20
m_25 --> m_27
m_25 --> ext_7
m_25 <--> m_4
m_25 --> m_1
m_26 <--> m_21
m_26 --> ext_34
m_26 --> ext_15
m_26 --> ext_16
m_26 --> ext_18
m_27 --> m_26
m_27 --> ext_35
m_27 --> ext_24
m_27 --> ext_36
m_27 --> ext_16
m_27 <--> m_23
m_27 <--> m_8
@enduml
```

PlantUML sources: [light theme](LvcSemanticRepository_decomposition_light.puml) · [dark theme](LvcSemanticRepository_decomposition_dark.puml)

---

## Fields

- `MANIFEST` (`String`)  -  Repository-relative name `"lvc.json"` of the manifest file read, written, and staged by this class.
- `INITIAL_COMMIT_MESSAGE` (`String`)  -  Private literal `"Created Project"` used as the commit message for the first commit of a new project.

---

## LvcSemanticRepository (Constructor)

### Signature
```java
private LvcSemanticRepository()
```

### Description
Private no-op constructor that keeps this static-only facade from being instantiated.

### Parameters
None.

### Returns
`LvcSemanticRepository` instance.

---

## isSemanticProject

### Signature
```java
public static boolean isSemanticProject(Path repositoryDirectory)
```

### Description
Returns whether `repositoryDirectory` contains a regular file named `lvc.json`. The check is purely filesystem-based: it does not open Git, parse the manifest, or confirm that `.git` exists, and an unreadable path simply reports `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Candidate project working tree; non-null. |

### Returns
`boolean`  -  `true` when `lvc.json` exists as a regular file, otherwise `false`.

---

## initProject

### Signature
```java
public static CommitResult initProject(Path repositoryDirectory, String projectName, LvcManifest.Site site,
                                       LvcSitePlacement placement, LvcWorldReader worldReader,
                                       LvcPlayerIdentity player) throws IOException, GitAPIException
```

### Description
Creates a manifest containing the single supplied site, captures the site from the world so chunk objects are written into the repository, folds the captured full and tracked hashes into the site, writes `lvc.json` plus the site hash index, and commits everything as `"Created Project"` with `allowEmpty=true`. The returned manifest is the captured one. Capture throws `LvcUserActionException` (an `IOException`) when a tracked block position cannot be read authoritatively, and an invalid project name or site fails manifest validation with `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree to create or overwrite; non-null. |
| `projectName` | `String` | Manifest display name; must be non-null and non-blank or `LvcManifest.validate` rejects it. |
| `site` | `LvcManifest.Site` | Initial site metadata (id, name, dimension, regions); non-null and valid. |
| `placement` | `LvcSitePlacement` | World origin and dimension used by the capture planner; non-null. |
| `worldReader` | `LvcWorldReader` | Authoritative block-state and block-entity source for the capture; non-null. |
| `player` | `LvcPlayerIdentity` | Commit author and committer identity; non-null. |

### Returns
`CommitResult`  -  the captured manifest and the initial commit; `commit()` is never `null` here because a missing commit is converted into an `IOException`.

---

## initProjectFromCapture

### Signature
```java
public static CommitResult initProjectFromCapture(Path repositoryDirectory, String projectName, LvcManifest.Site site,
                                                  LvcSitePlacement placement, LvcCaptureEngine.Result capture,
                                                  LvcPlayerIdentity player) throws IOException, GitAPIException
```

### Description
Variant of `initProject` that accepts an already completed capture instead of reading the world. It writes the manifest and hash index, but not chunk objects: the caller must have published the capture's objects into `objects/` beforehand. `placement` is null-checked for interface symmetry only and is never used. The commit uses `"Created Project"` and `allowEmpty=true`; a `null` commit is raised as `IOException` with the same message as `initProject`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree; non-null. |
| `projectName` | `String` | Manifest display name; non-null and non-blank. |
| `site` | `LvcManifest.Site` | Initial site metadata; non-null and valid. |
| `placement` | `LvcSitePlacement` | Null-checked only; retained because callers already hold the placement used for the capture. |
| `capture` | `LvcCaptureEngine.Result` | Precomputed capture with matching full/tracked hash keys; non-null. |
| `player` | `LvcPlayerIdentity` | Commit author identity; non-null. |

### Returns
`CommitResult`  -  the manifest built from `capture` and the initial commit.

---

## initEmptyProject

### Signature
```java
public static EmptyProjectResult initEmptyProject(Path repositoryDirectory, String projectName, LvcManifest.Site site)
        throws IOException, GitAPIException
```

### Description
Creates a project that has no content yet: it builds a manifest with the supplied site, writes `lvc.json` and the site's hash index (empty for a fresh site), and initializes a Git repository on the default branch only when `.git` does not already exist. No commit is created, so `HEAD` remains unborn until the first save. A null directory or site fails with `NullPointerException`; a null or blank project name and malformed site metadata fail manifest validation with `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree to create; non-null. |
| `projectName` | `String` | Manifest display name; non-null and non-blank. |
| `site` | `LvcManifest.Site` | Initial site metadata, typically with empty region and hash maps; non-null and valid. |

### Returns
`EmptyProjectResult`  -  wrapper around the written manifest; no commit exists yet.

---

## commitSite

### Signature
```java
public static CommitResult commitSite(Path repositoryDirectory, LvcManifest manifest, String siteId,
                                      LvcSitePlacement placement, LvcWorldReader worldReader,
                                      LvcPlayerIdentity player, String message) throws IOException, GitAPIException
```

### Description
Commits the current world state of one site. It first scans the site without storing objects; if the scan saw no unknown chunks and `saveVersionHasNoCommitChanges` reports that tracked content and the Git work tree are both unchanged, it returns the original manifest with a `null` commit. Otherwise it performs a full capture (which writes chunk objects and fails on unreadable tracked blocks) and delegates to `commitSiteFromCapture`. The message is null-checked and must not be blank; this overload does not trim it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree; non-null. |
| `manifest` | `LvcManifest` | Manifest currently loaded by the caller; must contain `siteId`. |
| `siteId` | `String` | Site to capture and commit; non-null. |
| `placement` | `LvcSitePlacement` | World origin and dimension for the capture; non-null. |
| `worldReader` | `LvcWorldReader` | Authoritative world source; non-null. |
| `player` | `LvcPlayerIdentity` | Commit author identity; non-null. |
| `message` | `String` | Commit message; non-null and non-blank. |

### Returns
`CommitResult`  -  the updated manifest plus the new commit, or the original manifest with `null` when nothing tracked changed and Git is clean.

---

## commitSiteFromCapture

### Signature
```java
public static CommitResult commitSiteFromCapture(Path repositoryDirectory, LvcManifest manifest,
                                                 String siteId, LvcCaptureEngine.Result capture,
                                                 LvcPlayerIdentity player, String message) throws IOException, GitAPIException
```

### Description
Applies a completed capture to one site, rewrites `lvc.json` and the site hash index, prunes full-content objects that the new manifest no longer references, and commits the LVC pathspecs. Pruning runs first and fails with `IOException` if an object introduced by the new manifest is not present on disk, so the capture's objects must already be published. The commit is created with `allowEmpty=false`, and the trimmed message is used.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree; non-null. |
| `manifest` | `LvcManifest` | Manifest before the capture; used to find replaced objects for pruning. |
| `siteId` | `String` | Site the capture belongs to; must exist in `manifest`. |
| `capture` | `LvcCaptureEngine.Result` | New full and tracked hash maps for the site; non-null. |
| `player` | `LvcPlayerIdentity` | Commit author identity; non-null. |
| `message` | `String` | Commit message; must not be blank and is trimmed before the commit. |

### Returns
`CommitResult`  -  the captured manifest and the new commit; `commit()` is `null` when Git saw no staged change.

---

## updateSiteAreas

### Signature
```java
public static CommitResult updateSiteAreas(Path repositoryDirectory, LvcManifest manifest, String siteId,
                                           LvcSitePlacement placement, List<LvcManifest.Region> regions,
                                           LvcWorldReader worldReader, LvcPlayerIdentity player, String message)
        throws IOException, GitAPIException
```

### Description
Replaces a site's sub-regions, captures the world for the updated region set (writing the resulting chunk objects), and delegates to `updateSiteAreasFromCapture`. The new region list is validated when the captured manifest is assembled, so duplicate ids, blank names, or non-three-coordinate bounds fail with `IllegalArgumentException`. A blank message is rejected before any capture.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree; non-null. |
| `manifest` | `LvcManifest` | Manifest currently loaded by the caller; must contain `siteId`. |
| `siteId` | `String` | Site whose regions change; non-null. |
| `placement` | `LvcSitePlacement` | World origin and dimension for the capture; non-null. |
| `regions` | `List<LvcManifest.Region>` | Complete replacement region list; non-null, possibly empty. |
| `worldReader` | `LvcWorldReader` | Authoritative world source; non-null. |
| `player` | `LvcPlayerIdentity` | Commit author identity; non-null. |
| `message` | `String` | Commit message; non-null and non-blank. |

### Returns
`CommitResult`  -  the manifest with the new regions and hashes plus the new commit.

---

## updateSiteAreasFromCapture

### Signature
```java
public static CommitResult updateSiteAreasFromCapture(Path repositoryDirectory, LvcManifest manifest,
                                                      String siteId, List<LvcManifest.Region> regions,
                                                      LvcCaptureEngine.Result capture, LvcPlayerIdentity player,
                                                      String message) throws IOException, GitAPIException
```

### Description
Applies new regions and a completed capture to one site, writes the manifest and hash index, prunes replaced objects, and commits with `allowEmpty=false`. It rebuilds the site with `withRegions` and then `withHashRefs`, so the region list and hash maps are replaced together; `manifest.site(siteId)` throws `IllegalArgumentException` for an unknown site. The message is validated before any write and trimmed for the commit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree; non-null. |
| `manifest` | `LvcManifest` | Manifest before the update; used for pruning. |
| `siteId` | `String` | Site to update; must exist. |
| `regions` | `List<LvcManifest.Region>` | Replacement regions; non-null. |
| `capture` | `LvcCaptureEngine.Result` | New hashes for the updated region set; non-null. |
| `player` | `LvcPlayerIdentity` | Commit author identity; non-null. |
| `message` | `String` | Commit message; non-blank and trimmed. |

### Returns
`CommitResult`  -  the updated manifest and the new commit, whose `commit()` may be `null` if nothing changed.

---

## readManifest

### Signature
```java
public static LvcManifest readManifest(Path repositoryDirectory) throws IOException
```

### Description
Reads and UTF-8-decodes `lvc.json`, logs and ignores any legacy serialized `content` object, builds a `LvcManifest` through `LvcManifestJsonCodec`, then re-attaches the hash maps by decoding every site's index file below `repositoryDirectory`. Returned sites therefore carry full and tracked hashes even though the JSON does not store them. A missing manifest or index and malformed index bytes surface as `IOException`; malformed manifest JSON raises Gson's `JsonSyntaxException`, and model violations raise `IllegalArgumentException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree containing `lvc.json` and its index files; non-null. |

### Returns
`LvcManifest`  -  validated manifest with hydrated full and tracked hash maps.

---

## readCommitManifest

### Signature
```java
public static LvcManifest readCommitManifest(Repository repository, RevCommit commit) throws IOException
```

### Description
Reads `lvc.json` and every site hash index from a commit's tree rather than from the working tree, then hydrates the decoded manifest the same way `readManifest` does. A commit without `lvc.json` throws `IOException("Commit does not contain lvc.json: " + commit.getName())`; a missing index blob becomes `IOException` from `hydrateHashIndexes`. JGit read failures propagate as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open JGit repository holding the commit; non-null. |
| `commit` | `RevCommit` | Commit whose tree is read; non-null. |

### Returns
`LvcManifest`  -  validated manifest reconstructed from the commit.

---

## hydrateHashIndexes

### Signature
```java
public static LvcManifest hydrateHashIndexes(LvcManifest manifest, HashIndexReader indexReader) throws IOException
```

### Description
For each site in `manifest`, calls `indexReader.read(site.hashIndex())`, decodes the returned bytes with `LvcHashIndexCodec.decode`, and replaces the site with `site.withHashRefs(fullHashes, trackedHashes)`. A `null` payload means the index is missing and throws `IOException("Missing LVC hash index: " + site.hashIndex())`. The result preserves the manifest's `format`, `name`, and `content`, and is run through `validate()`, so decoded keys must be valid chunk coordinates and hash values must carry the `sha256:` prefix.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Manifest whose sites name the index paths; non-null. |
| `indexReader` | `HashIndexReader` | Callback that returns index bytes or `null` when absent; non-null. |

### Returns
`LvcManifest`  -  new validated manifest with every site's hashes populated.

---

## computeTrackedHashesFromFullObjects

### Signature
```java
public static Map<String, String> computeTrackedHashesFromFullObjects(Path repositoryDirectory, LvcManifest.Site site) throws IOException
```

### Description
Convenience overload that calls the `includeBlockEntities` variant with `true`, so tracked content includes block-entity container payloads. Use it for normal comparison of a site's tracked state.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree holding the chunk objects; non-null. |
| `site` | `LvcManifest.Site` | Site whose `fullHashes` are decoded; non-null. |

### Returns
`Map<String, String>`  -  coordinate-to-tracked-hash map, or `site.trackedHashesForComparison()` when the site has no full hashes.

---

## computeTrackedHashesFromFullObjects (includeBlockEntities)

### Signature
```java
public static Map<String, String> computeTrackedHashesFromFullObjects(Path repositoryDirectory, LvcManifest.Site site,
                                                                      boolean includeBlockEntities) throws IOException
```

### Description
Derives each chunk's tracked hash from its stored full-content object: it reads and decodes the `.lvcchunk` object, re-encodes the tracked content with `LvcChunkCodec.encodeTrackedContent` (block states plus tracked block-entity items) or `LvcChunkCodec.encodeTrackedBlockStateContent` (block states only), and hashes those bytes with `LvcChunkStore.objectId`. The tracked hash is therefore a comparison digest, not the object-store id of a stored file, and it deliberately excludes full-object details such as non-inventory block-entity data when `includeBlockEntities` is `false`. Unique full object ids are decoded once and memoized.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree holding the chunk objects; non-null. |
| `site` | `LvcManifest.Site` | Site whose `fullHashes` are decoded; non-null. |
| `includeBlockEntities` | `boolean` | `true` to include tracked block-entity container payloads, `false` for block states only. |

### Returns
`Map<String, String>`  -  immutable coordinate-to-tracked-hash map; an empty `fullHashes` returns `site.trackedHashesForComparison()` instead.

---

## countBlockEntityRecords

### Signature
```java
public static int countBlockEntityRecords(Path repositoryDirectory, LvcManifest.Site site) throws IOException
```

### Description
Reads and decodes every full-content object referenced by `site.fullHashes()` and sums `chunk.blockEntities().size()`. It does not deduplicate object ids, so an object shared by several chunk coordinates is counted once per reference. This is a diagnostics helper used to report how much block-entity payload a previous capture stored.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree holding the chunk objects; non-null. |
| `site` | `LvcManifest.Site` | Site whose objects are inspected; non-null. |

### Returns
`int`  -  total block-entity record count across all referenced full objects.

---

## saveVersionHasNoCommitChanges

### Signature
```java
public static boolean saveVersionHasNoCommitChanges(Path repositoryDirectory, LvcManifest.Site site,
                                                    Map<String, String> capturedTrackedHashes)
        throws IOException, GitAPIException
```

### Description
Decides whether a save can be skipped. It recomputes the tracked hashes from the site's stored full objects (including block entities), compares them with `capturedTrackedHashes` via `Objects.equals`, and asks `LvcGitBranchOps.hasUncommittedChanges` whether the Git work tree is dirty. The result is `true` only when both checks agree that nothing changed; a missing `.git` or a JGit status failure propagates as `IOException`/`GitAPIException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree; non-null and must contain `.git`. |
| `site` | `LvcManifest.Site` | Committed site state to compare against; non-null. |
| `capturedTrackedHashes` | `Map<String, String>` | Tracked hashes just captured from the world; non-null. |

### Returns
`boolean`  -  `true` when tracked hashes match and the work tree has no changes, `false` otherwise.

---

## writeVersionedProjectFiles

### Signature
```java
public static void writeVersionedProjectFiles(Path repositoryDirectory, LvcManifest manifest) throws IOException
```

### Description
Creates `repositoryDirectory` if needed, writes one hash index per site (tracked hashes falling back to full hashes when a site has none), and writes pretty-printed JSON containing only `format`, `name`, and site metadata. Content-format fields and hash maps are intentionally not serialized; they live in the index files and are restored on read. The method does not initialize Git, validate the manifest, or use atomic replacement, so callers must pass a validated manifest and serialize writes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree; non-null. |
| `manifest` | `LvcManifest` | Manifest to persist; non-null. Values are written as given. |

### Returns
`void`

---

## commitSemanticFiles

### Signature
```java
@Nullable
private static RevCommit commitSemanticFiles(Path repositoryDirectory, LvcPlayerIdentity player, String message, boolean allowEmpty) throws IOException, GitAPIException
```

### Description
Delegates to the package-private `LvcRepository.commitFilePatterns` with the pathspecs `lvc.json`, `"indexes"`, and `"objects"`. The returned commit is `null` when `allowEmpty` is `false` and staging produced no change; initial commits pass `true`. Because `LvcRepository` commits the whole Git index, any unrelated staged content is also captured.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree; non-null. |
| `player` | `LvcPlayerIdentity` | Author and committer identity; non-null. |
| `message` | `String` | Commit message; non-null. |
| `allowEmpty` | `boolean` | `true` to create a commit even when nothing staged changed. |

### Returns
`RevCommit`  -  the new commit, or `null` when `allowEmpty` is `false` and Git is clean.

---

## hashIndexesLastModified

### Signature
```java
public static long hashIndexesLastModified(Path repositoryDirectory, LvcManifest manifest) throws IOException
```

### Description
Resolves each site's `hashIndex` path inside the repository and returns the largest `Files.getLastModifiedTime(...).toMillis()` value. A manifest with no sites returns `0L`. Used by the tracking overlay to notice on-disk index changes; a missing index file surfaces as `IOException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree; non-null. |
| `manifest` | `LvcManifest` | Manifest naming the index files; non-null. |

### Returns
`long`  -  newest index modification time in epoch milliseconds, or `0L` when there are no sites.

---

## writeHashIndexes

### Signature
```java
private static void writeHashIndexes(Path repositoryDirectory, LvcManifest manifest) throws IOException
```

### Description
Iterates the manifest's sites, resolves each `hashIndex` under the repository root, and writes it with `LvcHashIndexCodec.write` using `site.fullHashes()` and `site.trackedHashesForComparison()`. When a site has no tracked hashes, the full hashes are written into both halves of the index. Each write is logged with chunk count, file size, and storage mode.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Project working tree; non-null. |
| `manifest` | `LvcManifest` | Manifest whose sites are written; non-null. |

### Returns
`void`

---

## totalHashRefs

### Signature
```java
private static int totalHashRefs(LvcManifest manifest)
```

### Description
Sums `site.fullHashes().size()` over every site. The value is used only in debug logging and is not persisted anywhere.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Manifest whose hash entries are counted; non-null by caller convention. |

### Returns
`int`  -  total number of full hash entries across all sites.

---

## defaultSiteId

### Signature
```java
public static String defaultSiteId(LvcManifest manifest)
```

### Description
Returns the id `"main"` when a site with that id exists, otherwise the first site's id. An empty site list throws `IllegalArgumentException("LVC manifest has no sites")`; the manifest's own validation does not require at least one site, so callers must handle this case.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Manifest to inspect; non-null. |

### Returns
`String`  -  the preferred site id.

---

## logSerializedContentIgnored

### Signature
```java
private static void logSerializedContentIgnored(String source, String manifestJson)
```

### Description
Checks whether the manifest JSON still carries a legacy top-level `content` object via `LvcManifestJsonCodec.hasLegacySerializedContent` and, if so, emits a debug message naming `source`. It is called by both manifest readers before decoding; malformed JSON can throw a Gson parsing exception here before `decode` runs.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `source` | `String` | Diagnostic label identifying the repository path or commit id. |
| `manifestJson` | `String` | Raw manifest JSON about to be decoded; non-null. |

### Returns
`void`

---

## contentSummary

### Signature
```java
private static String contentSummary(LvcManifest.Content content)
```

### Description
Formats the manifest content settings as `chunkFormat + ", " + hashIndexFormat + ", " + hash + ", " + chunkSize` for debug logs. It assumes a non-null `Content`, which manifests guarantee through `LvcManifest.Content.defaultContent`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `content` | `LvcManifest.Content` | Content-format settings to summarize; non-null. |

### Returns
`String`  -  comma-separated summary of the four content fields.

---

## resolveVersionedPath

### Signature
```java
private static Path resolveVersionedPath(Path repositoryDirectory, String relativePath) throws IOException
```

### Description
Converts `repositoryDirectory` to an absolute normalized path, resolves `relativePath` against it, and normalizes the result. If the result does not start with the repository root, it throws `IOException("LVC versioned path escapes repository: " + relativePath)`. The check is lexical: it constrains `..` traversal but does not require the target to exist or resolve symbolic links.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; non-null. |
| `relativePath` | `String` | Manifest-provided repository-relative path; non-null. |

### Returns
`Path`  -  absolute normalized path proven to be inside the repository root.

---

## initGitRepository

### Signature
```java
private static void initGitRepository(Path repositoryDirectory) throws GitAPIException
```

### Description
Returns immediately when `.git` already exists as a directory; otherwise runs `Git.init()` on `repositoryDirectory` with `LvcGitBranchOps.DEFAULT_BRANCH` as the initial branch. The try-with-resources body is intentionally empty: the repository is created without an initial commit, so Git initialization is the only side effect. JGit failures propagate as `GitAPIException`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Directory to initialize; non-null. |

### Returns
`void`

---

## CommitResult

### Signature
```java
public record CommitResult(LvcManifest manifest, @Nullable RevCommit commit)
```

### Description
Result of the init, commit, and area-update operations. `manifest()` represents repository state after the call: the newly captured manifest for a save that committed, or the unchanged input manifest for a no-op save. `commit()` is the new Git commit or `null` when no commit was created because nothing changed. The record adds no validation or normalization; its accessors are implicit.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Manifest after the operation (captured or unchanged); non-null. |
| `commit` | `RevCommit` | New commit, or `null` for a no-op save. |

### Returns
`CommitResult` record instance.

---

## EmptyProjectResult

### Signature
```java
public record EmptyProjectResult(LvcManifest manifest)
```

### Description
Result of `initEmptyProject`. It carries the manifest written for a project that has no chunk objects and no commit yet; callers must not expect a `RevCommit`. The accessor is implicit and the record performs no validation.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Manifest written by `initEmptyProject`; non-null. |

### Returns
`EmptyProjectResult` record instance.

---

## HashIndexReader

### Signature
```java
@FunctionalInterface
public interface HashIndexReader
```

### Description
Callback used by `hydrateHashIndexes` to obtain one site's encoded index bytes. Its single abstract method is `@Nullable byte[] read(String indexPath) throws IOException`: it returns the payload for `indexPath`, or `null` when the index does not exist, and may throw `IOException` for I/O failures. Because it is a functional interface, callers pass method references or lambdas that read the working tree, a commit tree, or an in-memory payload.

### Parameters
None.

### Returns
Not applicable  -  `HashIndexReader` is a type declaration; implementations supply `read(...)`.

---

## See Also

- **Software Detailed Design:** [LvcSemanticRepository_SDD.md](./LvcSemanticRepository_SDD.md)
