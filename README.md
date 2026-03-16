# Claude AI Theme for VS Code

A refined VS Code theme inspired by the **[Claude AI](https://claude.ai)** design system. Warm terracotta accents, beige backgrounds, and a carefully tuned syntax palette that feels approachable — just like Claude.

![Claude Theme Preview](images/preview.png)

---

## Variants

**Claude Light** — Warm off-white (`#FAF9F5`) with earthy, understated syntax colors. The signature parchment experience from claude.ai's default interface.

**Claude Dark** — Deep warm charcoal (`#1C1B18`) with softened, glowing syntax colors. Rich and enveloping for focused, late-night sessions.

**Claude Dusk** — A warm mid-tone (`#2B2A27`) that matches claude.ai's dark mode. The golden hour between light and dark.

---

## Color Palette

All colors are derived from Claude AI's design system — the brand's terracotta peach (`#DE7356`), warm beige surfaces, and a deliberately warm neutral scale with no cold grays.

| Role | Light | Dark | Dusk |
|------|-------|------|------|
| **Background** | `#FAF9F5` | `#1C1B18` | `#2B2A27` |
| **Accent** | `#C96442` | `#DE7356` | `#DE7356` |
| **Keywords** | `#C75470` | `#E88A90` | `#E88A90` |
| **Functions** | `#3570A2` | `#6BA3D0` | `#70AAD0` |
| **Strings** | `#538A4A` | `#7DB88C` | `#85C095` |
| **Types** | `#8B6AA0` | `#B89FCC` | `#C0A8D5` |
| **Numbers** | `#2A7B9B` | `#5AADCF` | `#68B5D5` |
| **Parameters** | `#A0782C` | `#D4A95E` | `#D4A95E` |
| **Constants** | `#C96442` | `#DE7356` | `#DE7356` |
| **Comments** | `#A09D95` | `#6B6760` | `#757268` |

---

## Language Support

Syntax highlighting with language-specific refinements for JavaScript/TypeScript (template literals, JSX components, generics), Python (decorators, self/cls, magic methods), Rust (lifetimes, macros), Go (packages), HTML/CSS (tags, properties, pseudo-classes, units), JSON (terracotta key highlighting), and Markdown (headings, links, code blocks). Also includes general support for C/C++, Java, Ruby, PHP, Shell, SQL, YAML, TOML, and more.

Semantic token colorization is enabled for even more precise highlighting in supported languages.

---

## Installation

### From the Marketplace
1. Open **Extensions** (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for **Claude AI Theme**
3. Click **Install**
4. `Ctrl+Shift+P` → **Preferences: Color Theme** → select **Claude Light**, **Claude Dark**, or **Claude Dusk**

### From VSIX
```bash
code --install-extension claude-ai-theme-1.0.0.vsix
```

Or in VS Code: Extensions sidebar → `⋯` menu → **Install from VSIX...**

---

## Recommended Settings

For the most authentic Claude experience, pair with a serif or humanist font:

```json
{
  "editor.fontFamily": "'Source Serif 4', 'Literata', 'Crimson Pro', 'IBM Plex Serif', monospace",
  "editor.fontSize": 14,
  "editor.lineHeight": 1.7,
  "editor.letterSpacing": 0.3,
  "editor.cursorBlinking": "smooth",
  "editor.cursorSmoothCaretAnimation": "on",
  "editor.smoothScrolling": true,
  "editor.bracketPairColorization.enabled": true,
  "editor.renderLineHighlight": "gutter",
  "workbench.colorTheme": "Claude Light"
}
```

For a conventional coding setup:

```json
{
  "editor.fontFamily": "'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace",
  "editor.fontLigatures": true,
  "editor.fontSize": 13,
  "editor.lineHeight": 1.6
}
```

---

## Customization

Override any color in your `settings.json`:

```json
{
  "workbench.colorCustomizations": {
    "[Claude Dark]": {
      "editor.background": "#1A1917"
    }
  },
  "editor.tokenColorCustomizations": {
    "[Claude Dark]": {
      "comments": "#555250"
    }
  }
}
```

---

## Design Tokens

<details>
<summary>Expand full surface palette</summary>

### Shared Accent Scale
| Token | Hex | Usage |
|-------|-----|-------|
| `terracotta-600` | `#C96442` | Accent (light theme) |
| `terracotta-500` | `#DE7356` | Primary brand accent |
| `terracotta-400` | `#E88A6E` | Hover state |
| `terracotta-300` | `#F09888` | Bright accent |

### Light Surfaces
| Token | Hex |
|-------|-----|
| `bg-primary` | `#FAF9F5` |
| `bg-secondary` | `#F5F3EE` |
| `bg-tertiary` | `#F0EEE8` |
| `border` | `#E5E2D8` |
| `text-primary` | `#1F1E1D` |
| `text-muted` | `#8A8780` |

### Dark Surfaces
| Token | Hex |
|-------|-----|
| `bg-primary` | `#1C1B18` |
| `bg-secondary` | `#201F1C` |
| `bg-tertiary` | `#252420` |
| `border` | `#2E2D29` |
| `text-primary` | `#E8E5DD` |
| `text-muted` | `#7A7668` |

### Dusk Surfaces
| Token | Hex |
|-------|-----|
| `bg-primary` | `#2B2A27` |
| `bg-secondary` | `#2F2E2A` |
| `bg-tertiary` | `#33322E` |
| `border` | `#3A3936` |
| `text-primary` | `#DDD9CE` |
| `text-muted` | `#7A7870` |

</details>

---

## Contributing

1. Fork and clone the repo
2. Edit the theme JSON files in `themes/`
3. Press `F5` in VS Code to launch the Extension Development Host
4. Test your changes and submit a PR

---

## License

[MIT](LICENSE) — Copyright (c) 2026 AJIBOLA DON_GENIUS

<p align="center">
  <em>Inspired by the warmth and thoughtfulness of <a href="https://claude.ai">Claude AI</a></em>
</p>
