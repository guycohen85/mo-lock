# DESIGN.md – M.O Locksmith Services

Source: mockup F (`docs/mockup/option-f.html`, dark navy + yellow from the new logo), chosen on 2026-12-01; replaces mockup A (black/gold). Tokens live in the `@theme` block of `src/styles/global.css`. Use only these tokens: no colors, fonts, radii or shadows outside them (`--color-*` defaults are reset, so Tailwind's palette is not available).

## Tokens
| Token | Value | Use |
|---|---|---|
| `bg` / `bg-2` | #071a38 / #0a2147 | page background / alternating sections |
| `deep` | #04122b | hero, contact section, service page header |
| `foot` | #030c1f | footer |
| `card` | #0e2852 | cards, form panel, FAQ items, hero badge |
| `line` | #1f3d6e | decorative borders and dividers |
| `field` / `field-line` | #071a38 / #7186ad | form inputs; border 4.7:1 against the field (WCAG 1.4.11) |
| `tile` | #1a3f7d | icon tiles behind yellow icons, small pills |
| `heading` / `text` / `muted` | #fff / #eef2fa / #b3c0d9 | headings / body text / secondary text (7.9:1 on `card`) |
| `yellow` / `yellow-hover` / `amber` | #fcd20a / #ffdc33 / #eea21b | brand yellow from the logo arc (see rule below); amber = focus ring |
| `ink` | #061a3b | text and icons on yellow (11.8:1) |
| `wa` / `wa-ink` | WhatsApp green / dark text on it | WhatsApp buttons only |
| `missing` / `missing-bg` | amber | `[חסר: ...]` placeholders only |
| font | Heebo 400–900 (variable), self-hosted via Astro Fonts API | headings 900, labels 700, body 400 |
| `text-display` / `text-section` / `text-phone` | clamp() sizes | h1 / h2 / big phone number |
| `rounded-field` / `rounded-card` / `rounded-photo` | 10 / 16 / 24px | inputs / cards / photos; icon tiles 14px |
| `shadow-cta` / `shadow-photo` / `shadow-card` / `shadow-crescent` | | yellow buttons / hero photo / card hover / the arc behind the hero photo |

## Color rules
- Navy comes from the logo and is the whole ground of the site (dark mode only). Yellow is the logo arc and the call button color. Use yellow for: call and form buttons, the trust strip, the second line of h1, icons, small accents and dividers. No other large yellow areas.
- Headings are white (`heading`); the second line of a two-line h1/h2 may be yellow.
- WhatsApp green is used only on WhatsApp buttons.
- No gradient text.

## Logo
- Client file (transparent PNG): `src/assets/logo/mo-logo.png` (navy, for light backgrounds) and `mo-logo-light.png` (navy turned white, yellow arc kept) used on this dark site through `Logo.astro`. The logo already contains "שירותי מנעולנות", so the header does not repeat it.
- Favicon: white padlock and yellow arc on navy (`public/favicon.svg`).

## Components
- Buttons: pill shape (`.btn`), `.btn-call` (yellow, ink text) for calls and forms, `.btn-wa` for WhatsApp. Calls and WhatsApp are always shown together (`CtaButtons`). No motion on buttons apart from the 2px hover lift.
- Hero: `deep` background; photo with `line` border and `.crescent` (yellow arc behind it, desktop only); warranty badge on `card`.
- Trust strip: `yellow` background, `ink` text and icons.
- Cards: `card` background, `line` border, `rounded-card`; icon in a `tile` square with a yellow icon. Linked cards lift 3px with a yellow border on hover. On mobile, service cards are horizontal (icon beside the text).
- Sections: alternate `bg` / `bg-2`; heading with `SectionHead` (white h2, optional muted subtitle, short yellow bar).
- Photos: real client photos only, through Astro `<Image>` (WebP, responsive widths). Prepared from raw files with `scripts/prepare-images.mjs`.
- Placeholders: `<Missing what="..." />`, never invented content.

## RTL and accessibility
- `<html lang="he" dir="rtl">`. Logical utilities only (`ms-/me-/ps-/pe-/start-/end-/border-s`), never `left/right/ml/mr`.
- Phone numbers and LTR inputs use `dir="ltr"`.
- Visible focus ring (amber, 3px), skip link, labels on every field, alt text on every photo, `prefers-reduced-motion` disables transitions.
- Visual level 1: CSS transitions and hover only. No animation library.

## Banned patterns
- purple-to-blue or cyan gradients; gradient text, especially on numbers
- glassmorphism combined with neon glow
- a centered hero with a single button followed by a row of three identical cards
- the same radius and shadow on every element; boxes inside boxes
- vague headlines: say what the business does, for whom and where
- a default font with no clear hierarchy between headings and body text
- decorative use of the action colors beyond the yellow rule above
