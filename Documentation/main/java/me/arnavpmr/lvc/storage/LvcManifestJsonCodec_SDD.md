# LvcManifestJsonCodec — Software Detailed Design

> **API Documentation:** [LvcManifestJsonCodec.md](./LvcManifestJsonCodec.md)  
> **Source File:** [LvcManifestJsonCodec.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/storage/LvcManifestJsonCodec.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `decode()`](#6-decode)
- [7. `encode()`](#7-encode)
- [8. `hasLegacySerializedContent()`](#8-haslegacyserializedcontent)
- [9. `requireNotNull()`](#9-requirenotnull)


## Usage

`LvcSemanticRepository` is the main caller: it decodes `lvc.json` when reading a project or a commit and encodes it when writing versioned files, then hydrates the site hash references from the external hash-index files that the JSON only names. `LvcSemanticMergeEngine` encodes the base, current, and incoming manifests to compare them during a semantic merge. The codec is stateless and runs on whatever thread the calling repository or task occupies, typically the client task scheduler.

---

## 1. Overview

`LvcManifestJsonCodec` maps the `LvcManifest` record graph to the repository's `lvc.json` wire format and back. The wire schema is deliberately narrower than the in-memory model: only `format`, `name`, and `sites` are written, and each site contributes `id`, `name`, `dimension`, `regions`, and `hash_index`. Chunk hash maps are not serialized because they are stored per site in separate hash-index files, and the content block is not serialized because the format is fixed by `LvcManifest.Content.defaultContent()`; older manifests that still contain a `content` object are read successfully but rewritten without it, which `hasLegacySerializedContent` exists to report.

Decoding rebuilds `LvcManifest.Site` values with empty `fullHashes` and `trackedHashes`, lets the site constructor default a missing `hash_index` to `LvcContentFormat.defaultHashIndexPath(id)`, and finishes with `LvcManifest.validate()`. That means the codec is only a syntax layer: format-tag, name, site-id uniqueness, region validity, hash-path safety, and hash-ref checks all live in the model's validation methods and raise `IllegalArgumentException`.

Nested types:

- `ManifestJson` - private record `(String format, String name, List<SiteJson> sites)` that mirrors the root object; its component names are the JSON keys.
- `SiteJson` - private record `(String id, String name, String dimension, List<LvcManifest.Region> regions, @SerializedName("hash_index") String hashIndex)` that mirrors one site entry and maps the `hashIndex` component to the `hash_index` key.

---

## Decomposition Diagram

Function-level call decomposition for `LvcManifestJsonCodec.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/storage/LvcManifestJsonCodec.java
skinparam packageStyle rectangle

rectangle "LvcManifestJsonCodec.java" <<FileLevel>> as file_LvcManifestJsonCodec {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcManifestJsonCodec {
    component "LvcManifestJsonCodec.java::<b>LvcManifestJsonCodec()</b>" <<FunctionLevel>> as m_1
    component "LvcManifestJsonCodec.java::<b>ManifestJson()</b>" <<FunctionLevel>> as m_2
    component "LvcManifestJsonCodec.java::<b>decode()</b>" <<FunctionLevel>> as m_3
    component "LvcManifestJsonCodec.java::<b>encode()</b>" <<FunctionLevel>> as m_4
    component "LvcManifestJsonCodec.java::<b>hasLegacySerializedContent()</b>" <<FunctionLevel>> as m_5
    component "LvcManifestJsonCodec.java::<b>requireNotNull()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "LvcManifest()" as ext_4
cloud "Site()" as ext_1
cloud "defaultContent()" as ext_5
cloud "id()" as ext_2
cloud "of()" as ext_3
cloud "validate()" as ext_6

m_3 <--> m_6
m_3 --> ext_1
m_3 --> ext_2
m_3 --> ext_3
m_3 --> ext_4
m_3 --> ext_5
m_3 --> ext_6
m_4 --> ext_2
m_4 --> m_2
@enduml
```

PlantUML sources: [light theme](LvcManifestJsonCodec_decomposition_light.puml) · [dark theme](LvcManifestJsonCodec_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.storage;
```

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonElement;
import com.google.gson.JsonParser;
import com.google.gson.annotations.SerializedName;
import me.arnavpmr.lvc.model.LvcManifest;
```

- `java.util.ArrayList`, `List`, `Map`  -  building the DTO site list and supplying the empty hash maps for decoded sites.
- `com.google.gson.Gson`, `GsonBuilder`, `JsonElement`, `JsonParser`, `com.google.gson.annotations.SerializedName`  -  reflection-based binding, the pretty-printing instance, and the legacy-content probe.
- `me.arnavpmr.lvc.model.LvcManifest`  -  the record graph being mapped, including its nested `Site`, `Region`, and `Content` types.

---

## 3. Class Declaration

```java
public final class LvcManifestJsonCodec
{
```

A `final` utility class with one static field and static methods only; the private constructor prevents instantiation and there is no inheritance or interface.

---

## 4. Instance Fields

```java
private static final Gson GSON;
```

| Field | Type | Description |
|-------|------|-------------|
| `GSON` | `Gson` | Single thread-safe `Gson` configured with `setPrettyPrinting()`; used by `decode` and `encode`. Null fields are omitted from output because `serializeNulls` is not enabled. |

---

## 5. Constructor

```java
private LvcManifestJsonCodec()
```

Empty private constructor that makes the class non-instantiable; all state lives in the static `GSON` instance.

---

## 6. `decode()`

```java
public static LvcManifest decode(String json)
```

Binds `json` to `ManifestJson` with `GSON.fromJson`; a null result - which Gson returns for null, empty, or literal `null` input - becomes `IllegalArgumentException("LVC manifest JSON is empty")`. It then requires `manifest.sites()` through `requireNotNull`, so a document without a `sites` array fails with `IllegalArgumentException("LVC sites must not be null")`, and maps each `SiteJson` to `new LvcManifest.Site(id, name, dimension, regions, hashIndex, Map.of(), Map.of())`. Site construction can itself fail before validation: a missing `id` with no `hash_index` hits `LvcContentFormat.defaultHashIndexPath(null)`, and a missing `regions` array fails `List.copyOf` with a `NullPointerException`. The result is built with `LvcManifest.Content.defaultContent()` - replacing any serialized content block - and passed through `validate()`, which enforces the format tag, project name, unique site ids, region shapes, `hash_index` path safety, and hash-map consistency.

---

## 7. `encode()`

```java
public static String encode(LvcManifest manifest)
```

Allocates a `List<SiteJson>` sized to `manifest.sites().size()`, converts each site with `new SiteJson(site.id(), site.name(), site.dimension(), site.regions(), site.hashIndex())`, and serializes `new ManifestJson(manifest.format(), manifest.name(), sites)` through the pretty-printing `GSON`. Hash references, tracked hashes, and the content block never reach the output, so a decoded copy starts with default content and empty hash maps until the repository hydrates them from the hash-index files. The method performs no validation and no null checks; a null manifest fails at `manifest.sites()`, and null site components are simply omitted from the JSON by Gson, producing a document that `decode` will later reject.

---

## 8. `hasLegacySerializedContent()`

```java
public static boolean hasLegacySerializedContent(String json)
```

Parses `json` leniently with `JsonParser.parseString` and returns true only when the parsed element is non-null, is a JSON object, and `has("content")` on that object. `LvcSemanticRepository` calls it on every manifest it reads so diagnostics can record that a legacy embedded content block is being ignored and will disappear on the next write. Malformed JSON throws `JsonSyntaxException`; the null check is defensive because `parseString` normally yields `JsonNull` rather than null for empty input.

---

## 9. `requireNotNull()`

```java
private static <T> T requireNotNull(T value, String label)
```

Generic guard used by `decode`: returns `value` when non-null and otherwise throws `IllegalArgumentException("LVC " + label + " must not be null")`. The label is the model field name, so the exception identifies which manifest array was absent.
