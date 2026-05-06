# themes

Design systems and standalone themes. Each folder is a self-contained HTML/CSS project.

---

## Design Systems

Pure CSS — no build step, no dependencies. Drop two files into any project and go.

### VOIDCORE
Deep space. Electric violet × cyan on absolute black.
- Circular floating nodes with perspective tilt and glow
- Gradient display type (Space Grotesk)
- Violet/cyan/pink accent system with glow shadows
- JetBrains Mono for code

### ARCADE86
Retro terminal. Phosphor green + amber on scanline black.
- CRT scanline overlay with repeating-linear-gradient
- Blinking cursor, sharp corners, no antialiasing
- VT323 display font, Share Tech Mono body
- Progress bars, terminal code blocks

### PELAGIC
Bioluminescent deep ocean. Teal × indigo on abyssal navy.
- Organic blob nodes that morph on hover
- Floating particle animation in background
- DM Serif Display italic headings
- Gradient wave dividers, pill-shaped tabs

**Usage:**
```html
<link rel="stylesheet" href="path/to/voidcore/tokens.css">
<link rel="stylesheet" href="path/to/voidcore/components.css">
```

Prefixes prevent collision — load multiple themes in one page.

| Theme    | Prefix  |
|----------|---------|
| VOIDCORE | `vc-`   |
| ARCADE86 | `a86-`  |
| PELAGIC  | `pg-`   |

---

## Standalone Themes

| Theme | Preview | Description |
|---|---|---|
| `pink-white` | [Preview ↗](https://cadyberry.github.io/themes/pink-white/) | Soft pink & white creative studio homepage |
| `voidcore` | [Preview ↗](https://cadyberry.github.io/themes/voidcore/) | Deep space design system showcase |
| `arcade86` | [Preview ↗](https://cadyberry.github.io/themes/arcade86/) | Retro terminal design system showcase |
| `pelagic` | [Preview ↗](https://cadyberry.github.io/themes/pelagic/) | Bioluminescent ocean design system showcase |

---

Inspired by [spacescape](https://github.com/cadyberry/spacescape).
