# LvcSemanticObjectPruner

> **Software Detailed Documentation:** [LvcSemanticObjectPruner_SDD.md](./LvcSemanticObjectPruner_SDD.md)  
> **Source File:** [LvcSemanticObjectPruner.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcSemanticObjectPruner.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcSemanticObjectPruner (Constructor)](#lvcsemanticobjectpruner-constructor)
- [pruneChangedObjects (all sites)](#prunechangedobjects-all-sites)
- [pruneChangedObjects (single site)](#prunechangedobjects-single-site)
- [pruneChangedObjects (site set)](#prunechangedobjects-site-set)
- [pruneCandidates](#prunecandidates)
- [validateIntroducedObjectsExist](#validateintroducedobjectsexist)
- [stillLiveCandidates](#stilllivecandidates)
- [allSiteIds](#allsiteids)
- [sitesById](#sitesbyid)
- [deleteDirectoryIfEmpty](#deletedirectoryifempty)
- [Result](#result)
- [See Also](#see-also)


## Usage

`LvcSemanticObjectPruner` deletes chunk objects that the previous manifest referenced but the resulting manifest no longer references, while preserving any object still referenced by a site in the resulting manifest. [`LvcSemanticRepository`](./LvcSemanticRepository.md) calls it after writing the new manifest and hash indexes and before creating the semantic commit; [`LvcBranchMergeOps`](../git/LvcBranchMergeOps.md) calls it before the merge commit. Both manifests must already be validated, because the pruner turns their object ids directly into store paths. The class is stateless and performs synchronous filesystem work on the calling thread.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticObjectPruner.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcSemanticObjectPruner.java
skinparam packageStyle rectangle

rectangle "LvcSemanticObjectPruner.java" <<FileLevel>> as file_LvcSemanticObjectPruner {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticObjectPruner {
    component "LvcSemanticObjectPruner.java::<b>LvcSemanticObjectPruner()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticObjectPruner.java::<b>Result()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticObjectPruner.java::<b>allSiteIds()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticObjectPruner.java::<b>deleteDirectoryIfEmpty()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticObjectPruner.java::<b>pruneCandidates()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticObjectPruner.java::<b>pruneChangedObjects()</b>" <<FunctionLevel>> as m_6
    component "LvcSemanticObjectPruner.java::<b>sitesById()</b>" <<FunctionLevel>> as m_7
    component "LvcSemanticObjectPruner.java::<b>stillLiveCandidates()</b>" <<FunctionLevel>> as m_8
    component "LvcSemanticObjectPruner.java::<b>validateIntroducedObjectsExist()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "contains()" as ext_6
cloud "debug()" as ext_8
cloud "delete()" as ext_3
cloud "getValue()" as ext_5
cloud "hasNext()" as ext_2
cloud "id()" as ext_1
cloud "objectPath()" as ext_7
cloud "of()" as ext_4
cloud "put()" as ext_9

m_3 --> ext_1
m_4 --> ext_2
m_4 --> ext_3
m_5 <--> m_7
m_5 --> ext_4
m_5 --> ext_5
m_6 <--> m_5
m_6 --> m_9
m_6 <--> m_8
m_6 --> ext_6
m_6 --> ext_7
m_6 --> ext_3
m_6 --> m_4
m_6 --> m_2
m_6 --> ext_8
m_7 --> ext_9
m_7 --> ext_1
m_8 --> ext_4
m_8 --> ext_6
m_9 <--> m_7
m_9 --> ext_4
m_9 --> ext_5
m_9 --> ext_7
@enduml
```

PlantUML sources: [light theme](LvcSemanticObjectPruner_decomposition_light.puml) · [dark theme](LvcSemanticObjectPruner_decomposition_dark.puml)

---

## LvcSemanticObjectPruner (Constructor)

### Signature
```java
private LvcSemanticObjectPruner()
```

### Description
Private no-op constructor that prevents instantiation of this static utility class.

### Parameters
None.

### Returns
`LvcSemanticObjectPruner` instance.

---

## pruneChangedObjects (all sites)

### Signature
```java
public static Result pruneChangedObjects(Path repositoryDirectory, LvcManifest previousManifest,
                                         LvcManifest resultingManifest) throws IOException
```

### Description
Considers every site id present in either manifest by delegating to the `Set<String>` overload with the union computed by `allSiteIds`. Use this overload when a commit may affect several sites or when the caller does not track which site changed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing `objects/sha256/…`; non-null. |
| `previousManifest` | `LvcManifest` | Manifest whose object references are candidates for deletion; non-null and validated. |
| `resultingManifest` | `LvcManifest` | Manifest that determines which objects stay live; non-null and validated. |

### Returns
`Result` — counts and bytes for the pruning pass.

---

## pruneChangedObjects (single site)

### Signature
```java
public static Result pruneChangedObjects(Path repositoryDirectory, LvcManifest previousManifest,
                                         LvcManifest resultingManifest, String affectedSiteId) throws IOException
```

### Description
Wraps `affectedSiteId` in `Set.of(...)` and delegates to the site-set overload, so a null id fails with `NullPointerException` before any filesystem work. This is the form used by semantic commits that update one site.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing the object store; non-null. |
| `previousManifest` | `LvcManifest` | Manifest before the change; non-null and validated. |
| `resultingManifest` | `LvcManifest` | Manifest after the change; non-null and validated. |
| `affectedSiteId` | `String` | Only this site's changed references are considered. |

### Returns
`Result` — counts and bytes for the pruning pass.

---

## pruneChangedObjects (site set)

### Signature
```java
public static Result pruneChangedObjects(Path repositoryDirectory, LvcManifest previousManifest,
                                         LvcManifest resultingManifest, Set<String> affectedSiteIds) throws IOException
```

### Description
Runs the full pass: computes candidate object ids, verifies that every object newly referenced by an affected site already exists on disk, filters out candidates still referenced by any resulting site, and deletes the remaining files. Missing files are counted rather than treated as errors, and each deleted file's parent shard directory is removed when it becomes empty. A debug line with all counters is written through `LvcDiagnostics`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing the object store; non-null. |
| `previousManifest` | `LvcManifest` | Manifest before the change; non-null and validated. |
| `resultingManifest` | `LvcManifest` | Manifest after the change; non-null and validated. |
| `affectedSiteIds` | `Set<String>` | Site ids whose reference changes may free objects; non-null. |

### Returns
`Result` — candidate, live, deleted, missing, and byte counts for the pass.

---

## pruneCandidates

### Signature
```java
private static Set<String> pruneCandidates(LvcManifest previousManifest, LvcManifest resultingManifest,
                                           Set<String> affectedSiteIds)
```

### Description
For each affected site that exists in the previous manifest, compares every previous full-hash entry with the resulting object id at the same coordinate. A changed id, or a site removed from the resulting manifest, makes the previous object id a candidate. Results are collected in a `TreeSet`, so candidates are returned sorted and de-duplicated across sites.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `previousManifest` | `LvcManifest` | Manifest supplying the old object ids. |
| `resultingManifest` | `LvcManifest` | Manifest supplying the new object ids. |
| `affectedSiteIds` | `Set<String>` | Sites to inspect; other sites are ignored. |

### Returns
`Set<String>` — sorted candidate object ids from the previous manifest.

---

## validateIntroducedObjectsExist

### Signature
```java
private static void validateIntroducedObjectsExist(Path repositoryDirectory, LvcManifest previousManifest,
                                                   LvcManifest resultingManifest, Set<String> affectedSiteIds) throws IOException
```

### Description
Before any deletion, checks that every object newly referenced by an affected site in the resulting manifest exists as a regular file under the object store. The first missing object aborts the pass with `IOException("Missing LVC object needed by resulting manifest: " + objectId)`, leaving all existing objects untouched. Objects that did not change and objects belonging to unaffected sites are not re-checked.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root containing the object store. |
| `previousManifest` | `LvcManifest` | Manifest used to tell new references from unchanged ones. |
| `resultingManifest` | `LvcManifest` | Manifest whose new references are validated. |
| `affectedSiteIds` | `Set<String>` | Sites whose new references are checked. |

### Returns
`void`

---

## stillLiveCandidates

### Signature
```java
private static Set<String> stillLiveCandidates(LvcManifest resultingManifest, Set<String> candidates)
```

### Description
Scans the full-hash values of every site in the resulting manifest and returns the subset that appears among the candidates. This is the liveness check that prevents deleting an object that one site dropped but another site still references. When there are no candidates, it short-circuits to `Set.of()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `resultingManifest` | `LvcManifest` | Manifest that defines all live object references. |
| `candidates` | `Set<String>` | Candidate ids produced by `pruneCandidates`. |

### Returns
`Set<String>` — candidate ids that remain referenced by the resulting manifest.

---

## allSiteIds

### Signature
```java
private static Set<String> allSiteIds(LvcManifest previousManifest, LvcManifest resultingManifest)
```

### Description
Builds a sorted set containing every site id from both manifests. It lets the three-argument overload consider added, removed, and retained sites without the caller naming them.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `previousManifest` | `LvcManifest` | Manifest contributing old site ids. |
| `resultingManifest` | `LvcManifest` | Manifest contributing new site ids. |

### Returns
`Set<String>` — union of the two manifests' site ids, in tree order.

---

## sitesById

### Signature
```java
private static Map<String, LvcManifest.Site> sitesById(LvcManifest manifest)
```

### Description
Indexes a manifest's sites into a `HashMap` keyed by site id for repeated lookup during candidate and validation passes. If a manifest contained duplicate ids the last one would win, but validated manifests guarantee unique ids.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `manifest` | `LvcManifest` | Manifest whose sites are indexed. |

### Returns
`Map<String, LvcManifest.Site>` — mutable map from site id to site.

---

## deleteDirectoryIfEmpty

### Signature
```java
private static void deleteDirectoryIfEmpty(Path directory) throws IOException
```

### Description
Returns immediately when the argument is null or not a directory. Otherwise it opens a `DirectoryStream`; if the first iteration has no entry, the directory is deleted with `Files.delete`. It is called with the two-character shard directory of each deleted object and never removes the enclosing `objects/sha256` directories.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `directory` | `Path` | Directory to remove if it has no children; may be null. |

### Returns
`void`

---

## Result

### Signature
```java
public record Result(int candidates, int skippedLive, int deleted, int missing, long deletedBytes)
```

### Description
Immutable summary returned by every pruning pass. `skippedLive` counts candidate ids protected by another reference, while `deleted` and `missing` count candidate files removed and candidates already absent; together with `skippedLive` they account for all candidates. `deletedBytes` sums the sizes read immediately before successful deletions.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `candidates` | `int` | Number of distinct candidate object ids. |
| `skippedLive` | `int` | Candidates still referenced by the resulting manifest. |
| `deleted` | `int` | Candidate files deleted from the object store. |
| `missing` | `int` | Candidates whose object file was already absent. |
| `deletedBytes` | `long` | Total size in bytes of the deleted files. |

### Returns
`Result` record instance.

---

## See Also

- **Software Detailed Design:** [LvcSemanticObjectPruner_SDD.md](./LvcSemanticObjectPruner_SDD.md)
