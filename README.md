# v19 Design Tokens

Design tokens for v19 Enterprise AI Support application, extracted from the Sana.ai-inspired dark theme.

## Token Format

All tokens use the **W3C Design Tokens Community Group (DTCG)** format for maximum compatibility with Tokens Studio and other design tools.

## Token Structure

```
tokens/
├── $themes.json           # Dark/Light theme configuration
├── $metadata.json         # Tokens Studio metadata
├── core/
│   ├── colors.json        # Brand + chart colors
│   ├── typography.json    # Font families, sizes, weights
│   ├── shadows.json       # 7-level elevation system
│   ├── radii.json         # Border radius tokens
│   ├── spacing.json       # Spacing scale (4px base)
│   └── breakpoints.json   # Responsive breakpoints
└── semantic/
    ├── dark.json          # Dark theme semantic colors
    └── light.json         # Light theme semantic colors
```

## Token Counts

| Category | Count |
|----------|-------|
| Core Colors | 9 |
| Typography | 22 |
| Shadows | 7 |
| Radii | 7 |
| Spacing | 16 |
| Breakpoints | 5 |
| Dark Semantic | 28 |
| Light Semantic | 28 |
| **Total** | **~122** |

## Themes

### Dark Mode (Default)
Sana.ai-inspired dark theme with neon lime (#cdfe00) primary accent.

- Background: #101012
- Foreground: #e8e8e8
- Primary: #cdfe00 (Neon Lime)

### Light Mode
Clean light theme with adjusted contrast for accessibility.

- Background: #ffffff
- Foreground: #181c1d
- Primary: #cdfe00

## Usage with Tokens Studio

1. Open Figma and run Tokens Studio plugin
2. Go to Settings > Sync Providers > Add GitHub
3. Configure:
   - Repository: `aldrinstellus/v19-design-tokens`
   - Branch: `main`
   - File path: `.` (root)
   - Token format: W3C DTCG
4. Pull tokens and apply to your Figma file

## Color Palette

### Brand Colors
- **Sana Neon**: #cdfe00 (Primary)
- **Sana Royal**: #0066fa (Blue)
- **Sana Fuschia**: #f503a5 (Pink)
- **Sana Midnight**: #0e1529 (Dark Blue)

### Chart Colors
1. #cdfe00 (Neon Lime)
2. #1a8cff (Blue)
3. #ff1aa3 (Pink)
4. #ff9f33 (Orange)
5. #34c759 (Green)

## Source

Tokens extracted from:
- **Application**: v19-unified-modes (Enterprise AI Support)
- **Design System**: Sana.ai-inspired theme
- **CSS File**: `src/app/globals.css`

## License

Private - For use with authorized projects only.
