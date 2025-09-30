## n8n Workflow: PDF → HTML redact → PDF (layout-preserving)

This workflow converts a source PDF (CV), extracts HTML, redacts PII via an LLM while preserving layout, restores images, and renders a pixel-accurate PDF using PDF.co.

### What it does
- Converts a PDF to HTML with PDF.co.
- Replaces `<img>` tags with placeholders, so the AI won’t alter images.
- Redacts PII in HTML while preserving structure, spacing, CSS, and assets.
- Restores original `<img>` tags, optionally injects a `<base href>` for relative assets.
- Renders back to PDF with Chromium-like settings for print fidelity.

### Files
- `message.json` — n8n workflow definition.

### Prerequisites
- n8n running locally or on a server.
- PDF.co account and API credentials configured in n8n (`PDF.co account`).
- OpenAI API credentials configured in n8n (`OpenAi account`).

### Import and run
1. In n8n, import `message.json` (Workflow → Import from File).
2. Open the workflow and ensure credentials are set for:
   - PDF.co (credentials name: `PDF.co account`).
   - OpenAI (credentials name: `OpenAi account`).
3. Click “Execute workflow” (manual trigger).

By default, the source PDF URL is set in the `PDFco Api` node. Change it if needed.

### Optional: baseHref for relative assets
If your HTML uses relative URLs for CSS, fonts, or images, provide a `baseHref` so the renderer can fetch assets correctly.

- How to pass: add `baseHref` to the data flowing into the `AI Agent`/`Code in JavaScript4` step (e.g., via a preceding node or via test input when executing nodes individually).
- Example: `https://your-cdn.example.com/assets/`

### PDF rendering settings (PDF.co)
Configured in the `PDFco Api1` node under `advancedOptions`:
- `pageSize: A4`
- `margin: 0`
- `printBackground: true`
- `mediaType: print`
- `dpi: 300`
- `scale: 1`
- `landscape: false`

These map to a Chromium-style print rendering to closely match browser layout. Adjust `scale` slightly (e.g., 0.99–1.01) only if you still observe font metric differences.

### How redaction works
- The AI prompt enforces: no structural/CSS changes; return pure HTML only; ignore base64; keep `__IMG_X__` placeholders.
- `Code in JavaScript3` converts `<img>` to placeholders; `Code in JavaScript4` restores them exactly.
- A minimal, idempotent CSS reset is injected to avoid renderer-induced shifts while preserving original geometry.

### Testing and validation
1. Run the workflow.
2. Compare the generated PDF with the original visually (and by overlay if needed).
3. If assets don’t load (fonts/CSS):
   - Ensure absolute, publicly accessible URLs, or provide `baseHref`.
   - Prefer WOFF2/WOFF; avoid local-only fonts.

### Troubleshooting
- Layout shifted slightly:
  - Confirm `margin: 0`, `mediaType: print`, `printBackground: true`, `dpi: 300` are active in `PDFco Api1`.
  - Set/verify `baseHref` so relative CSS/fonts resolve.
  - Check that your source PDF truly targets A4; if custom, set the exact size in `advancedOptions`.
- Text wraps differently:
  - Ensure the exact fonts are reachable. If not, host them or embed via `@font-face` with absolute URLs.
  - Slightly tweak `scale` (0.99–1.01).

### Multiple CVs / batch use
The workflow is source-agnostic. Point the `PDFco Api` node to each CV PDF (or iterate over a list) and execute. The same redaction and layout-preserving steps apply to all inputs.


