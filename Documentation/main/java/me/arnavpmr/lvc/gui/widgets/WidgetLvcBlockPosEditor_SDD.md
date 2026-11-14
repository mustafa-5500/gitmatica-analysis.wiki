# WidgetLvcBlockPosEditor — Software Detailed Design

> **API Documentation:** [WidgetLvcBlockPosEditor.md](./WidgetLvcBlockPosEditor.md)  
> **Source File:** [WidgetLvcBlockPosEditor.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/WidgetLvcBlockPosEditor.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `setValue()`](#6-setvalue)
- [7. `blurIfOutside()`](#7-blurifoutside)
- [8. `setPosition()`](#8-setposition)
- [9. `onMouseClickedImpl()`](#9-onmouseclickedimpl)
- [10. `onMouseDraggedImpl()`](#10-onmousedraggedimpl)
- [11. `onMouseReleasedImpl()`](#11-onmousereleasedimpl)
- [12. `onKeyTypedImpl()`](#12-onkeytypedimpl)
- [13. `onCharTypedImpl()`](#13-onchartypedimpl)
- [14. `render()`](#14-render)
- [15. `postRenderHovered()`](#15-postrenderhovered)
- [16. `createField()`](#16-createfield)
- [17. `updateValueFromFields()`](#17-updatevaluefromfields)
- [18. `nudge()`](#18-nudge)
- [19. `parseValue()`](#19-parsevalue)
- [20. `blurFields()`](#20-blurfields)
- [21. `getFieldRowY()`](#21-getfieldrowy)
- [22. `getMoveButtonY()`](#22-getmovebuttony)
- [23. `ValueListener`](#23-valuelistener)
- [24. `Axis`](#24-axis)
- [25. `CoordinateField`](#25-coordinatefield)
- [26. `CoordinateTextFieldListener`](#26-coordinatetextfieldlistener)


## Usage

`GuiLvcProjectEditor` creates one instance in `createOriginEditor()` during `initGui` and registers it with `addWidget`, so its lifecycle equals the project-editor screen's: rebuilt on every `initGui` (including window resizes) and discarded with the screen. All methods run on the client render thread during screen input/render passes; the widget performs no I/O itself and hands every accepted position to its host's `ValueListener`, which is where the repository write happens.

---

## 1. Overview

`WidgetLvcBlockPosEditor` is the reusable three-axis integer editor used wherever Gitmatica needs a `BlockPos` from the user (currently the project editor's placement origin). It owns three `GuiTextFieldInteger` boxes wrapped in malilib `TextFieldWrapper`s, one plus/minus `ButtonGeneric` per axis, and one wide action button, and it renders a title above the rows.

The widget deliberately keeps no copy of the edited position: it parses the three fields on demand and pushes the result to the host through `ValueListener`, treating the return value as acceptance. That makes the host authoritative for persistence and error reporting while the widget stays responsible for layout, focus handling and the integer parsing/nudge arithmetic. Failure paths are limited to two: unparsable field contents invoke `invalidValueListener`, and a rejected `update` leaves the typed text in place instead of rewriting it from the nudge result.

Nested types:

- `ValueListener`  -  callback interface (`boolean update(BlockPos)`) the host implements to accept or reject a position.
- `Axis`  -  private enum `X`/`Y`/`Z` carrying the `"X:"`/`"Y:"`/`"Z:"` label and driving row order and the nudge `switch`.
- `CoordinateField`  -  private record grouping the axis, its text field, the malilib wrapper and the nudge button for one row.
- `CoordinateTextFieldListener`  -  private record implementing `ITextFieldListener<GuiTextFieldInteger>`; forwards text changes to the owning widget.

---

## Decomposition Diagram

Function-level call decomposition for `WidgetLvcBlockPosEditor.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.List;
import net.minecraft.client.input.CharacterEvent;
import net.minecraft.client.input.KeyEvent;
import net.minecraft.client.input.MouseButtonEvent;
import net.minecraft.core.BlockPos;

import fi.dy.masa.litematica.gui.Icons;
import fi.dy.masa.malilib.gui.GuiBase;
import fi.dy.masa.malilib.gui.GuiTextFieldInteger;
import fi.dy.masa.malilib.gui.button.ButtonGeneric;
import fi.dy.masa.malilib.gui.interfaces.ITextFieldListener;
import fi.dy.masa.malilib.gui.widgets.WidgetBase;
import fi.dy.masa.malilib.gui.wrappers.TextFieldType;
import fi.dy.masa.malilib.gui.wrappers.TextFieldWrapper;
import fi.dy.masa.malilib.render.GuiContext;
import fi.dy.masa.malilib.util.KeyCodes;
import fi.dy.masa.malilib.util.StringUtils;
import me.arnavpmr.lvc.gui.LvcGuiText;
import me.arnavpmr.lvc.util.LvcGuiTextFields;
```

- Minecraft input types (`CharacterEvent`, `KeyEvent`, `MouseButtonEvent`) and `BlockPos`  -  the overridden input hooks and the edited value.
- Malilib widgets (`WidgetBase`, `GuiTextFieldInteger`, `ButtonGeneric`, `TextFieldWrapper`, `TextFieldType`)  -  the base class, the integer box, the nudge/action buttons and the input-routing wrapper.
- Malilib helpers (`GuiBase`, `GuiContext`, `KeyCodes`, `StringUtils`, `ITextFieldListener`)  -  modifier-key queries in `nudge`, the draw context, the Tab key code, the `PLUS_MINUS_HOVER` translation and the change-notification interface.
- Litematica (`Icons`)  -  the `BUTTON_PLUS_MINUS_16` icon used by the nudge buttons.
- Project helpers (`LvcGuiText`, `LvcGuiTextFields`)  -  title ellipsizing and text-field repositioning that refreshes vanilla caret caches.

---

## 3. Class Declaration

```java
public class WidgetLvcBlockPosEditor extends WidgetBase
{
```

A plain extendable `WidgetBase` subclass (not final); all mutable state lives in final child widgets, so the class adds no lifecycle hooks beyond the input/render overrides.

---

## 4. Instance Fields

```java
public static final int DEFAULT_HEIGHT;
private static final int FIELD_X_OFFSET;
private static final int FIELD_WIDTH;
private static final int FIELD_HEIGHT;
private static final int BUTTON_GAP;
private static final int ROW_SPACING;
private static final int HEADER_HEIGHT;
private static final int TITLE_TEXT_OFFSET;
private static final int MOVE_BUTTON_OFFSET;
private static final int BUTTON_HEIGHT;
private static final int NUDGE_BUTTON_WIDTH;
private static final String PLUS_MINUS_HOVER;
private final String title;
private final ValueListener valueListener;
private final Runnable invalidValueListener;
private final Runnable moveToPlayerListener;
private final List<CoordinateField> fields;
private final ButtonGeneric moveToPlayerButton;
```

| Field | Type | Description |
|-------|------|-------------|
| `DEFAULT_HEIGHT` | `int` | `96`; public so hosts can reserve the row (`GuiLvcProjectEditor` uses it for layout). |
| `FIELD_X_OFFSET` | `int` | `12`; left inset of every text field. |
| `FIELD_WIDTH` | `int` | `68`; width of every text field. |
| `FIELD_HEIGHT` | `int` | `16`; height of every text field. |
| `BUTTON_GAP` | `int` | `4`; gap between field and nudge button, and between the nudge column and the action button. |
| `ROW_SPACING` | `int` | `20`; distance between coordinate rows. |
| `HEADER_HEIGHT` | `int` | `14`; space above the first row for the title. |
| `TITLE_TEXT_OFFSET` | `int` | `5`; title baseline offset. |
| `MOVE_BUTTON_OFFSET` | `int` | `ROW_SPACING * 2 + 22` = `62`; action-button row offset from the header. |
| `BUTTON_HEIGHT` | `int` | `20`; action-button height. |
| `NUDGE_BUTTON_WIDTH` | `int` | `16`; nudge-button width, also used to size the action button. |
| `PLUS_MINUS_HOVER` | `String` | `"litematica.gui.button.hover.plus_minus_tip_ctrl_alt_shift"`; hover text of every nudge button. |
| `title` | `String` | Panel caption; final, translated by the caller, rendered ellipsized. |
| `valueListener` | `ValueListener` | Final host callback for accepted/rejected positions. |
| `invalidValueListener` | `Runnable` | Final host callback for unparsable field contents. |
| `moveToPlayerListener` | `Runnable` | Final host callback for the wide button. |
| `fields` | `List<CoordinateField>` | Final `List.of(...)` of the three rows in X, Y, Z order; immutable container, live children. |
| `moveToPlayerButton` | `ButtonGeneric` | Final wide action button; its action listener runs `moveToPlayerListener`. |

---

## 5. Constructor

```java
public WidgetLvcBlockPosEditor(int x, int y, int width, String title, String moveToPlayerLabel,
                               BlockPos initialValue, ValueListener valueListener,
                               Runnable invalidValueListener, Runnable moveToPlayerListener)
```

Initialization order is: base geometry (`super(x, y, width, DEFAULT_HEIGHT)`), field assignment of the listeners and title, creation of the three `CoordinateField` rows via `createField(Axis.X, 0)`/`(Axis.Y, 1)`/`(Axis.Z, 2)`, construction of the action button and its action listener, and finally `setValue(initialValue)`. The rows are built at the constructor's `x`/`y`, which is why a later `setPosition` recomputes all child positions; the action button width is the constant `FIELD_X_OFFSET + FIELD_WIDTH + BUTTON_GAP + NUDGE_BUTTON_WIDTH` = 100 px. No validation is performed beyond the implicit null dereference of `initialValue`, and nothing is written back to the host during construction.

---

## 6. `setValue()`

```java
public void setValue(BlockPos value)
```

Writes `String.valueOf(value.getX())`, `getY()` and `getZ()` into the three `GuiTextFieldInteger`s through `setValueWrapper`, using fixed indices 0/1/2 rather than the `Axis` constant. The method does not call `valueListener` itself, so it only updates what is displayed; it is used for initialisation and to re-sync the fields after a successful nudge.

---

## 7. `blurIfOutside()`

```java
public void blurIfOutside(MouseButtonEvent click)
```

Checks `isMouseOver((int) click.x(), (int) click.y())` and calls `blurFields()` when the click landed outside. `GuiLvcProjectEditor.onMouseClicked` invokes it before delegating to `super.onMouseClicked`, so clicking any other widget ends text editing without the editor stealing the click.

---

## 8. `setPosition()`

```java
public void setPosition(int x, int y)
```

Calls `super.setPosition`, then walks `fields` by index: each text field is moved with `LvcGuiTextFields.setPosition(field.textField(), x + FIELD_X_OFFSET, getFieldRowY(index) + 2)` and its nudge button is moved to `x + FIELD_X_OFFSET + FIELD_WIDTH + BUTTON_GAP` at the same row Y. The action button is moved to `(x, getMoveButtonY())`. Because the children were created against the constructor origin, this method is the single place that keeps the geometry correct after the host lays the widget out.

---

## 9. `onMouseClickedImpl()`

```java
protected boolean onMouseClickedImpl(MouseButtonEvent click, boolean doubleClick)
```

Iterates the rows: if `nudgeButton.onMouseClicked(click, doubleClick)` returns `true` the method returns immediately (a nudge takes precedence over text-field focus); otherwise the row's `wrapper.mouseClicked(click, doubleClick)` result is OR-ed into a `handled` flag. After the loop the action button is offered the click and, if it consumes it, `true` is returned; otherwise the accumulated `handled` is returned. The `true` result signals to the host screen that the click was consumed.

---

## 10. `onMouseDraggedImpl()`

```java
public boolean onMouseDraggedImpl(MouseButtonEvent click, double dragXAmount, double dragYAmount)
```

Offers the drag to each row's `TextFieldWrapper.onMouseDragged` and returns `true` on the first row that reports handling, `false` when none does. This is what allows drag-selection inside a field while the surrounding panel ignores the gesture.

---

## 11. `onMouseReleasedImpl()`

```java
public void onMouseReleasedImpl(MouseButtonEvent click)
```

Releases every nudge button and the action button unconditionally, clearing their pressed state even when the press started elsewhere.

---

## 12. `onKeyTypedImpl()`

```java
protected boolean onKeyTypedImpl(KeyEvent input)
```

Scans for the focused row and returns `false` if none is focused. For the focused row, `KeyCodes.KEY_TAB` blurs it, computes `direction = hasShiftDown() ? -1 : 1`, focuses `fields.get(Math.floorMod(index + direction, fields.size()))` and returns `true`, so Tab and shift-Tab wrap around the three fields. Every other key is delegated to that row's `TextFieldWrapper.onKeyTyped` and its result returned.

---

## 13. `onCharTypedImpl()`

```java
protected boolean onCharTypedImpl(CharacterEvent input)
```

Offers the character to each row's `TextFieldWrapper.onCharTyped` and returns `true` as soon as one field accepts it, `false` otherwise. Only the focused field consumes characters, so the ordered scan is inexpensive and needs no focus lookup of its own.

---

## 14. `render()`

```java
public void render(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Calls `super.render`, draws the title with `LvcGuiText.ellipsizeToWidth(title, width, this::getStringWidth)` at `(x, y + TITLE_TEXT_OFFSET)`, then for each row draws the axis label at `(x, rowY + 5)`, the text field via `TextFieldWrapper.draw` and the nudge button via `ButtonGeneric.render`. The action button is rendered last. The widget paints no background, so the host screen's panel is visible behind it.

---

## 15. `postRenderHovered()`

```java
public void postRenderHovered(GuiContext ctx, int mouseX, int mouseY, boolean selected)
```

Forwards the hover pass to each nudge button and the action button, again with `selected = false`, so their tooltips appear above the panel. The nudge tooltip is the Litematica `PLUS_MINUS_HOVER` string, which advertises the ctrl/alt/shift multipliers that `nudge` applies.

---

## 16. `createField()`

```java
private CoordinateField createField(Axis axis, int row)
```

Computes `fieldY = getFieldRowY(row) + 2`, creates a `GuiTextFieldInteger(x + FIELD_X_OFFSET, fieldY, FIELD_WIDTH, FIELD_HEIGHT, textRenderer)`, wraps it in a `TextFieldWrapper` with a new `CoordinateTextFieldListener(this)` and `TextFieldType.INTEGER`, and creates the nudge button from `Icons.BUTTON_PLUS_MINUS_16` with `StringUtils.translate(PLUS_MINUS_HOVER)` as hover text. The button's action listener calls `nudge(axis, mouseButton)`, so the `Axis` captured here decides which component moves. Returns the assembled `CoordinateField`.

---

## 17. `updateValueFromFields()`

```java
private boolean updateValueFromFields()
```

Calls `parseValue()`; when it returns `null` the method runs `invalidValueListener` and returns `false` without notifying the value listener. Otherwise it returns `valueListener.update(value)` directly, so the editor never rewrites the fields from typed text (the user's exact text stays as entered).

---

## 18. `nudge()`

```java
private void nudge(Axis axis, int mouseButton)
```

Parses the current fields first; a `null` parse runs `invalidValueListener` and aborts, so a nudge never guesses a starting position. The step is `-1` for `mouseButton == 1` and `1` otherwise, multiplied by 100 when `GuiBase.isCtrlDown()`, by 10 when `GuiBase.isShiftDown()` and by 5 when `GuiBase.isAltDown()` (modifiers compound, e.g. ctrl+shift gives 1000). A `switch` over `axis` builds the new position with `value.offset(...)` on one component; `valueListener.update(updated)` is then called and, only when it returns `true`, `setValue(updated)` rewrites the three fields so they show the accepted value.

---

## 19. `parseValue()`

```java
private BlockPos parseValue()
```

Reads all three fields through `getValueWrapper().trim()` and `Integer.parseInt`, and constructs `new BlockPos(x, y, z)`. Any `NumberFormatException` (empty field, non-numeric text, out-of-range number) is caught and translated into a `null` return; no other exception is caught, and the text fields themselves are not validated on this path.

---

## 20. `blurFields()`

```java
private void blurFields()
```

Sets `setFocused(false)` on each row's `TextFieldWrapper`. It is the only focus-clearing helper; `blurIfOutside` is the only caller.

---

## 21. `getFieldRowY()`

```java
private int getFieldRowY(int row)
```

Returns `y + HEADER_HEIGHT + row * ROW_SPACING`, the unadjusted top of a row; both `createField` and `setPosition` add `+ 2` for the actual field Y.

---

## 22. `getMoveButtonY()`

```java
private int getMoveButtonY()
```

Returns `y + HEADER_HEIGHT + MOVE_BUTTON_OFFSET` (= `y + 76` with the default constants), placing the 20 px action button flush with the widget's `DEFAULT_HEIGHT` bottom edge.

---

## 23. `ValueListener`

```java
public interface ValueListener
{
    boolean update(BlockPos value);
}
```

The widget's only outbound channel for edited values; the host implements it as a lambda (in Gitmatica, a method reference to the project editor's origin update, which persists the position and returns `true` on success). The editor treats `false` as "not accepted" and stops rewriting the fields from the nudge result, so a host that fails to save leaves the user's text intact. The interface is intentionally minimal: no naming, no commit and no error reporting flow through it, and errors are reported through `invalidValueListener` or the host's own status line.

---

## 24. `Axis`

```java
private enum Axis
{
    X("X:"),
    Y("Y:"),
    Z("Z:");
}
```

A three-constant private enum mapping each coordinate component to the label drawn in front of its field. Each constant stores its label in a private final `label` field initialised by the implicit enum constructor, and `label()` exposes it. `Axis` also drives the `switch` in `nudge`, which is exhaustive over the three constants and therefore needs no `default` branch.

---

## 25. `CoordinateField`

```java
private record CoordinateField(Axis axis, GuiTextFieldInteger textField,
                               TextFieldWrapper<GuiTextFieldInteger> wrapper,
                               ButtonGeneric nudgeButton)
```

A private record grouping the axis, the raw integer box, its malilib wrapper and its nudge button, so `setPosition`, `onMouseClickedImpl`, `onMouseDraggedImpl`, `render` and `postRenderHovered` can iterate one list instead of three parallel collections. The record adds no methods; its generated accessors are the only way the widget touches the row, and the components are mutable widgets, so the record itself is a stable handle to live UI state.

---

## 26. `CoordinateTextFieldListener`

```java
private record CoordinateTextFieldListener(WidgetLvcBlockPosEditor widget)
        implements ITextFieldListener<GuiTextFieldInteger>
```

Implements malilib's text-change contract for the integer boxes by holding a back-reference to the widget. `onTextChange(GuiTextFieldInteger textField)` calls `widget.updateValueFromFields()` and returns `false`, so the change notification both pushes the parsed value to the host and never claims to have consumed the event. Because the listener ignores its argument and parses all three fields, typing in one box can publish a position built from the other two.
