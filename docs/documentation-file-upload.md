# File upload

**Source:** Optum Design Standards > Components > Web components > File upload

## Overview
File upload lets users add their own files within a form or as a standalone control. It supports file selection, drag-and-drop, upload progress, and validation.

## Component usage
- **Use when:** Uploading one or more files, supporting drag-and-drop, or displaying upload progress.
- **Avoid:** A modal for multiple uploads, because the uploaded-file cards stack vertically.
- Request uploads only when essential to delivering the service.

## Anatomy
1. Field label.
2. Optional hint text listing allowed file types and size limits.
3. Select file button.
4. Optional file count/status.
5. Upload panel.
6. Upload icon.
7. Upload panel label.
8. Optional Upload button.

## Layout and formatting
- The component's height grows with content; a configurable maximum height can enable scrolling, but is off by default.
- Text and long filenames wrap within their containers, including filenames with no natural break.
- On small breakpoints, a file card's action button wraps below its other content.
- Usually embedded in a page or form.
- Mark required fields with `*` and explain the convention at form level; optional fields have no indicator.
- Show restrictions in helper text, including accepted file types and sizes.

## Upload behavior
1. Select **Select Files** to open the device's file picker, or drag files onto the drop area.
2. By default, uploads begin immediately after file selection.
3. Uploaded-file cards replace the drag-and-drop panel and expand as files are added.
4. When files are added together, sort alphanumerically (`0–9`, `A–Z`). When added one at a time, show the newest first.
5. Each file card shows name, size, progress, and an action button.
6. Default action during upload: **Cancel**. After completion or error: **Remove**.
7. Text near **Select Files** communicates the number of files uploading or uploaded.

## Upload-via-button modifier
- Defers upload until the user presses a separate **Upload** button below the uploader, left-aligned.
- Appropriate for standalone uploaders, reducing server calls, or checking files before upload.
- **Do not use inside forms**, where a second primary action can confuse users.
- If another primary action is already on the page, use a tertiary upload button; otherwise primary or tertiary may be appropriate.
- The Upload button remains disabled until a file is selected, per the source.
- When more than two file cards exist, a skip link appears above them on keyboard navigation, letting users bypass per-file controls to reach Upload.

## Validation and errors
- By default, there are no file restrictions; configure allowed/disallowed types, minimum/maximum sizes, file-count limits, and duplicate restrictions as needed.
- Show validation or server errors both at component level and on affected files.
- If a file violates multiple rules, show each applicable error.
- Keep customized messages short and specific.

### Default component-level messages
- Failed files: `X of Y files have not uploaded. See the list of files for error details`
- File count limit: `Only X files can be uploaded`

### Default file-level messages
| Condition | Message |
|---|---|
| Maximum size | `File size exceeded` |
| Minimum size | `File size is too small` |
| Accepted or restricted type | `File type not permitted` |
| Duplicate | `Duplicate files are not permitted` |
| Internal server error | `Internal server error. Remove and try again.` |
| Network error | `Network error. Remove and try again.` |

## Usage guidelines
- Request files only when necessary.
- Clearly disclose restrictions before upload through helper text.
- Make errors specific and actionable.
- Avoid the separate Upload-button variant within forms.

## Accessibility notes from the page
- Explain accepted types and limits in helper text.
- Provide a keyboard skip link past multiple file cards in deferred-upload mode.
- Maintain clear status and error messages for the uploader and each file.
- The extracted page did not include a dedicated keyboard-interactions table.
