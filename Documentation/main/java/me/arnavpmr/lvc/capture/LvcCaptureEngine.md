# LvcCaptureEngine

> **Software Detailed Documentation:** [LvcCaptureEngine_SDD.md](./LvcCaptureEngine_SDD.md)  
> **Source File:** [LvcCaptureEngine.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/capture/LvcCaptureEngine.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcCaptureEngine (Constructor)](#lvccaptureengine-constructor)
- [captureSite (Path)](#capturesite-path)
- [scanSite](#scansite)
- [captureSite (session)](#capturesite-session)
- [Result (record)](#result-record)
- [Result (Constructor)](#result-constructor)
- [Result (Constructor: full hashes)](#result-constructor-full-hashes)
- [Result (Constructor: full hashes, unknown chunks)](#result-constructor-full-hashes-unknown-chunks)
- [See Also](#see-also)


## Usage

`LvcCaptureEngine` is the entry point that turns a placed site into per-chunk hashes: `captureSite` performs a full capture that also writes content-addressed chunk objects to the repository, while `scanSite` performs the same world reads without writing anything and returns tracked hashes only. Both build a `LvcSiteWorkPlan` and a `LvcCaptureSession`, run the session to completion on the calling thread, and return its `Result`; nothing is scheduled or chunked, so callers such as `LvcSemanticRepository` and the semantic tasks invoke them from a worker thread. The class is never instantiated, and callers must supply a `LvcWorldReader` bound to the authoritative world for the site's dimension.

---

## Decomposition Diagram

Function-level call decomposition for `LvcCaptureEngine.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/capture/LvcCaptureEngine.java
skinparam packageStyle rectangle

rectangle "LvcCaptureEngine.java" <<FileLevel>> as file_LvcCaptureEngine {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcCaptureEngine {
    component "LvcCaptureEngine.java::<b>LvcCaptureEngine()</b>" <<FunctionLevel>> as m_1
    component "LvcCaptureEngine.java::<b>Result()</b>" <<FunctionLevel>> as m_2
    component "LvcCaptureEngine.java::<b>captureSite()</b>" <<FunctionLevel>> as m_3
    component "LvcCaptureEngine.java::<b>scanSite()</b>" <<FunctionLevel>> as m_4
  }
}

cloud "LvcCaptureSession()" as ext_1
cloud "create()" as ext_2
cloud "isComplete()" as ext_3
cloud "processNextChunk()" as ext_4
cloud "result()" as ext_5

m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_4 <--> m_3
@enduml
```

PlantUML sources: [light theme](LvcCaptureEngine_decomposition_light.puml) · [dark theme](LvcCaptureEngine_decomposition_dark.puml)

---

## LvcCaptureEngine (Constructor)

### Signature
```java
private LvcCaptureEngine()
```

### Description
Private no-op constructor that keeps this two-entry-point façade non-instantiable; all behavior is static and the only nested type is the `Result` record.

### Parameters
None.

### Returns
`LvcCaptureEngine` instance.

---

## captureSite (Path)

### Signature
```java
public static Result captureSite(Path repositoryDirectory, LvcManifest.Site site, LvcSitePlacement placement,
                                     LvcWorldReader worldReader) throws IOException
```

### Description
Runs a full capture for `site` at `placement`. It delegates to the private overload with an object-id resolver that calls `LvcChunkStore.writeObjectIfMissing(repositoryDirectory, objectId, bytes)`, `allowUnknownChunks` set to `false`, and `computeFullHashes` set to `true`, so every tracked chunk must be readable or the capture fails. Objects are content-addressed, so chunks already present in the repository are not rewritten; the returned `Result` has matching keys in `fullHashes()` and `trackedHashes()` and an empty `unknownChunks()`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root under which `objects/` is written; must be non-null and writable. |
| `site` | `LvcManifest.Site` | Site whose regions define what is captured; must be non-null and already validated by the manifest. |
| `placement` | `LvcSitePlacement` | Placement giving the world origin of the site; must be non-null. |
| `worldReader` | `LvcWorldReader` | Reader over the authoritative world; must be non-null and bound to the placement's dimension. |

### Returns
`Result`  -  full and tracked hashes for every captured chunk, with an empty unknown-chunk set.

---

## scanSite

### Signature
```java
public static Result scanSite(LvcManifest.Site site, LvcSitePlacement placement,
                                  LvcWorldReader worldReader) throws IOException
```

### Description
Reads the site without writing to the repository. It delegates with a `null` object-id resolver, `allowUnknownChunks` set to `true`, and `computeFullHashes` set to `false`: no object bytes are encoded or stored, unreadable chunks are skipped and recorded by key instead of aborting, and only tracked hashes are produced. The result therefore has an empty `fullHashes()` map, a `trackedHashes()` entry for every readable chunk, and an `unknownChunks()` entry for every chunk the reader could not read.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site to scan; non-null. |
| `placement` | `LvcSitePlacement` | Placement giving the world origin; non-null. |
| `worldReader` | `LvcWorldReader` | Reader over the world being compared; non-null. |

### Returns
`Result`  -  tracked hashes only, plus the keys of chunks that could not be read.

---

## captureSite (session)

### Signature
```java
private static Result captureSite(LvcManifest.Site site, LvcSitePlacement placement,
                                      LvcWorldReader worldReader, LvcCaptureSession.ObjectIdResolver objectIdResolver,
                                      boolean allowUnknownChunks, boolean computeFullHashes) throws IOException
```

### Description
Shared implementation of the two public entry points. It builds `LvcSiteWorkPlan.create(site, placement)` and a `LvcCaptureSession` over it with the supplied reader, resolver, and flags, then drains the session with `while (!session.isComplete()) session.processNextChunk();` and returns `session.result()`. The loop is synchronous and has no yield or chunk budget, so it holds the calling thread for the whole site; the first `IOException` propagates immediately and abandons the partially filled session. `LvcCaptureSession`'s constructor rejects `computeFullHashes` with a `null` resolver by throwing `IllegalArgumentException("LVC full capture requires an object id resolver")`, which no caller of this method triggers.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `site` | `LvcManifest.Site` | Site to capture; passed to `LvcSiteWorkPlan.create`. |
| `placement` | `LvcSitePlacement` | Placement supplying the origin. |
| `worldReader` | `LvcWorldReader` | Reader used for every block-state, block-entity, and entity read. |
| `objectIdResolver` | `LvcCaptureSession.ObjectIdResolver` | Sink for encoded objects; `null` when only tracked hashes are needed. |
| `allowUnknownChunks` | `boolean` | `true` records unreadable chunks in the result, `false` throws `LvcUserActionException` instead. |
| `computeFullHashes` | `boolean` | `true` encodes and hashes full chunk objects through the resolver, `false` computes tracked hashes only. |

### Returns
`Result`  -  the completed session's result; `computeFullHashes` and `objectIdResolver` must agree, because `LvcCaptureSession` requires a resolver whenever full hashes are computed.

---

## Result (record)

### Signature
```java
public record Result(Map<String, String> fullHashes, Map<String, String> trackedHashes, Set<String> unknownChunks)
```

### Description
Nested record carrying one capture or scan outcome. `fullHashes` and `trackedHashes` map a chunk key (`LvcChunkCoordinate.key()`, form `x,y,z`) to a `sha256:` object id; a full capture fills both with the same keys, while a scan fills only `trackedHashes`. `unknownChunks` holds the keys of chunks whose tracked positions could not be read. Maps and sets are immutable snapshots, so a `Result` can be handed to another thread.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullHashes` | `Map<String, String>` | Chunk key to full-object id; empty for a scan. |
| `trackedHashes` | `Map<String, String>` | Chunk key to tracked-content id; always populated for readable chunks. |
| `unknownChunks` | `Set<String>` | Chunk keys that were skipped because the reader could not read them. |

### Returns
`Result` instance.

---

## Result (Constructor)

### Signature
```java
public Result
```

### Description
Compact canonical constructor that snapshots all three components with `Map.copyOf`/`Set.copyOf`, so null arguments or null keys/values fail with `NullPointerException` and the record cannot change through the caller's collections. It then enforces the cross-field invariant that a non-empty `fullHashes` map must have exactly the same key set as `trackedHashes`, throwing `IllegalArgumentException("LVC capture full hashes and tracked hashes must have matching keys")` otherwise; an empty `fullHashes` map skips the check, which is what makes scan results valid. Hash strings themselves are not validated here.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullHashes` | `Map<String, String>` | Full-object ids by chunk key; non-null, null-free, and either empty or keyed like `trackedHashes`. |
| `trackedHashes` | `Map<String, String>` | Tracked-content ids by chunk key; non-null and null-free. |
| `unknownChunks` | `Set<String>` | Skipped chunk keys; non-null and null-free. |

### Returns
`Result` instance.

---

## Result (Constructor: full hashes)

### Signature
```java
public Result(Map<String, String> fullHashes)
```

### Description
Convenience constructor for a successful full capture in which every chunk produced both hashes: it passes the same map as `fullHashes`, `trackedHashes`, and an empty unknown set. The key sets are identical by construction, so the canonical constructor's consistency check always passes. Integration tests use it to build an expected result from a manifest's full hashes.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullHashes` | `Map<String, String>` | Full hashes by chunk key; also used as the tracked hashes. |

### Returns
`Result` instance.

---

## Result (Constructor: full hashes, unknown chunks)

### Signature
```java
public Result(Map<String, String> fullHashes, Set<String> unknownChunks)
```

### Description
Convenience constructor for a full capture that also reports skipped chunks: it passes `fullHashes` for both hash maps and the supplied set as unknown chunks. It keeps the hashes a capture did compute while flagging chunks it could not read; no production caller uses this overload today  -  `LvcCaptureSession.result()` passes all three components explicitly and the one-argument overload covers the test usage.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `fullHashes` | `Map<String, String>` | Full hashes by chunk key; also used as the tracked hashes. |
| `unknownChunks` | `Set<String>` | Chunk keys to report as unreadable. |

### Returns
`Result` instance.

---

## See Also

- **Software Detailed Design:** [LvcCaptureEngine_SDD.md](./LvcCaptureEngine_SDD.md)
