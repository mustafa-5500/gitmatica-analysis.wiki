# LvcGuiText

> **Software Detailed Documentation:** [LvcGuiText_SDD.md](./LvcGuiText_SDD.md)  
> **Source File:** [LvcGuiText.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcGuiText.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [LvcGuiText (Constructor)](#lvcguitext-constructor)
- [ellipsizeToWidth](#ellipsizetowidth)
- [wrapTextToWidth](#wraptexttowidth)
- [wrapTextToWidths](#wraptexttowidths)
- [wrapParagraphToWidths](#wrapparagraphtowidths)
- [wrapLongWordToWidth](#wraplongwordtowidth)
- [See Also](#see-also)


## Usage

`LvcGuiText` holds the pure text-fitting helpers shared by the Gitmatica screens: turning a long label into an ellipsized single line, or a message into word-wrapped lines that fit a pixel width. Every method is static and receives the measuring function as a `ToIntFunction<String>`, so the class works with any font renderer; callers in practice pass `this::getStringWidth` from a `GuiBase`. The class is never instantiated, keeps no state, and only reads the strings it is given.

---

## Decomposition Diagram

Function-level call decomposition for `LvcGuiText.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcGuiText.java
skinparam packageStyle rectangle

rectangle "LvcGuiText.java" <<FileLevel>> as file_LvcGuiText {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcGuiText {
    component "LvcGuiText.java::<b>LvcGuiText()</b>" <<FunctionLevel>> as m_1
    component "LvcGuiText.java::<b>ellipsizeToWidth()</b>" <<FunctionLevel>> as m_2
    component "LvcGuiText.java::<b>wrapLongWordToWidth()</b>" <<FunctionLevel>> as m_3
    component "LvcGuiText.java::<b>wrapParagraphToWidths()</b>" <<FunctionLevel>> as m_4
    component "LvcGuiText.java::<b>wrapTextToWidth()</b>" <<FunctionLevel>> as m_5
    component "LvcGuiText.java::<b>wrapTextToWidths()</b>" <<FunctionLevel>> as m_6
  }
}

cloud "of()" as ext_1

m_4 <--> m_3
m_5 <--> m_6
m_6 --> m_4
m_6 --> ext_1
@enduml
```

PlantUML sources: [light theme](LvcGuiText_decomposition_light.puml) · [dark theme](LvcGuiText_decomposition_dark.puml)

---

## LvcGuiText (Constructor)

### Signature
```java
private LvcGuiText()
```

### Description
Private no-op constructor that prevents instantiation of this static utility class.

### Parameters
None.

### Returns
`LvcGuiText` instance.

---

## ellipsizeToWidth

### Signature
```java
public static String ellipsizeToWidth(String text, int maxWidth, ToIntFunction<String> width)
```

### Description
Returns `text` unchanged when it already fits `maxWidth`; otherwise truncates it at a character boundary and appends `"..."` so the result fits. A non-positive `maxWidth` yields `""`. When even `"..."` is wider than the budget, the widest fitting prefix of the dots is returned, or `""` when nothing fits. Assuming additive widths, every returned string stays within `maxWidth`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `String` | Label to fit; may be empty, must not be `null`. |
| `maxWidth` | `int` | Pixel budget; `<= 0` produces an empty string. |
| `width` | `ToIntFunction<String>` | Measures the rendered width of a candidate string, typically the screen's `getStringWidth`. |

### Returns
`String` -  the original text, a truncated text plus `"..."`, a truncated `"..."`, or `""`; never `null`.

---

## wrapTextToWidth

### Signature
```java
public static List<String> wrapTextToWidth(String text, int maxWidth, ToIntFunction<String> width)
```

### Description
Convenience overload that word-wraps with the same budget for the first and every later line by delegating to `wrapTextToWidths(text, maxWidth, maxWidth, width)`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `String` | Message to wrap; may contain line breaks. |
| `maxWidth` | `int` | Pixel budget applied to every line. |
| `width` | `ToIntFunction<String>` | Measures the rendered width of a candidate line. |

### Returns
`List<String>` -  wrapped lines in draw order; never empty.

---

## wrapTextToWidths

### Signature
```java
public static List<String> wrapTextToWidths(String text, int firstLineWidth, int subsequentLineWidth, ToIntFunction<String> width)
```

### Description
Splits `text` on any line break (`\R`, with a `-1` limit so trailing empty paragraphs survive) and word-wraps each paragraph, giving the first produced line `firstLineWidth` and every later line `subsequentLineWidth`. Blank paragraphs contribute an empty line, which callers can use to preserve vertical spacing. The result is `List.of("")` when no line is produced.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `text` | `String` | Message to wrap; `\n`, `\r\n` and other `\R` separators start new paragraphs. |
| `firstLineWidth` | `int` | Pixel budget for the very first line of the result. |
| `subsequentLineWidth` | `int` | Pixel budget for all later lines, including the first line of later paragraphs. |
| `width` | `ToIntFunction<String>` | Measures the rendered width of a candidate line. |

### Returns
`List<String>` -  mutable list of wrapped lines; one empty string when `text` yields nothing.

---

## wrapParagraphToWidths

### Signature
```java
private static void wrapParagraphToWidths(String paragraph, int firstLineWidth, int subsequentLineWidth, ToIntFunction<String> width, List<String> lines)
```

### Description
Implements the word-wrapping loop for one paragraph and appends the produced lines to `lines`. Blank input adds a single `""`; otherwise words are split on `\s+` and packed greedily, and a word that cannot fit on its own line is passed to `wrapLongWordToWidth` for character-level breaking. The first-line budget applies only while `lines` is still empty, so it is effectively consumed by the first paragraph.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `paragraph` | `String` | One line-break-free paragraph, possibly blank. |
| `firstLineWidth` | `int` | Budget used while the output list is still empty. |
| `subsequentLineWidth` | `int` | Budget used for every other line. |
| `width` | `ToIntFunction<String>` | Measures the rendered width of a candidate line. |
| `lines` | `List<String>` | Output accumulator; appended to, never cleared. |

### Returns
`void`

---

## wrapLongWordToWidth

### Signature
```java
private static String wrapLongWordToWidth(String word, int maxWidth, ToIntFunction<String> width, List<String> lines)
```

### Description
Breaks a single word that is wider than the budget by walking its characters and flushing the accumulated chunk to `lines` whenever adding the next character would overflow. A character that is itself wider than `maxWidth` is still appended to an empty builder, so the method guarantees at most one over-wide character per emitted line rather than an infinite loop.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `word` | `String` | Word to break; must not be blank. |
| `maxWidth` | `int` | Pixel budget per emitted chunk. |
| `width` | `ToIntFunction<String>` | Measures the rendered width of a candidate chunk. |
| `lines` | `List<String>` | Output accumulator for the flushed chunks. |

### Returns
`String` -  the trailing chunk, which the caller installs as the current line.

---

## See Also

- **Software Detailed Design:** [LvcGuiText_SDD.md](./LvcGuiText_SDD.md)
