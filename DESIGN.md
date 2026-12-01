# Email design specification

## Design v1 — current

This version is based on the approved Power Kids/VAYA Studio email prepared on November 30, 2026.

### Visual system

- Canvas: warm light gray `#f3f3f0`.
- Email card: white, 600 px maximum width, 20 px rounded corners.
- Responsive behavior: the card is fluid below 600 px, images never exceed their containers, and text wraps without horizontal scrolling.
- Body type: Arial/Helvetica, 16 px, `#242424`, generous 1.65 line height.
- Headings: 21–22 px, bold, compact line height.
- Horizontal padding: 32 px on desktop and 22 px on mobile.
- Header: Power Kids logo on the left and VAYA Studio logo on the right.
- Decoration: light-blue illustrated line at the top; multicolor line at the bottom.
- Highlight card: pale yellow `#fff7c5` for the primary question or call to action.
- Information card: pale blue `#eaf4fe` for supporting details or deliverables.
- Neutral card: white with `#e3e3e3` border for structured facts.
- Corners: 14 px on internal cards.

### Content rules

- Write in clear, warm, professional Spanish unless the user requests another language.
- Preserve every date, amount, name, link, account number, and factual commitment from the supplied text.
- Never invent missing facts. Mark ambiguity for confirmation when it could change the meaning.
- Use short paragraphs and descriptive headings.
- Use the yellow card for the single most important response or action.
- Use the blue card only when it improves scanning; do not force every message into multiple cards.
- End with the standard signature unless the user supplies another one:
  - Nicolás Rivera y Carlos González
  - Diseño y desarrollo · App Power Kids
- Create a concise subject and preheader for every email.
- Generate one private HTML preview with a visible **Copiar correo** button above the email.
- Do not generate a separate plain-text file unless the user explicitly requests one.
- Keep decorative images empty-alt; use meaningful alt text for both logos.

### Versioning rule

When the user updates the design, add a new version above this one and label it `current`. Future emails always use the most recent current version. A one-email exception does not change the canonical design unless the user says it should.

