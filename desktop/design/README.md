# Desktop asset sources

Edit the source files here and export to the paths below. Export paths are relative to the desktop directory.

| Source | Made with | Used as | Export | Budget | Size |
| --- | --- | --- | --- | --- | --- |
| `icons.svg` | Glaxnimate (`glaxnimate_create_svg`) | App icons, layout glyphs and bar glyphs, one `<symbol>` each, colored with `currentColor` | Imported raw by `src/dom.ts` and inlined once as a sprite | 12 KB | 6.7 KB |
| `mark.svg` | Glaxnimate | Splash mark, favicon | Imported raw by `src/splash.ts`; copied to `public/favicon.svg` | 2 KB | 0.7 KB |
| `wordmark.svg` | Glaxnimate `text_to_path` with Azeret Mono 700 | Splash wordmark | Imported raw by `src/splash.ts` | 4 KB | 2.5 KB |
| `mark.svg` at 180 px | Glaxnimate CLI render | Apple touch icon | `public/apple-touch-icon.png` | 8 KB | 4.6 KB |
| `og.svg` | Glaxnimate (`create_svg` plus `text_to_path` for the tagline) | Link preview | Glaxnimate CLI render to `public/og.png` | 120 KB | 34 KB |
| `wallpaper.blend` | Blender 5.2, Cycles, scene `econos-wall` | Wallpaper behind empty workspaces, the splash and the 404 page | `public/wall-dark.webp`, `public/wall-light.webp` (2560x1440, WebP quality 78) | 350 KB each | 147 KB, 267 KB |

Glaxnimate drops clip paths during rendering, so the Lorenz curve mark uses separate lines for the hatching. To export the link preview, run this from the design directory.

```bash
glaxnimate og.svg --render ../public/og.png --frame 0
```

Both wallpaper themes come from the `econos-wall` scene in `wallpaper.blend`. The dark render uses blued steel at exposure −1.6. The light render uses bright nickel at exposure +0.25.
