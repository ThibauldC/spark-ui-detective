# Spark UI Slidev Talk

Slidev presentation based on sections 1, 2, and 4 of the Obsidian outline `AE/Thought leadership/Talks/Spark UI/Outline v2.md`.

## Commands

- `npm install`
- `npm run dev`
- `npm run build`
- `npm run export`

Run the 45-minute version (slides 2–6 and 13–32 of the full deck) with:

```bash
npm run dev -- slides-45.md
```

To hide the conference background images, set `VITE_NO_BG=1` when starting or exporting the deck:

```bash
VITE_NO_BG=1 npm run dev
VITE_NO_BG=1 npm run export -- --output spark-ui-no-background.pdf
```

For the 45-minute version:

```bash
VITE_NO_BG=1 npm run dev -- slides-45.md
VITE_NO_BG=1 npm run export -- slides-45.md --output spark-ui-45-no-background.pdf
```

The opening and closing slides will be blank because their visible content is part of the background images. Other conference styling remains.

The deck uses the `light-icons` Slidev theme and includes speaker notes in HTML comments on every slide.

Reuse the field-guide ribbon on case slides with `<DetectiveFieldGuide :active="3" compact />`, where `active` is the current investigation step (1–5).
