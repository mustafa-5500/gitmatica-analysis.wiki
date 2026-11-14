# LvcTrackingOverlayRegistry

> **Software Detailed Documentation:** [LvcTrackingOverlayRegistry_SDD.md](./LvcTrackingOverlayRegistry_SDD.md)  
> **Source File:** [LvcTrackingOverlayRegistry.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRegistry.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcTrackingOverlayRegistry (Constructor)](#lvctrackingoverlayregistry-constructor)
- [entry](#entry)
- [put](#put)
- [remove](#remove)
- [origin](#origin)
- [putOrigin](#putorigin)
- [removeOrigin](#removeorigin)
- [key](#key)
- [See Also](#see-also)


## Usage

`LvcTrackingOverlayRegistry` is the in-memory index from a repository root to the `LvcTrackingOverlayEntry` currently attached to Litematica, plus the last known placement origin for that repository. [`LvcTrackingOverlayService`](LvcTrackingOverlayService.md) reads it before falling back to scanning Litematica's placement list, writes it from `trackOverlay` and `cacheTrackingOverlayOrigin`, and removes entries when the overlay disappears. State is per-process and never persisted: after a restart the map is empty and the service has to rediscover the placement. Both maps are plain `HashMap`s without synchronization, so callers confine access to the client thread that drives overlay operations, and every key is normalized through `key`.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayRegistry.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRegistry.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayRegistry.java" <<FileLevel>> as file_LvcTrackingOverlayRegistry {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayRegistry {
    component "LvcTrackingOverlayRegistry.java::<b>LvcTrackingOverlayRegistry()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackingOverlayRegistry.java::<b>entry()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackingOverlayRegistry.java::<b>key()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackingOverlayRegistry.java::<b>origin()</b>" <<FunctionLevel>> as m_4
    component "LvcTrackingOverlayRegistry.java::<b>put()</b>" <<FunctionLevel>> as m_5
    component "LvcTrackingOverlayRegistry.java::<b>putOrigin()</b>" <<FunctionLevel>> as m_6
    component "LvcTrackingOverlayRegistry.java::<b>remove()</b>" <<FunctionLevel>> as m_7
    component "LvcTrackingOverlayRegistry.java::<b>removeOrigin()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "normalize()" as ext_1

m_2 <--> m_3
m_3 --> ext_1
m_4 <--> m_3
m_5 --> m_5
m_5 <--> m_3
m_6 --> m_5
m_6 <--> m_3
m_7 <--> m_7
m_7 <--> m_3
m_8 <--> m_7
m_8 <--> m_3
@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayRegistry_decomposition_light.puml) · [dark theme](LvcTrackingOverlayRegistry_decomposition_dark.puml)

---

## Fields

- `ENTRIES` (`Map<Path, LvcTrackingOverlayEntry>`)  -  Private static `HashMap` holding the active overlay entry per normalized repository path. Values are package-private records that pair the overlay with a nullable descriptor; mutated only by `put` and `remove`.
- `ORIGINS` (`Map<Path, BlockPos>`)  -  Private static `HashMap` holding the last known placement origin per normalized repository path. It lets a project be placed again when its Litematica placement is missing, and always stores an immutable `BlockPos`.

---

## LvcTrackingOverlayRegistry (Constructor)

### Signature
```java
private LvcTrackingOverlayRegistry()
```

### Description
Empty private constructor that keeps this static registry non-instantiable.

### Parameters
None.

### Returns
`LvcTrackingOverlayRegistry` instance.

---

## entry

### Signature
```java
@Nullable
static LvcTrackingOverlayEntry entry(Path repositoryDirectory)
```

### Description
Looks up the tracked overlay entry for the repository's normalized key. Returns `null` when the repository currently has no tracked overlay, which the service treats as "not attached yet" and follows with a placement-list scan.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; normalized internally, must be non-null. |

### Returns
`LvcTrackingOverlayEntry`  -  the tracked entry, or `null`.

---

## put

### Signature
```java
static void put(Path repositoryDirectory, LvcTrackingOverlayEntry entry)
```

### Description
Stores the entry under the repository's normalized key, replacing any previous entry. Called by `LvcTrackingOverlayService.trackOverlay` after an overlay is created, restored or re-wrapped, always together with `putOrigin` for the same placement.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; normalized internally. |
| `entry` | `LvcTrackingOverlayEntry` | Overlay plus optional descriptor to remember. |

### Returns
`void`

---

## remove

### Signature
```java
@Nullable
static LvcTrackingOverlayEntry remove(Path repositoryDirectory)
```

### Description
Removes and returns the entry for the repository. The service uses the removed entry to find the Litematica placement it must unregister, and treats `null` as "nothing attached"; removal is also used when a stored overlay no longer matches Litematica's placement list.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; normalized internally. |

### Returns
`LvcTrackingOverlayEntry`  -  the removed entry, or `null` when none was tracked.

---

## origin

### Signature
```java
@Nullable
static BlockPos origin(Path repositoryDirectory)
```

### Description
Returns the cached placement origin for the repository, or `null` when no origin has been remembered. The service falls back to it when `findTrackingPlacement` cannot find the Litematica placement, so the overlay can be recreated at the last known position.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; normalized internally. |

### Returns
`BlockPos`  -  immutable cached origin, or `null`.

---

## putOrigin

### Signature
```java
static void putOrigin(Path repositoryDirectory, BlockPos origin)
```

### Description
Caches the placement origin for the repository, storing `origin.immutable()` so that later mutation of the caller's block position cannot corrupt the registry. Called whenever an overlay is tracked and when the service seeds an origin before a placement exists.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; normalized internally. |
| `origin` | `BlockPos` | Current placement origin; may be a mutable position, since an immutable copy is stored. |

### Returns
`void`

---

## removeOrigin

### Signature
```java
static void removeOrigin(Path repositoryDirectory)
```

### Description
Drops the cached origin for the repository. `LvcTrackingOverlayService.closeTrackingOverlay` reaches it through the private `removeTrackingOverlay(repositoryDirectory, false)`, so closing a project or switching away from it discards the remembered position; a plain reload keeps and refreshes the origin instead.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; normalized internally. |

### Returns
`void`

---

## key

### Signature
```java
static Path key(Path repositoryDirectory)
```

### Description
Returns the canonical registry key: `repositoryDirectory.toAbsolutePath().normalize()`. Every other method runs its argument through this method, so a relative and an absolute reference to the same repository resolve to the same entry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `repositoryDirectory` | `Path` | Repository root; must be non-null. |

### Returns
`Path`  -  absolute normalized repository path.

---

## See Also

- **Software Detailed Design:** [LvcTrackingOverlayRegistry_SDD.md](./LvcTrackingOverlayRegistry_SDD.md)
