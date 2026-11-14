# LvcMergeObjectResolver

> **Software Detailed Documentation:** [LvcMergeObjectResolver_SDD.md](./LvcMergeObjectResolver_SDD.md)  
> **Source File:** [LvcMergeObjectResolver.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcMergeObjectResolver.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcMergeObjectResolver (Constructor)](#lvcmergeobjectresolver-constructor)
- [readChunk](#readchunk)
- [ensureSiteObjects](#ensuresiteobjects)
- [ensureObject](#ensureobject)
- [readObjectFromAny](#readobjectfromany)
- [See Also](#see-also)


## Usage

`LvcMergeObjectResolver` makes the chunk objects a merge needs available on disk again. `LvcSemanticMergeEngine` calls it whenever it resolves a site or a chunk while merging: `ensureObject` copies the referenced object out of the commit trees into `<repo>/objects/sha256/...`, and `readChunk` decodes it so the merge can compare block payloads. The class is package-private, never instantiated, and reads only from committed trees through `LvcGitTreeReader`, so it never depends on the working tree contents. Every failure is an `IOException` — a missing object and an unreadable payload are both fatal for the merge.

---

## Decomposition Diagram

Function-level call decomposition for `LvcMergeObjectResolver.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcMergeObjectResolver.java
skinparam packageStyle rectangle

rectangle "LvcMergeObjectResolver.java" <<FileLevel>> as file_LvcMergeObjectResolver {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcMergeObjectResolver {
    component "LvcMergeObjectResolver.java::<b>LvcMergeObjectResolver()</b>" <<FunctionLevel>> as m_1
    component "LvcMergeObjectResolver.java::<b>ensureObject()</b>" <<FunctionLevel>> as m_2
    component "LvcMergeObjectResolver.java::<b>ensureSiteObjects()</b>" <<FunctionLevel>> as m_3
    component "LvcMergeObjectResolver.java::<b>readChunk()</b>" <<FunctionLevel>> as m_4
    component "LvcMergeObjectResolver.java::<b>readObjectFromAny()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "LvcMergeChunkRef()" as ext_4
cloud "decode()" as ext_7
cloud "exists()" as ext_2
cloud "objectPath()" as ext_1
cloud "objectRepositoryPath()" as ext_6
cloud "readCommitFile()" as ext_5
cloud "writeObjectIfMissing()" as ext_3

m_2 --> ext_1
m_2 --> ext_2
m_2 <--> m_5
m_2 --> ext_3
m_3 --> m_2
m_3 --> ext_4
m_4 --> ext_5
m_4 --> ext_6
m_4 --> ext_7
m_5 --> ext_6
m_5 --> ext_5
@enduml
```

PlantUML sources: [light theme](LvcMergeObjectResolver_decomposition_light.puml) · [dark theme](LvcMergeObjectResolver_decomposition_dark.puml)

---

## LvcMergeObjectResolver (Constructor)

### Signature
```java
private LvcMergeObjectResolver()
```

### Description
Empty private constructor that keeps this static helper class non-instantiable.

### Parameters
None.

### Returns
`LvcMergeObjectResolver` instance.

---

## readChunk

### Signature
```java
static LvcChunk readChunk(Repository repository, RevCommit commit, String objectId) throws IOException
```

### Description
Reads the chunk blob at `LvcChunkStore.objectRepositoryPath(objectId)` from the given commit's tree and decodes it with `LvcChunkCodec.decode`. An object that the commit does not contain raises `IOException("Commit <id> is missing LVC object: <objectId>")`; a blob with a malformed payload fails inside the codec. Because it reads from the tree rather than the working directory, it also decodes objects that have not been materialized yet.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository whose object database is read. |
| `commit` | `RevCommit` | Commit whose tree holds the object; must not be null. |
| `objectId` | `String` | Full object id (`sha256:<hex>`) as stored in the manifest's `fullHashes`. |

### Returns
`LvcChunk` - the decoded chunk.

---

## ensureSiteObjects

### Signature
```java
static void ensureSiteObjects(Path repositoryDirectory, Repository repository, RevCommit commit,
                              @Nullable LvcManifest.Site site) throws IOException
```

### Description
Materializes every object referenced by one site by collecting the distinct values of `site.fullHashes()` into a `HashSet` and calling `ensureObject` once per id with `commit` as the only source. Deduplication matters because a site can map several chunk keys to the same full hash. A `null` site is a no-op, matching the merge engine's use of `null` for a side that has no such site.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Working directory whose `objects/` store receives missing files. |
| `repository` | `Repository` | Repository used to read blobs from the commit tree. |
| `commit` | `RevCommit` | Commit that is the source of the site's objects. |
| `site` | `LvcManifest.Site` | Site whose `fullHashes` must exist on disk; `null` does nothing. |

### Returns
`void`

---

## ensureObject

### Signature
```java
static void ensureObject(Path repositoryDirectory, Repository repository, @Nullable RevCommit primaryCommit,
                         @Nullable RevCommit secondaryCommit, @Nullable RevCommit fallbackCommit,
                         @Nullable LvcMergeChunkRef ref) throws IOException
```

### Description
Guarantees that one object exists in the working `objects/` store. A `null` ref is a no-op; an object file that already exists short-circuits before any Git read; otherwise the bytes are fetched from the first commit that has them, in the order primary, secondary, fallback, and written with `LvcChunkStore.writeObjectIfMissing` (itself idempotent). The three-commit signature lets the merge engine express "this chunk may come from the selected side, the other side, or the merge base". If none of the commits contains the object, `readObjectFromAny` throws `IOException("Missing LVC object needed for merge: <objectId>")`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Working directory whose `objects/` store receives the file. |
| `repository` | `Repository` | Repository used to read blobs. |
| `primaryCommit` | `RevCommit` | First source to try; may be null. |
| `secondaryCommit` | `RevCommit` | Second source to try; may be null. |
| `fallbackCommit` | `RevCommit` | Last source to try, typically the merge base; may be null. |
| `ref` | `LvcMergeChunkRef` | Chunk reference whose `fullHash()` identifies the object; `null` is a no-op. |

### Returns
`void`

---

## readObjectFromAny

### Signature
```java
private static byte[] readObjectFromAny(Repository repository, String objectId, RevCommit... commits) throws IOException
```

### Description
Walks the supplied commits in order, skipping nulls, and returns the bytes of the first commit whose tree contains `LvcChunkStore.objectRepositoryPath(objectId)`. Path lookup is delegated to `LvcGitTreeReader.readCommitFile`, which returns `null` for a missing path. When no commit has the object it throws `IOException("Missing LVC object needed for merge: " + objectId)` rather than returning null, because a merge cannot proceed with an unresolvable chunk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository whose object database is read. |
| `objectId` | `String` | Full object id to look up in each commit tree. |
| `commits` | `RevCommit...` | Candidate commits in priority order; null entries are skipped. |

### Returns
`byte[]` - the stored chunk bytes.

---

## See Also

- **Software Detailed Design:** [LvcMergeObjectResolver_SDD.md](./LvcMergeObjectResolver_SDD.md)
