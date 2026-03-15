# Claude AI Theme for VS Code

A refined VS Code theme inspired by **Claude AI's** warm, sophisticated design system — featuring terracotta accents, warm beige backgrounds, and serif-inspired elegance.

![Claude Theme Preview](images/preview.png)

## 🎨 Three Variants

### Claude Light
The signature experience. Warm off-white background (`#FAF9F5`) with earthy, understated syntax colors. Like coding on fine parchment.

### Claude Dark
Rich and enveloping. Deep warm charcoal (`#1C1B18`) with softened, glowing syntax colors. For late-night deep work.

### Claude Dusk
The in-between. A warm mid-tone (`#2B2A27`) that feels like golden hour — the default dark background from claude.ai.

---

## Color Philosophy

Every color in this theme is derived from Claude AI's design system:

| Role | Light | Dark | Inspiration |
|------|-------|------|-------------|
| **Accent** | `#C96442` | `#DE7356` | Claude's terracotta/peach brand color |
| **Background** | `#FAF9F5` | `#1C1B18` | claude.ai's warm beige & dark mode |
| **Keywords** | `#C75470` | `#E88A90` | Warm rose — approachable, not harsh |
| **Functions** | `#3570A2` | `#6BA3D0` | Calm, trustworthy blue |
| **Strings** | `#538A4A` | `#7DB88C` | Natural, earthy green |
| **Types** | `#8B6AA0` | `#B89FCC` | Soft purple for structure |
| **Numbers** | `#2A7B9B` | `#5AADCF` | Cool teal for data |
| **Parameters** | `#A0782C` | `#D4A95E` | Warm amber, italic |
| **Constants** | `#C96442` | `#DE7356` | Terracotta — matches the brand |
| **Comments** | `#A09D95` | `#6B6760` | Subtle, receding — never distracting |

---

## Language Support

Comprehensive syntax highlighting with language-specific refinements for:

- **JavaScript / TypeScript** — template literals, JSX components, type generics
- **Python** — decorators, self/cls, magic methods, f-strings
- **Rust** — lifetimes, macros, traits
- **Go** — packages, interfaces
- **HTML / CSS** — tags, attributes, properties, pseudo-classes, units
- **JSON** — key highlighting with the signature terracotta
- **Markdown** — headings, bold, italic, links, code blocks
- Plus general support for C/C++, Java, Ruby, PHP, Shell, SQL, YAML, TOML, and more

---

## Installation

### From VS Code
1. Open **Extensions** (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for `Claude AI Theme`
3. Click **Install**
4. `Ctrl+Shift+P` → `Preferences: Color Theme` → Select **Claude Light**, **Claude Dark**, or **Claude Dusk**

### From VSIX
1. Download the `.vsix` file from [Releases](https://github.com/ajibolagenius/claude-ai-theme/releases)
2. In VS Code: Extensions → `⋯` menu → **Install from VSIX...**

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

Or for a more conventional coding setup:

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

## Design Tokens Reference

<details>
<summary>Full palette for each variant</summary>

### Shared Accent Scale
| Token | Hex | Usage |
|-------|-----|-------|
| `terracotta-500` | `#DE7356` | Primary brand accent |
| `terracotta-600` | `#C96442` | Darker accent (light theme) |
| `terracotta-400` | `#E88A6E` | Hover state |
| `terracotta-300` | `#F09888` | Bright accent (dark themes) |

### Light Theme Surfaces
| Token | Hex |
|-------|-----|
| `bg-primary` | `#FAF9F5` |
| `bg-secondary` | `#F5F3EE` |
| `bg-tertiary` | `#F0EEE8` |
| `border` | `#E5E2D8` |
| `text-primary` | `#1F1E1D` |
| `text-secondary` | `#5B5853` |
| `text-muted` | `#8A8780` |

### Dark Theme Surfaces
| Token | Hex |
|-------|-----|
| `bg-primary` | `#1C1B18` |
| `bg-secondary` | `#201F1C` |
| `bg-tertiary` | `#252420` |
| `border` | `#2E2D29` |
| `text-primary` | `#E8E5DD` |
| `text-secondary` | `#C5C1B8` |
| `text-muted` | `#7A7668` |

### Dusk Theme Surfaces
| Token | Hex |
|-------|-----|
| `bg-primary` | `#2B2A27` |
| `bg-secondary` | `#2F2E2A` |
| `bg-tertiary` | `#33322E` |
| `border` | `#3A3936` |
| `text-primary` | `#DDD9CE` |
| `text-secondary` | `#C5C1B5` |
| `text-muted` | `#7A7870` |

</details>

---

## Contributing

Found an issue with a specific language or UI element? PRs welcome.

1. Fork and clone the repo
2. Make changes to the theme JSON files in `themes/`
3. Press `F5` in VS Code to launch the Extension Development Host
4. Test your changes and submit a PR

---

## License

MIT — See [LICENSE](LICENSE)

---

<p align="center">
  <em>Inspired by the warmth and thoughtfulness of <a href="https://claude.ai">Claude AI</a></em>
</p>
