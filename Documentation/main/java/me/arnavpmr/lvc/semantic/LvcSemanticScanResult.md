# LvcSemanticScanResult

> **Software Detailed Documentation:** [LvcSemanticScanResult_SDD.md](./LvcSemanticScanResult_SDD.md)  
> **Source File:** [LvcSemanticScanResult.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanResult.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcSemanticScanResult (Constructor, six-argument)](#lvcsemanticscanresult-constructor-six-argument)
- [LvcSemanticScanResult (Constructor, canonical)](#lvcsemanticscanresult-constructor-canonical)
- [compare](#compare)
- [clean](#clean)
- [dirtyChunks](#dirtychunks)
- [knownChunks](#knownchunks)
- [withSamples](#withsamples)
- [See Also](#see-also)


## Usage

`LvcSemanticScanResult` summarizes how a live-world scan compares with the chunk hashes stored in a project's manifest. `compare` unions the expected tracked hashes, the scanned tracked hashes and the scan's unknown chunks, then classifies every chunk as unchanged, changed, added, removed or unknown; `LvcSemanticProjectOperations`, `LvcSemanticScanTask` and `LvcSemanticCommitTask` build results this way. The record is immutable, its accessors expose the counters directly, and `withSamples` adds per-block mismatch details for checkout and clear-area preflight. `clean`, `dirtyChunks` and `knownChunks` are pure derivations of the counters.

---

## Decomposition Diagram

Function-level call decomposition for `LvcSemanticScanResult.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcSemanticScanResult.java
skinparam packageStyle rectangle

rectangle "LvcSemanticScanResult.java" <<FileLevel>> as file_LvcSemanticScanResult {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcSemanticScanResult {
    component "LvcSemanticScanResult.java::<b>LvcSemanticScanResult()</b>" <<FunctionLevel>> as m_1
    component "LvcSemanticScanResult.java::<b>clean()</b>" <<FunctionLevel>> as m_2
    component "LvcSemanticScanResult.java::<b>compare()</b>" <<FunctionLevel>> as m_3
    component "LvcSemanticScanResult.java::<b>dirtyChunks()</b>" <<FunctionLevel>> as m_4
    component "LvcSemanticScanResult.java::<b>knownChunks()</b>" <<FunctionLevel>> as m_5
    component "LvcSemanticScanResult.java::<b>withSamples()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "contains()" as ext_2
cloud "of()" as ext_1

m_1 --> ext_1
m_2 <--> m_4
m_3 --> ext_2
m_3 <--> m_1
m_6 <--> m_1
@enduml
```

PlantUML sources: [light theme](LvcSemanticScanResult_decomposition_light.puml) · [dark theme](LvcSemanticScanResult_decomposition_dark.puml)

---

## Fields

- `siteId` (`String`)  -  Id of the site that was compared; copied verbatim from the `compare` argument and otherwise unused by the record.
- `unchangedChunks` (`int`)  -  Chunks present on both sides whose expected and scanned tracked hashes are equal.
- `changedChunks` (`int`)  -  Chunks present on both sides whose tracked hashes differ.
- `addedChunks` (`int`)  -  Chunks the scan found that the manifest does not track.
- `removedChunks` (`int`)  -  Chunks the manifest tracks that the scan did not produce.
- `unknownChunks` (`int`)  -  Chunks the scan reported as unreadable or unloaded; they are excluded from the known counts.
- `samples` (`List<LvcSemanticScanMismatch>`)  -  Immutable mismatch details attached later, empty for a plain `compare` result; never null because the canonical constructor applies `List.copyOf`.

---

## LvcSemanticScanResult (Constructor, six-argument)

### Signature
```java
public LvcSemanticScanResult(String siteId, int unchangedChunks, int changedChunks, int addedChunks,
                             int removedChunks, int unknownChunks)
```

### Description
Convenience constructor for a result without mismatch samples; it delegates to the canonical constructor with `List.of()`, so `samples()` is always an empty, non-null list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `siteId` | `String` | Site id to record; stored as given. |
| `unchangedChunks` | `int` | Number of matching chunks. |
| `changedChunks` | `int` | Number of chunks with differing hashes. |
| `addedChunks` | `int` | Number of chunks known only to the scan. |
| `removedChunks` | `int` | Number of chunks known only to the manifest. |
| `unknownChunks` | `int` | Number of unreadable/unloaded chunks reported by the scan. |

### Returns
`LvcSemanticScanResult` instance.

---

## LvcSemanticScanResult (Constructor, canonical)

### Signature
```java
public LvcSemanticScanResult
```

### Description
Compact canonical constructor for the seven components. It replaces `samples` with `List.copyOf(samples)`, which rejects a null list or null elements with `NullPointerException` and freezes the list for the record's lifetime; all other components are assigned directly by the compiler.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `siteId` | `String` | Site id to record; stored as given. |
| `unchangedChunks` | `int` | Number of matching chunks. |
| `changedChunks` | `int` | Number of chunks with differing hashes. |
| `addedChunks` | `int` | Number of chunks known only to the scan. |
| `removedChunks` | `int` | Number of chunks known only to the manifest. |
| `unknownChunks` | `int` | Number of unreadable/unloaded chunks reported by the scan. |
| `samples` | `List<LvcSemanticScanMismatch>` | Mismatch details; copied, must not be null and must not contain nulls. |

### Returns
`LvcSemanticScanResult` instance.

---

## compare

### Signature
```java
public static LvcSemanticScanResult compare(String siteId, Map<String, String> expectedTrackedHashes,
                                            LvcCaptureEngine.Result scan)
```

### Description
Builds the union of `expectedTrackedHashes` keys, `scan.trackedHashes()` keys and `scan.unknownChunks()`, then classifies each key exactly once: unknown keys are counted and skipped; a key missing from the expected map is added; a key missing from the scan is removed; equal hashes are unchanged; everything else is changed. The result carries no samples, so callers that need details call `withSamples` afterwards. The method performs no I/O and does not validate that the two maps use the same chunk-key format.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `siteId` | `String` | Site id copied into the result. |
| `expectedTrackedHashes` | `Map<String, String>` | Manifest-side tracked hashes keyed by chunk key, typically from `LvcSemanticRepository.computeTrackedHashesFromFullObjects`. |
| `scan` | `LvcCaptureEngine.Result` | Scan result whose `trackedHashes` and `unknownChunks` supply the world side; `scanSite` fills these while leaving `fullHashes` empty. |

### Returns
`LvcSemanticScanResult` with zeroed samples and counts covering every key in the union.

---

## clean

### Signature
```java
public boolean clean()
```

### Description
Returns `dirtyChunks() == 0 && unknownChunks == 0`. A scan is clean only when nothing differs and every tracked chunk could be read, so unknown chunks keep a structurally unchanged site dirty.

### Parameters
None.

### Returns
`true` when there are no dirty and no unknown chunks.

---

## dirtyChunks

### Signature
```java
public int dirtyChunks()
```

### Description
Returns `changedChunks + addedChunks + removedChunks`: the number of chunks that differ or exist on only one side. Unknown chunks are not included.

### Parameters
None.

### Returns
`int` count of dirty chunks.

---

## knownChunks

### Signature
```java
public int knownChunks()
```

### Description
Returns `unchangedChunks + changedChunks + addedChunks + removedChunks`, the number of chunks for which both sides produced a classification. It therefore equals the union key count minus `unknownChunks`.

### Parameters
None.

### Returns
`int` count of classified chunks.

---

## withSamples

### Signature
```java
public LvcSemanticScanResult withSamples(List<LvcSemanticScanMismatch> samples)
```

### Description
Returns a copy of this result with `samples` replaced and every counter and `siteId` preserved; the list is copied again by the canonical constructor. Checkout and clear-area preflight use it to attach a bounded mismatch sample to a result that was created by `compare`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `samples` | `List<LvcSemanticScanMismatch>` | Mismatch details to attach; non-null, copied, may be empty. |

### Returns
New `LvcSemanticScanResult` with the supplied samples.

---

## See Also

- **Software Detailed Design:** [LvcSemanticScanResult_SDD.md](./LvcSemanticScanResult_SDD.md)
