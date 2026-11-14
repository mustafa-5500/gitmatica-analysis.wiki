# LvcGitTreeReader

> **Software Detailed Documentation:** [LvcGitTreeReader_SDD.md](./LvcGitTreeReader_SDD.md)  
> **Source File:** [LvcGitTreeReader.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/git/LvcGitTreeReader.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcGitTreeReader (Constructor)](#lvcgittreereader-constructor)
- [readCommitTextFile](#readcommittextfile)
- [readCommitFile](#readcommitfile)
- [resolveCommit](#resolvecommit)
- [See Also](#see-also)


## Usage

`LvcGitTreeReader` is the single read path for LVC content stored inside Git commits: it turns a revision string into a parsed `RevCommit`, and it extracts `lvc.json`, hash-index files, and chunk objects from that commit's tree as text or raw bytes. Repository, merge, history, checkout, overlay, and task code call it while walking history and applying versions, always passing the `Repository` and (for `resolveCommit`) the `RevWalk` that the caller already opened. The class holds no state, never closes the caller's repository or walk, and reports an absent path as `null` rather than as an exception, so each caller decides whether a missing file is fatal. Callers must hand in a commit parsed by a `RevWalk` (as `resolveCommit` returns) and must keep that walk open for as long as they read from the commit.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGitTreeReader.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/git/LvcGitTreeReader.java
skinparam packageStyle rectangle

rectangle "LvcGitTreeReader.java" <<FileLevel>> as file_LvcGitTreeReader {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGitTreeReader {
    component "LvcGitTreeReader.java::<b>LvcGitTreeReader()</b>" <<FunctionLevel>> as m_1
    component "LvcGitTreeReader.java::<b>readCommitFile()</b>" <<FunctionLevel>> as m_2
    component "LvcGitTreeReader.java::<b>readCommitTextFile()</b>" <<FunctionLevel>> as m_3
    component "LvcGitTreeReader.java::<b>resolveCommit()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "resolve()" as ext_1

m_3 <--> m_2
m_4 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcGitTreeReader_decomposition_light.puml) · [dark theme](LvcGitTreeReader_decomposition_dark.puml)

---

## LvcGitTreeReader (Constructor)

### Signature
```java
private LvcGitTreeReader()
```

### Description
Private no-op constructor; every method is static, so the class is never instantiated.

### Parameters
None.

### Returns
`LvcGitTreeReader` instance.

---

## readCommitTextFile

### Signature
```java
@Nullable
public static String readCommitTextFile(Repository repository, RevCommit commit, String path) throws IOException
```

### Description
Reads the file at `path` from `commit`'s tree and decodes it as UTF-8. It delegates to `readCommitFile`, so an absent path yields `null` instead of an exception, and invalid UTF-8 sequences become replacement characters because the `String` constructor does not reject malformed input. `LvcSemanticRepository.readCommitManifest` and `LvcGitHistoryOps` use it to read `lvc.json`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository that owns the commit; the caller keeps it open, the method never closes it. |
| `commit` | `RevCommit` | Commit whose tree is searched; must already be parsed by a `RevWalk`. |
| `path` | `String` | Repository-relative, `/`-separated path inside the commit tree, e.g. `lvc.json`; a leading slash does not match. |

### Returns
`String` - the decoded file content, or `null` when the commit has no entry at `path`.

---

## readCommitFile

### Signature
```java
@Nullable
public static byte[] readCommitFile(Repository repository, RevCommit commit, String path) throws IOException
```

### Description
Opens a `TreeWalk` over `commit.getTree()` positioned at `path` and loads the referenced object's bytes through `repository.open(...).getBytes()`. A `null` walk - the path does not exist in the commit - returns `null`, which lets merge code distinguish a missing object from a real I/O failure. The whole blob is materialized in memory and the object type is not checked, so the bytes are returned as stored by Git.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Open repository used to open the object; caller-owned. |
| `commit` | `RevCommit` | Commit whose tree is searched; must already be parsed, since `getTree()` needs the parsed tree id. |
| `path` | `String` | Repository-relative path of the tree entry, e.g. `objects/sha256/ab/<hex>.lvcobj`; non-null. |

### Returns
`byte[]` - raw bytes of the object the entry points at, or `null` when `path` is not present in the commit.

---

## resolveCommit

### Signature
```java
public static RevCommit resolveCommit(Repository repository, RevWalk revWalk, String commitId) throws IOException
```

### Description
Trims `commitId` and resolves it as `<commitId>^{commit}` first, so tags and branch names are peeled to a commit; when that fails it retries the plain expression and relies on `revWalk.parseCommit` to reject a non-commit object. A blank id throws `IOException("LVC commit id must not be blank")` and an expression that resolves to nothing throws `IOException("Unknown LVC commit: " + commitId)`. Null input fails in `Objects.requireNonNull(commitId, "commitId")`, while malformed or ambiguous expressions propagate JGit's own `IOException` subclasses (`RevisionSyntaxException`, `AmbiguousObjectException`) before the unknown-commit check is reached.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repository` | `Repository` | Repository used to resolve the expression; caller-owned and never closed. |
| `revWalk` | `RevWalk` | Walk used to parse the resolved object; must be open and must belong to `repository`, because the returned commit stays attached to it. |
| `commitId` | `String` | Revision expression naming the commit - full or abbreviated SHA-1, branch or tag name, or `HEAD`; non-null and non-blank after trimming. |

### Returns
`RevCommit` - the parsed commit, never `null`.

---

## See Also

- **Software Detailed Design:** [LvcGitTreeReader_SDD.md](./LvcGitTreeReader_SDD.md)
