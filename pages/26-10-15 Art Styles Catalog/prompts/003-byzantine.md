---
model: gemini-3-pro-image
aspect: "4:5"
refs:
  - source/images/Yehuda from WhatsApp 2026-10-14 at 11.17.42.jpeg
out: styles/byzantine.png
---
Using the man in the reference photo as the subject, create a Byzantine gold-tesserae mosaic portrait of him. Keep his face, eyes, beard, black kippah and likeness exactly recognisable. Byzantine style: flat perspective, a strictly frontal solemn pose, large dark-outlined pale blue-grey eyes (his own eye colour, clearly light blue-grey, not brown), his own broad round face with full cheeks, short brown hair and a clearly distinct black velvet kippah in black tesserae, stylised linear folds in a rich purple and deep blue robe with jewelled trim, the background a flat uniform gold ground of small glittering tesserae laid in straight horizontal rows like courses of brickwork across the whole panel and right up to the edge of his hair and shoulders, where the rows simply stop; no row of tesserae traces the outline of his head, there is no contour line, band, ring, nimbus or halo around the head and no lighter or darker zone behind it. A geometric mosaic border of lozenges and pearls, visible individual glass and stone tiles with slight irregular setting, the dignity of a 6th-century Ravenna mosaic. No halo, no cross, no Christian iconography. Single subject, chest-up, face clearly visible, the black kippah stays on his head. No text, no letters, no watermark.

## Runs
- 2026-10-14 11:44 · gemini-3-pro-image · aspect 4:5 · → images/styles/byzantine.png · ok
- note: eyes turned brown, face became a generic icon type, kippah merged into black hair — prompt now fixes eye colour, round face, brown hair, distinct kippah.
- 2026-10-14 11:48 · gemini-3-pro-image · aspect 4:5 · → images/styles/byzantine.png · ok
- note: background tesserae curved around the head in a faint ring that read as a halo — prompt now requires straight horizontal rows up to the head.
- 2026-10-14 11:57 · gemini-3-pro-image · aspect 4:5 · → images/styles/byzantine.png · ok
- note: after the first fix the tesserae still curved around the head outline in a visible ring — prompt now states the rows must not follow the head contour.
- 2026-10-14 11:59 · gemini-3-pro-image · aspect 4:5 · → images/styles/byzantine.png · ok
- note: second run still had a contour ring of tesserae around the head and the eyes turned brown with a generic face — prompt rewritten to stress brick-course rows that stop at the hair, no contour row, light blue-grey eyes, his broad round face.
- 2026-10-14 12:00 · gemini-3-pro-image · aspect 4:5 · → images/styles/byzantine.png · ok
