# Power Kids email template

Reusable HTML email design for messages sent by the Power Kids and VAYA Studio team.

## Repository contents

- `assets/`: public-safe brand images used by every email.
- `template/email.html`: canonical HTML structure with content placeholders.
- `DESIGN.md`: the current design rules. The highest version is always authoritative.
- `CHATGPT-INSTRUCTIONS.md`: copy-paste setup prompt for another collaborator's ChatGPT conversation.
- `output/`: locally generated emails. This folder is ignored by Git because messages may contain private client information.

## Chat workflow

1. Send the source text for an email in the designated generator chat.
2. The generator improves hierarchy, spelling, tone, and scannability without changing the intended facts.
3. The generator returns a subject line and one ready-to-copy HTML file in `output/`.
4. Open the HTML file in a browser, press **Copiar correo**, and paste it into Gmail. If browser permissions block the button, select the email card and copy it manually.
5. Send a test email before sending the final message.

The generator must use the latest design version in `DESIGN.md` unless the user explicitly requests a one-email exception. A requested design update becomes the new canonical version for later emails. Do not create a separate plain-text output unless the user asks for one.

## Publishing assets

The image URLs in `template/email.html` currently use local relative paths. For reliable recipient delivery, publish only the four files in `assets/` at stable public HTTPS URLs and replace `{{ASSET_BASE_URL}}` in generated emails with that base URL.

Do not publish generated emails, attachments, credentials, financial details, recipient information, or client documents in this repository.

## Gmail notes

Gmail may remove unsupported CSS, so the template uses table layout and mostly inline styles. Public HTTPS image URLs are required for recipients to see the brand assets reliably. Always test on desktop and mobile before sending an important message.

