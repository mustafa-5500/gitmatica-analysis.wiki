# LvcRefreshMarker

> **Software Detailed Documentation:** [LvcRefreshMarker_SDD.md](./LvcRefreshMarker_SDD.md)  
> **Source File:** [LvcRefreshMarker.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcRefreshMarker.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcRefreshMarker (Constructor)](#lvcrefreshmarker-constructor)
- [write](#write)
- [exists](#exists)
- [read](#read)
- [delete](#delete)
- [markerPath](#markerpath)
- [writeAtomic](#writeatomic)
- [tempPath](#temppath)
- [Entry](#entry)
- [See Also](#see-also)


## Usage

`LvcRefreshMarker` persists a "refresh needed" flag inside a repository's local Git metadata directory. Writers are the world-rewriting tasks (`LvcSemanticCheckoutTask.Apply`, `LvcSemanticClearTask`, `LvcSemanticDiscardTask`, `LvcRemoteServerApplyTask`) and `LvcTrackingOverlayService.removeTrackingOverlay`, which records `"overlay_reload"` when an overlay disappears only transiently, for example on logout. `GuiLvcProjectController` probes the flag with `exists` during project load, and the project controller and `GuiLvcChangeViewer` clear it with `delete` once an overlay has been reloaded or switched; `read` returns the payload and is exercised by `LvcOperationRecoveryIntegrationTest`. Every member is static, the class is never instantiated, and arguments must be non-null unless the signature marks them `@Nullable`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcRefreshMarker.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcRefreshMarker.java
skinparam packageStyle rectangle

rectangle "LvcRefreshMarker.java" <<FileLevel>> as file_LvcRefreshMarker {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcRefreshMarker {
    component "LvcRefreshMarker.java::<b>Entry()</b>" <<FunctionLevel>> as m_1
    component "LvcRefreshMarker.java::<b>LvcRefreshMarker()</b>" <<FunctionLevel>> as m_2
    component "LvcRefreshMarker.java::<b>delete()</b>" <<FunctionLevel>> as m_3
    component "LvcRefreshMarker.java::<b>exists()</b>" <<FunctionLevel>> as m_4
    component "LvcRefreshMarker.java::<b>markerPath()</b>" <<FunctionLevel>> as m_5
    component "LvcRefreshMarker.java::<b>read()</b>" <<FunctionLevel>> as m_6
    component "LvcRefreshMarker.java::<b>tempPath()</b>" <<FunctionLevel>> as m_7
    component "LvcRefreshMarker.java::<b>write()</b>" <<FunctionLevel>> as m_8
    component "LvcRefreshMarker.java::<b>writeAtomic()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "debug()" as ext_1
cloud "gitLocalDirectory()" as ext_2
cloud "readString()" as ext_4
cloud "resolve()" as ext_3
cloud "writeUtf8()" as ext_5

m_3 <--> m_5
m_3 <--> m_7
m_3 --> ext_1
m_4 <--> m_5
m_5 --> ext_2
m_5 --> ext_3
m_6 <--> m_5
m_6 --> ext_4
m_8 --> m_1
m_8 <--> m_5
m_8 --> m_9
m_8 --> ext_1
m_9 --> ext_5
m_9 <--> m_7
@enduml
```

PlantUML sources: [light theme](LvcRefreshMarker_decomposition_light.puml) · [dark theme](LvcRefreshMarker_decomposition_dark.puml)

---

## Fields

- `MARKER_FILE` (`String`)  -  Marker file name `"lvc-refresh-needed.json"`, resolved under the repository's Git local directory by `markerPath`.
- `TEMP_SUFFIX` (`String`)  -  Suffix `".tmp"` appended to the sibling temp file that receives the JSON before it is moved over the marker.
- `GSON` (`Gson`)  -  Pretty-printing `Gson` instance shared by `write` and `read`; configured once because the payload schema never changes.

---

## LvcRefreshMarker (Constructor)

### Signature
```java
private LvcRefreshMarker()
```

### Description
Private no-op constructor that prevents instantiation of this static utility class.

### Parameters
None.

### Returns
`LvcRefreshMarker` instance.

---

## write

### Signature
```java
public static Entry write(Path repositoryDirectory, String reason, @Nullable String targetCommit) throws IOException
```

### Description
Builds an `Entry` from `reason`, the optional target commit and `Instant.now().toString()`, then serializes it as pretty-printed JSON to `markerPath(repositoryDirectory)`, creating the parent directory first. The content is written through `LvcAtomicFiles.writeUtf8` with `tempPath` as the staging file, so readers never observe a half-written marker. Null `repositoryDirectory` or `reason` throw `NullPointerException`; I/O failures propagate as `IOException`, and the debug log line is emitted only after the write succeeded.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose Git local directory receives the marker; must not be null. |
| `reason` | `String` | Short tag recorded in the marker, e.g. `"clear"`, `"overlay_reload"` or a journal phase name; must not be null. |
| `targetCommit` | `String` | Commit name the refresh should land on, or `null` when the marker is not commit-specific. |

### Returns
`Entry`  -  the payload that was serialized, including the generated `createdAt` timestamp.

---

## exists

### Signature
```java
public static boolean exists(Path repositoryDirectory)
```

### Description
Reports whether the marker file is a regular file at `markerPath(repositoryDirectory)`. The check is a plain `Files.isRegularFile`, so no JSON is parsed and no `IOException` is declared; a missing file or a directory of the same name yields `false`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root to probe; must not be null. |

### Returns
`boolean`  -  `true` when a marker file is present.

---

## read

### Signature
```java
@Nullable
public static Entry read(Path repositoryDirectory) throws IOException
```

### Description
Returns `null` when no marker file exists; otherwise reads it as UTF-8 and deserializes the `Entry` with Gson. `JsonParseException`, `IllegalArgumentException` and `NullPointerException` raised while parsing are rethrown as `IOException("Invalid LVC refresh marker: " + path)` with the original exception as cause, so a corrupt marker is distinguishable from a missing one. A file whose content is the JSON literal `null` also deserializes to `null`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root holding the marker; must not be null. |

### Returns
`Entry`  -  the parsed marker payload, or `null` when the file is absent or contains JSON `null`.

---

## delete

### Signature
```java
public static void delete(Path repositoryDirectory) throws IOException
```

### Description
Deletes the marker file and its `tempPath` sibling, both via `Files.deleteIfExists`, so a leftover temp file from an interrupted `write` is cleaned up as well. The call is idempotent and logs a debug line after both deletions; an `IOException` from `Files.deleteIfExists` (for example a locked file) propagates and skips the log.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose marker should be cleared; must not be null. |

### Returns
`void`

---

## markerPath

### Signature
```java
private static Path markerPath(Path repositoryDirectory)
```

### Description
Resolves `MARKER_FILE` inside `LvcOperationJournal.gitLocalDirectory(repositoryDirectory)`, which is `<repository>/.git` when that directory exists and the repository root otherwise. All public members route through this method, so `write`, `exists`, `read` and `delete` always agree on one location.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root whose local directory should hold the marker. |

### Returns
`Path`  -  absolute-or-relative path of the marker file, derived from the supplied root.

---

## writeAtomic

### Signature
```java
private static void writeAtomic(Path path, String json) throws IOException
```

### Description
Thin adapter over `LvcAtomicFiles.writeUtf8(path, tempPath(path), json)`: the JSON is written and fsynced to the fixed temp sibling, moved over `path` atomically where the file system supports it, and the parent directory is fsynced. The temp file is deleted if the move fails, and the fixed temp name assumes operations on one repository are serialized by `LvcTaskRegistry`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Final marker path whose parent must already exist. |
| `json` | `String` | Complete serialized payload to publish. |

### Returns
`void`

---

## tempPath

### Signature
```java
private static Path tempPath(Path path)
```

### Description
Returns the marker's sibling temp path, formed as `path.getFileName() + TEMP_SUFFIX` in the same directory so the final move stays within one file system.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `path` | `Path` | Marker path to derive the temp sibling from. |

### Returns
`Path`  -  sibling path ending in `.tmp`.

---

## Entry

### Signature
```java
public record Entry(String reason, @Nullable String targetCommit, String createdAt)
```

### Description
Immutable payload stored in the marker file, with one component per JSON property. The accessors `reason()`, `targetCommit()` and `createdAt()` are generated by the record; no validation or normalization is performed, so `read` is the only gate on values produced from disk.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `reason` | `String` | Tag supplied by the writer explaining why a refresh is required. |
| `targetCommit` | `String` | Commit the refresh targets, or `null` when the marker is not commit-specific. |
| `createdAt` | `String` | Timestamp of the write, produced by `Instant.now().toString()` and stored verbatim. |

### Returns
`Entry` record instance  -  one deserialized marker payload.

---

## See Also

- **Software Detailed Design:** [LvcRefreshMarker_SDD.md](./LvcRefreshMarker_SDD.md)
