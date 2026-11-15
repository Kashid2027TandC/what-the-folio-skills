---
name: brand-capture
description: Captures a company's visual identity from its live website (logo, real font files and weights, exact colours by role, radius, shadows, icon and photo style, voice) and writes an accurate design system (design-system.md and tokens.json) for building a company-specific portfolio or pitch. Use when someone names a target company and wants their portfolio in that company's look, says "get Zepto's fonts and colours", "make it look like their brand", or runs brand-capture.
---

# brand-capture

A company portfolio only works if it looks like the company made it. Guessing ("orange and a rounded sans") is not good enough. Read the real values from the live site.

## Use and limits
This is for a private pitch sent to the company, presented as a student's independent concept. Do not publish a site that a visitor could mistake for the company's own. Do not use their logo as the student's logo. A company's paid or custom font is licensed to the company. Use it only inside the private pitch sent to that company by direct link (noindex, not listed anywhere), and say so in the confidence note; for anything public, and whenever in doubt, use the closest free Google Font.

## Inputs
The company URL (home page plus one product or category page). Optional: app screenshots, an ad, a pack photo.

## Method A: you can browse or run code (Claude Code)
1. Load the page. Collect the CSS: `<link rel="stylesheet">` files and inline styles. If the page comes back empty, shows a "checking your browser" or CAPTCHA page, or returns an error (for example 202, 403, 429), stop. Do not try to get around it. Tell the student the site blocks automated reading and switch to Method B. Never fill the gaps from memory or from "what such apps usually look like".
2. **Fonts:** find every `@font-face` (family, weight, style, src URL). Note which family is used on `h1`, body text, buttons. Record the font file URLs. If the font is free (for example a Google Font), download it. If it is the company's own or a paid font, it is licensed to the company: you may keep the file on the student's machine for the private pitch only (see "Use and limits"), never commit it to a public repo or use it on the student's general portfolio. Always also name the closest free Google Font.
3. **Colours:** read `:root` CSS custom properties first. Then count the most used `color` and `background-color` values (on visible elements if you have a browser; in the CSS files if you do not, and say which). Assign roles: background, surface, text, muted text, primary/brand, accent, success, warning, border.
4. **Logo:** prefer the inline `<svg>` in the header, else the `<img>` in the header, else the favicon/apple-touch-icon, else Wikimedia Commons (check the file's date, it may be an old logo, and record it as a secondary source). Save as SVG when possible. The logo is the company's trademark: it is kept for reference and for one small "a concept for <company>" mention, never as the student's logo or site header.
5. **Shape and depth:** border-radius on buttons, cards, inputs; shadow values; border widths; spacing scale (look at padding on cards and sections).
6. **Imagery:** screenshot 5 screens: hero, a card list, a product detail, buttons, an empty or error state. If you cannot take screenshots, ask the student for them; until they arrive, write "not captured" for Imagery, Icons and Patterns. Describe the photo style (studio, lifestyle, flat illustration, 3D), the icon style (line or filled, stroke width, corner style).
7. **Voice:** copy 3 real lines: a headline, a button label, a piece of microcopy (error, empty state, tooltip). Describe the tone in 4 words.

## Method B: the student does it by hand (ChatGPT, Gemini, no browsing)
Give them these steps and ask them to paste back the results:
1. Open the site in Chrome on a laptop. Press Cmd+Option+I on a Mac, or F12 (or Ctrl+Shift+I) on Windows. A side panel called DevTools opens.
2. Fonts: right-click the main heading, choose Inspect, open the Computed tab, scroll to the bottom and note the name under "Rendered Fonts". Repeat for body text and a button. Or install the WhatFont extension and click the same three things. (Network tab, filter "Font", reload also lists the font files, but the names are often scrambled.)
3. Colours: in the Elements tab click the `<html>` line at the top; in Styles look for a `:root` block with lines starting `--` and copy them. Many sites have none. Then right-click the main button, choose Inspect, and in Styles click the small colour square next to `background-color` to read its hex code. Do the same for the page background and the main text.
4. Logo: right-click the header logo, Inspect, copy the `<svg>` element (or open the image in a new tab and save it).
5. Screenshots of 5 screens as above, and 3 lines of their copy.

## Output
`brand/<company>/design-system.md`:
```
# <Company> design system (captured <date> from <urls>)
Colours:   role | hex | where seen
Type:      display family + weights | body family + weights | sizes for h1, h2, body, small | letter-spacing
           free fallback for public use: <Google Font>
Shape:     radius (button, card, input) | border | shadow
Spacing:   base unit and common paddings
Logo:      file path, clear-space and "do not" notes
Icons:     style, stroke, corner
Imagery:   style in one line, 3 adjectives
Voice:     4 words + the 3 real lines
Patterns:  the 5 most recognisable UI patterns (e.g. "category tiles with circular images", "sticky add-to-cart bar")
```
`brand/<company>/tokens.json` (tokens are the same values written as CSS variables the build can use directly) (`--brand-primary`, `--font-display`, `--radius-card`, ...).

Then a **confidence note** with four lists: read from the live site; read from another source (name it and its date); estimated from screenshots; not captured. Write "not captured" (`null` in tokens.json) instead of a guess. Never present an estimate as exact. If the fonts, the main colours or the three voice lines are not captured, say plainly that the design system is not ready for brand-fit.

End with: "Next: run brand-fit to map your portfolio into their product."
