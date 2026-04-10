# CLAUDE.md

Hinweise für Claude-Agenten, die in diesem Repository arbeiten.

## Design-Prinzip

**Apple-like — oberstes Gebot:**
> Komplexität ist erlaubt. Aber sie darf nie beim ersten Blick sichtbar sein.

- Pro Scroll-Abschnitt eine einzige Botschaft
- Typografie trägt die emotionale Last — Headlines groß und selbstbewusst
- Whitespace ist Struktur, kein Leerraum
- Farbe sparsam einsetzen — brand-green nur für CTAs und Akzente
- Fluid typography mit `clamp()`, keine harten Breakpoints für Schriftgrößen

## Branding

Identisch zu `fairshare-zk` — gleiche Farben, gleiche Token:

```css
--color-brand: #3B6D11;
--color-brand-dark: #27500A;
```

Keine externen Fonts. Schrift: `system-ui, -apple-system, sans-serif`.

## Tech Stack

- Astro 5, statisches Output (`output: 'static'`)
- Tailwind CSS v4 via `@tailwindcss/vite` — kein `tailwind.config.js`
- Custom Tokens in `src/styles/global.css` via `@theme {}`

## Git-Workflow

- Nie direkt auf `main` committen
- Jede Änderung auf einem eigenen Branch, PR erstellen
- Branches: `claude/<thema>` (z.B. `claude/system-font`)

## Seiten

| Route | Datei |
|---|---|
| `/` | `src/pages/index.astro` |
| `/impressum` | `src/pages/impressum.astro` |
| `/datenschutz` | `src/pages/datenschutz.astro` |

Impressum und Datenschutz sind vollständig ausgefüllt — nicht überschreiben ohne Rückfrage.

## Layout-Breiten

- Header/Footer: `max-w-5xl mx-auto px-6`
- Seiteninhalt: `max-w-3xl mx-auto px-6`
- Rechtliche Seiten (Impressum, Datenschutz): `max-w-2xl mx-auto px-6`
