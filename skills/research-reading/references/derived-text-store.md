# Persistent Derived Text Store

Read this reference when a PDF needs full-document text extraction or OCR for repeated searching and reading.

## Storage boundary

Keep the source PDF in its canonical location. A Zotero attachment remains in Zotero; do not copy it into a research project or derived-text store. Persist only the page-traceable text surrogate and its manifest. Keep rendered page images, compiled OCR helpers, and diagnostic files temporary unless the researcher explicitly requests them.

The default local store for this Research workspace is:

```text
/Users/paimon/Research/.derived-sources/
```

This store is a technical cache shared across Research projects. Do not treat it as a reading session, note, card, source record, or evidence suitable for exact quotation. Do not place it under version control or synchronize it as a substitute for the Zotero source.

## Identity and layout

Resolve the current source file before every use. For a Zotero attachment, use the stable attachment key as the source key:

```text
zotero:<attachment-key>
```

The OCR tool computes the current PDF SHA-256 and stores:

```text
<cache-root>/zotero/<attachment-key>/<source-sha256>/text.txt
<cache-root>/zotero/<attachment-key>/<source-sha256>/manifest.json
```

For a non-Zotero PDF, omit the source key; the cache uses its SHA-256 identity. Never use an absolute Zotero storage path as durable identity. When the PDF changes, the new hash receives a new directory; do not overwrite the previous derivative merely because the attachment key is unchanged.

## Extraction and reuse

After reading the `ocr-scanned-pdf` skill and establishing its artifact runtime, call its script with the persistent store:

```bash
<artifact-python> <ocr-scanned-pdf-skill>/scripts/ocr_pdf.py <input.pdf> \
  --cache-root /Users/paimon/Research/.derived-sources \
  --source-key "zotero:<attachment-key>" \
  --reuse-existing \
  --pdftoppm <absolute-pdftoppm-path> \
  --source-label "<stable short label>"
```

Accept `status: cache_hit` only after the tool validates the source identity and hash, output hash, page markers, page count, and non-citation-ready flag. An incomplete or invalid entry is a stop condition: inspect it rather than silently overwriting it. A cache miss may generate a new entry as a normal technical step within an authorized reading task; this does not authorize a new intellectual artifact.

To preserve a previously generated output without rerunning OCR, use the same command with `--import-text <existing-page-marked.txt>`. Import succeeds only when its contiguous PDF page markers and direct/OCR header counts match the current source PDF.

## Reading and registration

Use the surrogate to search and locate passages. Verify exact quotations, names, numbers, footnotes, tables, and printed-page mappings against the source PDF. OCR coverage does not by itself establish that the work was read or that any claim is full-text verified.

Do not create a source record solely because a technical derivative was cached. If a source record already exists or is otherwise authorized, add a compact pointer such as:

```text
local-derived:zotero/<attachment-key>/<source-hash-prefix>
```

Record the extraction method, PDF-page coverage, and non-citation-ready limit. Do not copy the OCR text or the absolute Zotero source path into the source record.
