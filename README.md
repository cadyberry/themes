# themes

Three reusable design systems, each self-contained in pure CSS. No build step. No dependencies. Drop two files into any project and go.

## Systems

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
- Organic blob nodes that morph border-radius on hover
- Floating particle animation in background
- DM Serif Display italic headings
- Gradient wave dividers, pill-shaped tabs

---

## Usage

```html
<!-- in any project -->
<link rel="stylesheet" href="path/to/voidcore/tokens.css">
<link rel="stylesheet" href="path/to/voidcore/components.css">
```

```html
<!-- then use classes -->
<div class="vc-node vc-node--lg vc-node--violet">
  <span class="vc-node__label">Paint</span>
</div>
<button class="vc-btn vc-btn--primary">Launch</button>
```

Each theme has an `index.html` that is a full interactive showcase — open it in a browser to preview everything.

## File structure

```
themes/
├── voidcore/
│   ├── tokens.css       — all CSS custom properties
│   ├── components.css   — all component classes
│   └── index.html       — live showcase
├── arcade86/
│   ├── tokens.css
│   ├── components.css
│   └── index.html
├── pelagic/
│   ├── tokens.css
│   ├── components.css
│   └── index.html
└── README.md
```

## Prefixes

| Theme    | Prefix  |
|----------|---------|
| VOIDCORE | `vc-`   |
| ARCADE86 | `a86-`  |
| PELAGIC  | `pg-`   |

Prefixes prevent collision — you can load multiple themes in one page.

---

Inspired by [spacescape](https://github.com/acadiaberry/spacescape).
