# 🎨 Color Palette - Clarity Purple Theme

## Primary Colors

### 💜 Purple Main
```
Hex:     #B34DF2
RGB:     179, 77, 242
ImVec4:  0.70f, 0.30f, 0.95f, 1.00f
Usage:   Active buttons, selected tabs, main accents
```

### ✨ Purple Bright  
```
Hex:     #D97FFF
RGB:     217, 127, 255
ImVec4:  0.85f, 0.50f, 1.00f, 1.00f
Usage:   Hover effects, highlights, glow
```

### 🌟 Purple Dim
```
Hex:     #8C33BF
RGB:     140, 51, 191
ImVec4:  0.55f, 0.20f, 0.75f, 1.00f
Usage:   Secondary elements, hover states
```

### 🔮 Purple Subtle
```
Hex:     #66268C (60% opacity)
RGB:     102, 38, 140
ImVec4:  0.40f, 0.15f, 0.55f, 0.60f
Usage:   Borders, inactive tabs, subtle accents
```

---

## Background Colors

### 🌑 Background Dark
```
Hex:     #140814
RGB:     20, 8, 20
ImVec4:  0.08f, 0.05f, 0.12f, 0.95f
Usage:   Main window background, darkest areas
```

### 🌘 Background Medium
```
Hex:     #1F141F
RGB:     31, 20, 31
ImVec4:  0.12f, 0.08f, 0.15f, 0.95f
Usage:   Panels, child windows, cards
```

### 🌗 Background Light
```
Hex:     #261829
RGB:     38, 24, 41
ImVec4:  0.15f, 0.10f, 0.18f, 0.95f
Usage:   Input fields, frames, lightest purple BG
```

---

## Text Colors

### ⚪ Text White
```
Hex:     #F2F2F7
RGB:     242, 242, 247
ImVec4:  0.95f, 0.95f, 0.97f, 1.00f
Usage:   Main text, headings, important info
```

### ⚫ Text Gray
```
Hex:     #B3B3BF
RGB:     179, 179, 191
ImVec4:  0.70f, 0.70f, 0.75f, 1.00f
Usage:   Secondary text, descriptions, disabled text
```

---

## Status Colors

### ✅ Success Green
```
Hex:     #33D966
RGB:     51, 217, 102
ImVec4:  0.2f, 0.85f, 0.4f, 1.0f
Usage:   "Active" badge, success messages
```

### ❌ Error Red
```
Hex:     #F24D4D
RGB:     242, 77, 77
ImVec4:  0.95f, 0.3f, 0.3f, 1.0f
Usage:   Error messages, warnings, failed status
```

### ⚠️ Warning Yellow
```
Hex:     #F2C94C
RGB:     242, 201, 76
ImVec4:  0.95f, 0.79f, 0.3f, 1.0f
Usage:   Warnings, caution states
```

---

## Usage Examples

### Button States
```
Normal:  Purple Main    (#B34DF2)
Hovered: Purple Dim     (#8C33BF)
Active:  Purple Bright  (#D97FFF)
```

### Tab States
```
Inactive:   Background Medium  (#1F141F)
Hovered:    Purple Dim         (#8C33BF)
Active:     Purple Main        (#B34DF2)
Unfocused:  Background Medium  (#1F141F)
```

### Input Fields
```
Background: Background Light   (#261829)
Hovered:    Slightly lighter   (#2D1F30)
Active:     Slightly lighter   (#342636)
Border:     Purple Subtle      (#66268C)
```

### Graphs & Charts
```
Line Color:      Purple Main      (#B34DF2)
Line Hover:      Purple Bright    (#D97FFF)
Grid Lines:      Purple Subtle    (#66268C)
Background:      Background Dark  (#140814)
```

---

## Color Gradients

### Vertical Gradient (Top to Bottom)
```cpp
Top:    #261829  (Background Light)
Bottom: #140814  (Background Dark)
```

### Panel Gradient
```cpp
Top:    #1F141F  (Background Medium)
Bottom: #140814  (Background Dark)
```

### Button Gradient (Hover)
```cpp
Top:    #B34DF2  (Purple Main)
Bottom: #8C33BF  (Purple Dim)
```

---

## Glow Effects

### Title Glow
```
Base Color:   #B34DF2  (Purple Main)
Glow Color:   #D97FFF  (Purple Bright)
Intensity:    2.0f
Layers:       3
Offset:       3px per layer
```

### Button Glow (Hover)
```
Base Color:   Button color
Glow Color:   30% lighter
Intensity:    1.0f
Layers:       2
Offset:       2px per layer
```

---

## Color Relationships

### Complementary
```
Purple (#B34DF2) ↔ Yellow-Green (#D9F24D)
```

### Analogous
```
Purple (#B34DF2)
  ↔ Pink (#F24DB3)
  ↔ Blue (#4DB3F2)
```

### Triadic
```
Purple (#B34DF2)
  ↔ Orange (#F2B34D)  
  ↔ Cyan (#4DF2B3)
```

---

## Accessibility

### Contrast Ratios (WCAG)

**Text White on Background Dark:**
```
#F2F2F7 on #140814
Ratio: 15.2:1  ✅ AAA (excellent)
```

**Purple Main on Background Dark:**
```
#B34DF2 on #140814
Ratio: 7.8:1  ✅ AA (good)
```

**Text Gray on Background Medium:**
```
#B3B3BF on #1F141F
Ratio: 8.5:1  ✅ AAA (excellent)
```

---

## Color Variables (C++)

```cpp
// In modern_theme.cpp
const ImVec4 bg_dark        = ImVec4(0.08f, 0.05f, 0.12f, 0.95f);  // #140814
const ImVec4 bg_medium      = ImVec4(0.12f, 0.08f, 0.15f, 0.95f);  // #1F141F
const ImVec4 bg_light       = ImVec4(0.15f, 0.10f, 0.18f, 0.95f);  // #261829
const ImVec4 purple_main    = ImVec4(0.70f, 0.30f, 0.95f, 1.00f);  // #B34DF2
const ImVec4 purple_bright  = ImVec4(0.85f, 0.50f, 1.00f, 1.00f);  // #D97FFF
const ImVec4 purple_dim     = ImVec4(0.55f, 0.20f, 0.75f, 1.00f);  // #8C33BF
const ImVec4 purple_subtle  = ImVec4(0.40f, 0.15f, 0.55f, 0.60f);  // #66268C
const ImVec4 text_white     = ImVec4(0.95f, 0.95f, 0.97f, 1.00f);  // #F2F2F7
const ImVec4 text_gray      = ImVec4(0.70f, 0.70f, 0.75f, 1.00f);  // #B3B3BF
```

---

## Color Conversion

### Hex to RGB
```
#B34DF2
↓
R: B3 = 179
G: 4D = 77
B: F2 = 242
```

### RGB to Float (0-1)
```
RGB(179, 77, 242)
↓
R: 179 / 255 = 0.70
G: 77 / 255  = 0.30
B: 242 / 255 = 0.95
```

### ImVec4 Format
```cpp
ImVec4(R, G, B, A)
ImVec4(0.70f, 0.30f, 0.95f, 1.00f)
//     Red   Green Blue   Alpha
```

---

## Alternative Themes

### Blue Theme
```cpp
const ImVec4 blue_main    = ImVec4(0.30f, 0.60f, 0.95f, 1.00f);  // #4D99F2
const ImVec4 blue_bright  = ImVec4(0.50f, 0.75f, 1.00f, 1.00f);  // #80BFFF
const ImVec4 blue_dim     = ImVec4(0.20f, 0.45f, 0.75f, 1.00f);  // #3373BF
```

### Red Theme
```cpp
const ImVec4 red_main     = ImVec4(0.95f, 0.30f, 0.40f, 1.00f);  // #F24D66
const ImVec4 red_bright   = ImVec4(1.00f, 0.50f, 0.60f, 1.00f);  // #FF8099
const ImVec4 red_dim      = ImVec4(0.75f, 0.20f, 0.30f, 1.00f);  // #BF334D
```

### Green Theme
```cpp
const ImVec4 green_main   = ImVec4(0.30f, 0.95f, 0.50f, 1.00f);  // #4DF280
const ImVec4 green_bright = ImVec4(0.50f, 1.00f, 0.65f, 1.00f);  // #80FFA6
const ImVec4 green_dim    = ImVec4(0.20f, 0.75f, 0.40f, 1.00f);  // #33BF66
```

---

## 🎨 Color Picker Tool

Online tools for color adjustments:
- [Coolors.co](https://coolors.co/) - Palette generator
- [Color Hex](https://www.colorhexa.com/b34df2) - Color info
- [Adobe Color](https://color.adobe.com/) - Harmony tool
- [Paletton](https://paletton.com/) - Color scheme designer

---

**💜 Clarity Purple Theme - Inspired by RZ AIM**

