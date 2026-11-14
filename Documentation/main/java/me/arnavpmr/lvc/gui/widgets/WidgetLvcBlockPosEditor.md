# WidgetLvcBlockPosEditor

> **Software Detailed Documentation:** [WidgetLvcBlockPosEditor_SDD.md](./WidgetLvcBlockPosEditor_SDD.md)  
> **Source File:** [WidgetLvcBlockPosEditor.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBlockPosEditor.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [WidgetLvcBlockPosEditor (Constructor)](#widgetlvcblockposeditor-constructor)
- [setValue](#setvalue)
- [blurIfOutside](#blurifoutside)
- [setPosition](#setposition)
- [onMouseClickedImpl](#onmouseclickedimpl)
- [onMouseDraggedImpl](#onmousedraggedimpl)
- [onMouseReleasedImpl](#onmousereleasedimpl)
- [onKeyTypedImpl](#onkeytypedimpl)
- [onCharTypedImpl](#onchartypedimpl)
- [render](#render)
- [postRenderHovered](#postrenderhovered)
- [createField](#createfield)
- [updateValueFromFields](#updatevaluefromfields)
- [nudge](#nudge)
- [parseValue](#parsevalue)
- [blurFields](#blurfields)
- [getFieldRowY](#getfieldrowy)
- [getMoveButtonY](#getmovebuttony)
- [ValueListener](#valuelistener)
- [update](#update)
- [Axis](#axis)
- [label](#label)
- [CoordinateField](#coordinatefield)
- [CoordinateTextFieldListener](#coordinatetextfieldlistener)
- [onTextChange](#ontextchange)
- [See Also](#see-also)


## Usage

A fixed-height (`DEFAULT_HEIGHT` = 96 px) Litematica-style panel that edits a `BlockPos` as three integer text fields (`X:`/`Y:`/`Z:`), each with a plus/minus nudge button, plus one wide button that runs a caller-supplied action (in Gitmatica: "set origin to player"). `GuiLvcProjectEditor.createOriginEditor()` constructs it as a widget of the project editor and passes `this::updatePlacementOrigin`, the invalid-integer status callback and `this::setOriginToPlayer`; every edit is pushed through `ValueListener.update` immediately, so the host must persist the position and return `true` to acknowledge it. `initialValue` is dereferenced immediately (`NPE` if null). The child widgets are laid out from the constructor's `x`/`y`, so any later move must go through `setPosition`, which repositions the text fields, nudge buttons and action button together.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcBlockPosEditor.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBlockPosEditor.java
skinparam packageStyle rectangle

rectangle "WidgetLvcBlockPosEditor.java" <<FileLevel>> as file_WidgetLvcBlockPosEditor {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_WidgetLvcBlockPosEditor {
    component "WidgetLvcBlockPosEditor.java::<b>CoordinateField()</b>" <<FunctionLevel>> as m_1
    component "WidgetLvcBlockPosEditor.java::<b>WidgetLvcBlockPosEditor()</b>" <<FunctionLevel>> as m_2
    component "WidgetLvcBlockPosEditor.java::<b>blurFields()</b>" <<FunctionLevel>> as m_3
    component "WidgetLvcBlockPosEditor.java::<b>blurIfOutside()</b>" <<FunctionLevel>> as m_4
    component "WidgetLvcBlockPosEditor.java::<b>createField()</b>" <<FunctionLevel>> as m_5
    component "WidgetLvcBlockPosEditor.java::<b>getFieldRowY()</b>" <<FunctionLevel>> as m_6
    component "WidgetLvcBlockPosEditor.java::<b>getMoveButtonY()</b>" <<FunctionLevel>> as m_7
    component "WidgetLvcBlockPosEditor.java::<b>label()</b>" <<FunctionLevel>> as m_8
    component "WidgetLvcBlockPosEditor.java::<b>nudge()</b>" <<FunctionLevel>> as m_9
    component "WidgetLvcBlockPosEditor.java::<b>onCharTypedImpl()</b>" <<FunctionLevel>> as m_10
    component "WidgetLvcBlockPosEditor.java::<b>onKeyTypedImpl()</b>" <<FunctionLevel>> as m_11
    component "WidgetLvcBlockPosEditor.java::<b>onMouseClickedImpl()</b>" <<FunctionLevel>> as m_12
    component "WidgetLvcBlockPosEditor.java::<b>onMouseDraggedImpl()</b>" <<FunctionLevel>> as m_13
    component "WidgetLvcBlockPosEditor.java::<b>onMouseReleasedImpl()</b>" <<FunctionLevel>> as m_14
    component "WidgetLvcBlockPosEditor.java::<b>onTextChange()</b>" <<FunctionLevel>> as m_15
    component "WidgetLvcBlockPosEditor.java::<b>parseValue()</b>" <<FunctionLevel>> as m_16
    component "WidgetLvcBlockPosEditor.java::<b>postRenderHovered()</b>" <<FunctionLevel>> as m_17
    component "WidgetLvcBlockPosEditor.java::<b>render()</b>" <<FunctionLevel>> as m_18
    component "WidgetLvcBlockPosEditor.java::<b>setPosition()</b>" <<FunctionLevel>> as m_19
    component "WidgetLvcBlockPosEditor.java::<b>setValue()</b>" <<FunctionLevel>> as m_20
    component "WidgetLvcBlockPosEditor.java::<b>updateValueFromFields()</b>" <<FunctionLevel>> as m_21
  }
}

cloud "ellipsizeToWidth()" as ext_11
cloud "isMouseOver()" as ext_3
cloud "key()" as ext_6
cloud "of()" as ext_1
cloud "offset()" as ext_4
cloud "onCharTyped()" as ext_5
cloud "onKeyTyped()" as ext_7
cloud "onMouseClicked()" as ext_8
cloud "onMouseDragged()" as ext_9
cloud "onMouseReleased()" as ext_10
cloud "run()" as ext_2

m_2 --> ext_1
m_2 <--> m_5
m_2 <--> m_7
m_2 --> ext_2
m_2 --> m_20
m_4 --> ext_3
m_4 --> m_3
m_5 <--> m_6
m_5 --> m_9
m_5 --> m_1
m_9 <--> m_16
m_9 --> ext_2
m_9 --> ext_4
m_9 --> m_20
m_10 --> ext_5
m_11 --> ext_6
m_11 --> ext_7
m_12 --> ext_8
m_13 --> ext_9
m_14 --> ext_10
m_15 <--> m_21
m_17 --> m_17
m_18 --> m_18
m_18 --> ext_11
m_18 <--> m_6
m_18 <--> m_8
m_19 --> m_19
m_19 <--> m_6
m_19 <--> m_7
m_21 <--> m_16
m_21 --> ext_2
@enduml
```

PlantUML sources: [light theme](WidgetLvcBlockPosEditor_decomposition_light.puml) · [dark theme](WidgetLvcBlockPosEditor_decomposition_dark.puml)

---

## Fields

- `DEFAULT_HEIGHT` (`int`)  -  `96`, the height every instance reports to the layout code.
- `FIELD_X_OFFSET` (`int`)  -  `12`, left inset of the coordinate columns inside the widget.
- `FIELD_WIDTH` (`int`)  -  `68`, width of each integer text field.
- `FIELD_HEIGHT` (`int`)  -  `16`, height of each integer text field.
- `BUTTON_GAP` (`int`)  -  `4`, horizontal gap between a text field and its nudge button, and between the nudge column and the action button.
- `ROW_SPACING` (`int`)  -  `20`, vertical distance between the three coordinate rows.
- `HEADER_HEIGHT` (`int`)  -  `14`, vertical space reserved above the first row for the title line.
- `TITLE_TEXT_OFFSET` (`int`)  -  `5`, baseline offset of the title text from the widget top.
- `MOVE_BUTTON_OFFSET` (`int`)  -  `ROW_SPACING * 2 + 22` (= 62), distance from the end of the header to the action button row.
- `BUTTON_HEIGHT` (`int`)  -  `20`, height of the action button.
- `NUDGE_BUTTON_WIDTH` (`int`)  -  `16`, width of the icon nudge buttons.
- `PLUS_MINUS_HOVER` (`String`)  -  `"litematica.gui.button.hover.plus_minus_tip_ctrl_alt_shift"`, the Litematica translation key used as the nudge buttons' hover text.
- `title` (`String`)  -  Panel caption, translated by the caller; rendered ellipsized to the widget width.
- `valueListener` (`ValueListener`)  -  Sink for every committed position; its boolean result decides whether the editor accepts the change.
- `invalidValueListener` (`Runnable`)  -  Failure callback invoked when a field does not parse as an integer; Gitmatica uses it to raise the "invalid integer" status.
- `moveToPlayerListener` (`Runnable`)  -  Action run when the wide button is clicked; the widget itself never reads the player or world.
- `fields` (`List<CoordinateField>`)  -  Immutable three-element list in X, Y, Z order; index 0/1/2 map to `getX()`/`getY()`/`getZ()`.
- `moveToPlayerButton` (`ButtonGeneric`)  -  Wide action button placed below the coordinate rows; its label comes from the constructor.

---

## WidgetLvcBlockPosEditor (Constructor)

### Signature
```java
public WidgetLvcBlockPosEditor(int x, int y, int width, String title, String moveToPlayerLabel,
                               BlockPos initialValue, ValueListener valueListener,
                               Runnable invalidValueListener, Runnable moveToPlayerListener)
```

### Description
Stores the title and the three listeners, then builds the three `CoordinateField` rows through `createField` and the wide `ButtonGeneric` whose action listener runs `moveToPlayerListener`. The constructor finishes with `setValue(initialValue)`, which NPEs on a null position because the three `getX()/getY()/getZ()` calls are unguarded. `width` only affects the title ellipsis and the action button width (fixed at 100 px), not the coordinate geometry.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | Widget left edge in screen coordinates; field/button positions are derived from it. |
| `y` | `int` | Widget top edge; row positions come from `getFieldRowY`/`getMoveButtonY`. |
| `width` | `int` | Widget width used to ellipsize the title; the coordinate columns use fixed widths. |
| `title` | `String` | Panel caption, already translated. |
| `moveToPlayerLabel` | `String` | Label of the wide action button, already translated. |
| `initialValue` | `BlockPos` | Initial position written into the three fields; must not be null. |
| `valueListener` | `ValueListener` | Receives every parsed position; `true` means accepted. |
| `invalidValueListener` | `Runnable` | Invoked whenever the current field contents cannot be parsed. |
| `moveToPlayerListener` | `Runnable` | Invoked when the wide action button is clicked. |

### Returns
`WidgetLvcBlockPosEditor` instance.

---

## setValue

### Signature
```java
public void setValue(BlockPos value)
```

### Description
Writes the three components into the X/Y/Z text fields as decimal strings through `setValueWrapper`, replacing whatever the user typed. The method never calls `valueListener` itself; it is used for initialisation and to re-sync the fields after a nudge.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `BlockPos` | Position to display; must not be null. |

### Returns
`void`

---

## blurIfOutside

### Signature
```java
public void blurIfOutside(MouseButtonEvent click)
```

### Description
Drops focus from all three fields when the click coordinates are outside the widget rectangle (`!isMouseOver`). `GuiLvcProjectEditor.onMouseClicked` calls it before forwarding the click so a click elsewhere on the screen ends editing.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | The raw click; only its `x()`/`y()` are used. |

### Returns
`void`

---

## setPosition

### Signature
```java
public void setPosition(int x, int y)
```

### Description
Moves the widget and re-derives every child position: for each row the text field goes to `x + FIELD_X_OFFSET` and the nudge button one `BUTTON_GAP` after it at the same row Y, using `LvcGuiTextFields.setPosition` so the vanilla text/caret caches are refreshed; the action button is moved to `(x, getMoveButtonY())`. Children created in the constructor at the old origin are therefore always realigned.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `x` | `int` | New widget left edge. |
| `y` | `int` | New widget top edge. |

### Returns
`void`

---

## onMouseClickedImpl

### Signature
```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

### Description
Tries the nudge buttons first (returning `true` immediately when one consumes the click), then offers the click to each row's `TextFieldWrapper.mouseClicked`, and finally to the action button. Returns `true` when any child handled the click, so the host screen can tell that the editor consumed it.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Click event forwarded to the children. |
| `doubleClick` | `boolean` | Vanilla double-click flag, passed through unchanged. |

### Returns
`boolean`  -  `true` if a nudge button, a text field or the action button consumed the click.

---

## onMouseDraggedImpl

### Signature
```java
public boolean onMouseDraggedImpl(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

### Description
Forwards the drag to each row's `TextFieldWrapper.onMouseDragged` and stops at the first row that reports handling; used for text selection inside a field.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | Drag event with the current cursor position. |
| `dragXAmount` | `double` | Horizontal drag delta supplied by the base widget. |
| `dragYAmount` | `double` | Vertical drag delta supplied by the base widget. |

### Returns
`boolean`  -  `true` when a text field consumed the drag, otherwise `false`.

---

## onMouseReleasedImpl

### Signature
```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

### Description
Releases the press state of all three nudge buttons and of the action button; the release is unconditional, so it is safe to call for any button.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `click` | `MouseButtonEvent` | The release event. |

### Returns
`void`

---

## onKeyTypedImpl

### Signature
```java
protected boolean onKeyTypedImpl(KeyEvent input)
```

### Description
Finds the focused row and, on `KeyCodes.KEY_TAB`, blurs it and focuses the neighbour computed with `Math.floorMod(index + direction, fields.size())` where `direction` is `-1` with shift and `1` without, so tab cycles forward and shift-tab backward. Any other key is delegated to that row's `TextFieldWrapper.onKeyTyped`. Returns `false` when no row is focused.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `KeyEvent` | Key event; `key()` and `hasShiftDown()` drive the behaviour. |

### Returns
`boolean`  -  `true` when the tab cycle or the focused text field handled the key.

---

## onCharTypedImpl

### Signature
```java
protected boolean onCharTypedImpl(CharacterEvent input)
```

### Description
Offers the typed character to each row's `TextFieldWrapper.onCharTyped` in order and returns on the first field that accepts it, so only the focused field receives input.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `input` | `CharacterEvent` | Character event forwarded to the text fields. |

### Returns
`boolean`  -  `true` when a text field consumed the character.

---

## render

### Signature
```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Calls `super.render`, then draws the title at `y + TITLE_TEXT_OFFSET` after `LvcGuiText.ellipsizeToWidth` clips it to `width`. Each row then draws its axis label at `rowY + 5`, the text field through `TextFieldWrapper.draw` and the nudge button; the action button is rendered last. The panel draws no background or frame of its own.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X for hover states. |
| `mouseY` | `int` | Cursor Y for hover states. |
| `selected` | `boolean` | Selection flag forwarded to `super.render`. |

### Returns
`void`

---

## postRenderHovered

### Signature
```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

### Description
Lets each nudge button and the action button emit their hover tooltips. The nudge buttons show the `PLUS_MINUS_HOVER` Litematica tip, which documents the ctrl/alt/shift multipliers used by `nudge`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `ctx` | `GuiContext` | Draw context. |
| `mouseX` | `int` | Cursor X. |
| `mouseY` | `int` | Cursor Y. |
| `selected` | `boolean` | Unused by the buttons; passed as `false`. |

### Returns
`void`

---

## createField

### Signature
```java
private CoordinateField createField(Axis axis, int row)
```

### Description
Builds one coordinate row at the position for `row`: a `GuiTextFieldInteger` using the widget's `textRenderer`, a `TextFieldWrapper` of type `TextFieldType.INTEGER` bound to a `CoordinateTextFieldListener` for this widget, and an icon `ButtonGeneric` (`Icons.BUTTON_PLUS_MINUS_16`) whose action calls `nudge(axis, mouseButton)`. The row's Y is `getFieldRowY(row) + 2`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `axis` | `Axis` | Which component the row edits and nudges. |
| `row` | `int` | Zero-based row index used for the Y coordinate. |

### Returns
`CoordinateField` instance holding the text field, its wrapper and the nudge button.

---

## updateValueFromFields

### Signature
```java
private boolean updateValueFromFields()
```

### Description
Parses the three fields via `parseValue`; on failure it runs `invalidValueListener` and returns `false` without notifying `valueListener`. On success it returns `valueListener.update(value)` and does not rewrite the fields from the result.

### Parameters
None.

### Returns
`boolean`  -  result of `ValueListener.update`, or `false` when parsing failed.

---

## nudge

### Signature
```java
private void nudge(Axis axis, int mouseButton)
```

### Description
Parses the current fields, then offsets only the clicked axis by `amount`, where `amount` starts at `-1` for mouse button 1 and `1` otherwise and is multiplied by 100 with ctrl, 10 with shift and 5 with alt (so the modifiers compound). A parse failure runs `invalidValueListener` and returns; on success `valueListener.update(updated)` is called and the fields are rewritten through `setValue` only when it returns `true`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `axis` | `Axis` | Component to offset. |
| `mouseButton` | `int` | Mouse button of the click: `1` decrements, anything else increments. |

### Returns
`void`

---

## parseValue

### Signature
```java
private BlockPos parseValue()
```

### Description
Parses the trimmed contents of the three fields with `Integer.parseInt` and builds a `BlockPos`; if any field is empty, non-numeric or out of `int` range, the `NumberFormatException` is caught and `null` is returned.

### Parameters
None.

### Returns
`BlockPos`  -  the parsed position, or `null` when the fields do not parse.

---

## blurFields

### Signature
```java
private void blurFields()
```

### Description
Clears the focus flag on all three `TextFieldWrapper`s. Used by `blurIfOutside`.

### Parameters
None.

### Returns
`void`

---

## getFieldRowY

### Signature
```java
private int getFieldRowY(int row)
```

### Description
Returns `y + HEADER_HEIGHT + row * ROW_SPACING`, the top of the row's text field before the extra `+ 2` applied by `createField` and `setPosition`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `row` | `int` | Zero-based coordinate row index. |

### Returns
`int`  -  screen Y of the row.

---

## getMoveButtonY

### Signature
```java
private int getMoveButtonY()
```

### Description
Returns `y + HEADER_HEIGHT + MOVE_BUTTON_OFFSET`, the top of the action button row; with the default constants that is `y + 76`, so the 20 px button ends exactly at `DEFAULT_HEIGHT`.

### Parameters
None.

### Returns
`int`  -  screen Y of the action button.

---

## ValueListener

### Signature
```java
public interface ValueListener
{
    boolean update(BlockPos value);
}
```

### Description
Callback contract between the editor and its host. It is a plain functional interface declaring the single method `update`, and it is not annotated `@FunctionalInterface`; the implementation is expected to validate and persist the position and to report acceptance through the return value.

---

## update

### Signature
```java
boolean update(BlockPos value);
```

### Description
Receives a parsed position. The editor calls it on every text change and after every nudge; the return value decides whether `nudge` rewrites the fields and is propagated by `updateValueFromFields` to `CoordinateTextFieldListener`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `value` | `BlockPos` | The position parsed from the three fields; never null. |

### Returns
`boolean`  -  `true` when the change was accepted, `false` to signal rejection.

---

## Axis

### Signature
```java
private enum Axis
{
    X("X:"),
    Y("Y:"),
    Z("Z:");
```

### Description
Identifies one coordinate component and carries the label drawn in front of its field (`"X:"`, `"Y:"`, `"Z:"`). The enum is private and used for row ordering, labels and the `switch` in `nudge`; it stores the label in a private final field exposed through `label()`.

---

## label

### Signature
```java
private String label()
```

### Description
Returns the constant's display label (`"X:"`, `"Y:"`, `"Z:"`) for `render`.

### Parameters
None.

### Returns
`String`  -  the label declared on the constant.

---

## CoordinateField

### Signature
```java
private record CoordinateField(Axis axis, GuiTextFieldInteger textField,
                               TextFieldWrapper<GuiTextFieldInteger> wrapper,
                               ButtonGeneric nudgeButton)
```

### Description
Bundles the four objects that make up one coordinate row so the editor can iterate them as a list. The record is a plain immutable holder; the components are live widgets, so mutating them (position, focus, value) mutates the row.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `axis` | `Axis` | Component edited by this row. |
| `textField` | `GuiTextFieldInteger` | The integer input box. |
| `wrapper` | `TextFieldWrapper<GuiTextFieldInteger>` | Malilib wrapper that routes mouse/key input to the box. |
| `nudgeButton` | `ButtonGeneric` | Plus/minus icon button for this row. |

### Returns
`CoordinateField` instance.

---

## CoordinateTextFieldListener

### Signature
```java
private record CoordinateTextFieldListener(WidgetLvcBlockPosEditor widget)
        implements ITextFieldListener<GuiTextFieldInteger>
```

### Description
Bridges malilib's text-change notification back to the owning editor: the record holds the parent widget and forwards every change to `updateValueFromFields`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `widget` | `WidgetLvcBlockPosEditor` | The editor that receives the change notification. |

### Returns
`CoordinateTextFieldListener` instance.

---

## onTextChange

### Signature
```java
public boolean onTextChange(GuiTextFieldInteger textField)
```

### Description
Called by malilib whenever the field's text changes; it calls `widget.updateValueFromFields()` and always returns `false`, so the value push is a side effect and the notification does not report the change as consumed.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `textField` | `GuiTextFieldInteger` | The field that changed; not inspected, since the listener parses all three fields. |

### Returns
`boolean`  -  always `false`.

---

## See Also

- **Software Detailed Design:** [WidgetLvcBlockPosEditor_SDD.md](./WidgetLvcBlockPosEditor_SDD.md)
