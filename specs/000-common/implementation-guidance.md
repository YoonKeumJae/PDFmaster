# Implementation Guidance: PDFmaster Common Policies

**Purpose**

This document collects cross-cutting implementation guidance for all PDF feature specs in this repository (merge, split, rotate, reorder, etc.). It focuses on WHAT to enforce and WHY, not HOW to implement specific features. Use it to keep consistent behavior across features and to speed up implementation decisions.

## Scope

- Applies to all features under `specs/*` that manipulate PDF files or produce PDF outputs.
- Covers file handling, naming/encoding, limits, error codes, client vs server guidance, observability, QA/test cases, and recommended libraries/patterns.

## File size & memory limits

- Per-file upload limit: 100 MB.
- Total-processing limit per job: 500 MB (sum of inputs and in-memory expansions). If exceeded, reject the job with `ERR_TOO_LARGE` and present a clear user message.
- Soft warning threshold: 80% of either limit — UI should warn users before they exceed limits and explain consequences.
- Large documents: for >200 pages or extremely large files, prefer lazy rendering (chunk thumbnails) and background processing guidance.

## Filename and encoding rules

- Encode all filenames and ZIP archive names using UTF-8.
- Normalize filenames by:
  - Replacing unsafe characters with `_` (control chars, path separators).
  - Truncating to 200 Unicode code points (preserve extension).
  - Preserving original human-readable portion when possible.
- Output filename patterns (recommended):
  - Merge: `원본명_merged.pdf`
  - Split: `원본명_split.zip` (internal files: `원본명_1-3.pdf`, `원본명_(1).pdf` for duplicate names)
  - Rotate: `원본명_rotated.pdf`
  - Reorder: `원본명_reordered.pdf`

## Encryption / password-protected PDFs

- Default policy: encrypted (password-protected) PDFs are not supported for editing operations unless explicit password is provided by the user and verified. When unsupported, return `ERR_ENCRYPTED` and show a clear message.
- If a password is provided by the user, the implementation must validate it before attempting edits. If validation fails, return `ERR_ENCRYPTED`.

## Error codes (standardized)

Use these common error codes across features when applicable:

- `ERR_ENCRYPTED` — file is password-protected or requires a password.
- `ERR_CORRUPT` — file cannot be parsed or appears corrupted.
- `ERR_TOO_LARGE` — file or total job exceeds size limits.
- `ERR_INVALID_INPUT` — invalid page ranges, invalid operations, or malformed request.
- `ERR_OOM` — out-of-memory (client or server) during processing.
- `ERR_UNKNOWN` — fallback for unexpected failures; include server-side trace IDs for diagnosis.

Error messages shown to users should be clear, non-technical, and actionable (e.g., "파일이 암호화되어 있어 처리할 수 없습니다. 비밀번호를 입력하거나 다른 파일을 업로드하세요.").

## Client vs Server processing guidance

- Default recommendation: perform manipulations client-side (browser) to minimize data exposure and server storage. Use client libraries (see below) and only upload files to server when necessary.
- Server-side processing is acceptable when:
  - Files exceed client memory limits and a server job/worker model is required.
  - Integration with backend workflows or persistence is required.
- When server-side is used:
  - Use job-based APIs (create job → status → download pattern).
  - Avoid long-term storage: ephemeral storage with TTL and authenticated access.
  - Provide progress/status endpoints and clear retry semantics.

## Recommended libraries & tech

- Client (browser): `pdf-lib` (JS) for lightweight editing; WASM-based engines or `pdf.js` for heavier rendering/thumbnailing.
- Server: language-appropriate PDF libraries (e.g., `pikepdf`/`qpdf` wrappers for Python, or headless utilities) — choose based on team expertise. If using JS on server, `pdf-lib` or platform bindings to native tools are acceptable.
- For thumbnails: prefer `pdf.js`'s rendering or a WASM rasterizer; avoid full rasterization for simple page-order ops.

## Undo / history strategies

- Implement Undo/Redo on the client whenever possible. Keep entries lightweight (store page index + previous angle or an operation delta) to minimize memory usage.
- Minimum undo depth: 10 steps for rotate, 20 steps for reorder (as defined in specs). Allow configurable limits based on memory.

## Bookmarks and internal links

- When pages are reordered/removed/inserted, attempt to remap bookmarks and internal links to new page numbers.
- If automatic remapping is not possible or uncertain, present a user choice to:
  - Keep original bookmarks (may point to wrong pages),
  - Remove bookmarks, or
  - Attempt best-effort remap and show a report of remapped vs failed bookmarks.

## API patterns (server jobs)

- Use job-based HTTP APIs for server-side processing:
  1. `POST /api/<feature>` — submit job (optionally upload or reference file)
  2. `GET /api/<feature>/{jobId}/status` — poll for progress
  3. `GET /api/<feature>/{jobId}/download` — download result when ready
- Jobs should return a JSON payload with `jobId`, `status`, `progress` (0–100), and error codes when failed.

## Observability & metrics

- Track these core metrics for each feature/job:
  - Processing time (ms)
  - Success / failure counts and rates
  - Error codes distribution (counts per error code)
  - Client memory OOM occurrences
  - Average and percentile processing times (P50/P90/P99)
- Emit structured logs or traces with jobId and correlation IDs to help debugging.

## Security & privacy

- Prefer client-side processing to avoid moving sensitive documents to servers.
- When server-side processing is used, encrypt data in transit and at rest; minimize retention and provide clear TTL for job artifacts.
- Log minimal PII; when logging filenames, normalize them and avoid storing file content in logs.

## QA & automated tests (recommended checklist)

- Filename handling: Korean filenames, long filenames truncated to 200 chars, special chars replaced.
- Limits: verify per-file 100MB and total 500MB behaviors, and 80% soft warning.
- Encrypted files: upload encrypted PDF and confirm `ERR_ENCRYPTED` behavior.
- Error conditions: corrupt file handling, invalid ranges, OOM scenarios.
- Feature-specific flows: merge/split/rotate/reorder primary flows with multiple pages and edge cases (>200 pages).
- Bookmarks/links: remap success and failure scenarios.
- Undo/Redo: validate depth and correctness.

## Implementation notes for engineers

- Keep specifications technology-agnostic in `specs/*`; use this file for engineering decisions that must be consistent across features.
- When in doubt, prefer conservative defaults that avoid data exposure (client-side processing, no storage).
- Document any deviation from these rules in the feature spec with a justification.

---
*Created*: 2025-12-16
