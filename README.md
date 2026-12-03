# TOK Capital Partners website

The whole site is one file: `index.html`. Open it, edit the text, save, and push. There is no build step.

## Common edits

All text lives in normal HTML near the bottom half of the file. Each section starts with a banner comment, so search for these:

| To change | Search for |
|---|---|
| Hero headline and intro | `1. HERO` |
| Technology / Operations / Key assets | `2. THESIS` |
| The eight sectors (name, sentence, three tags) | `3. SECTORS` (each sector is one `<article class="sector">`) |
| S-Sync and Supply Chain Finance | `4. OPERATING COMPANIES` |
| Mission, vision, values, the three figures | `5. ABOUT` |
| Team names, roles, LinkedIn links | `6. TEAM` |
| Contact email, phone, office | `7. CLOSE` |

### Add, remove or rename a sector
Copy one whole `<article class="sector" data-name="...">` block, change `data-name`, the `<h3>`, the sentence and the tags. The sector buttons and the gold line that runs through the sectors update themselves.

### Change colours or fonts
Every colour and font is set once at the top of the `<style>` block under `:root`. Change one value there and the whole page follows.

### Photos
Team photos and the S-Sync screenshot are embedded in the file as long `data:image/...` strings. To swap a photo, replace the whole `src="data:..."` value with a new one, or put the image file in this folder and use `src="photo.jpg"`.

## Motion
- The flowing gold background is drawn live in the browser (WebGL), and it shifts slightly as the cursor moves.
- The hero, the thesis list and the sector run react to scrolling.
- Visitors who turn on "reduce motion" on their device get a calm, fully readable version with no pinned sections.
