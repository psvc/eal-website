# EAL Candidate Intake: Product and Operations Guide

Last updated: 11 December 2026

## 1. What it is

A candidate intake form at https://eal.world/candidates/ that collects where a person is on the route to an aircraft maintenance career (EASA Part-66). It stores each submission in a private Google Sheet, stores an optional CV or certificate in a private Google Drive folder, and emails the owner an alert with links.

The site stays static on GitHub Pages. Google Apps Script is the only backend.

## 2. Architecture

| Layer | Component | Location |
|---|---|---|
| Front end | Static HTML form with inline JS | `candidates/index.html` (GitHub Pages) |
| Backend | Google Apps Script web app (write-only) | Script bound to the private Sheet; `Code.gs` and `appsscript.json` |
| Data | Google Sheet, tab `Candidates` | Private, owner account only |
| Files | Google Drive folder | `1-5eAKFDYv9c8feG4PxdxOgMRXG6N_Ko_` (restricted) |
| Alerts | `MailApp` email to `NOTIFY_EMAIL` | Script Properties |
| Hosting | GitHub Actions to GitHub Pages | `.github/workflows/*.yml` (jobs: `build`, `deploy`) |

Flow: browser POSTs JSON (`text/plain`) to the Apps Script `/exec` URL, which validates it, saves the file to Drive, appends a row to the Sheet, and sends the notification email.

## 3. Features

- Six-section intake: stage, about you, route, interests, free text, optional file, consent.
- Optional CV or certificate upload: PDF, DOC or DOCX, max 5 MB, sent as base64 in the same request.
- Server-side validation with allow-lists for every dropdown and radio value.
- Spam protection: honeypot field (`website`), minimum fill time (4 s), 3 submissions per hour per email, duplicate-submission guard by `submission_id`.
- Formula-injection protection and control-character stripping on all text fields.
- Notification email contains the Sheet link, the CV folder link, and the uploaded file link when present.

## 4. Sheet columns

`received_at, submission_id, stage, modules, category, name, email, phone, country, education, english, background, path, relocate, start, interests, story, consent, page, lang, status, owner_notes, file_name, file_id, file_url, file_size`

Route values: `path_a` Internship, `path_b` Junior employment, `path_b_senior` Experienced employment (holds an AML), `unsure`. `path_c` is reserved for a future product. Filter on `path_b*` for all Path-B candidates.

Licence category values: `none, a, b1, b2, b3, c, other`.

## 5. Configuration

Script Properties (Apps Script > Project Settings):

| Property | Purpose |
|---|---|
| `NOTIFY_EMAIL` | Address that receives the alert per submission |
| `SHEET_ID` | Only if the script is not bound to the Sheet |
| `TURNSTILE_SECRET` | Only if Cloudflare Turnstile is added later |

Constants at the top of `Code.gs`: `SHEET_NAME`, `UPLOAD_FOLDER_ID`, `MAX_FILE_BYTES` (5 MB), `MAX_REQUEST_CHARS` (8 M), `MIN_ELAPSED_MS` (4000), `MAX_PER_HOUR_PER_EMAIL` (3), `ALLOWED_FILE_TYPES`.

`appsscript.json` must declare these scopes: `spreadsheets`, `drive`, `script.send_mail`. Web app settings: Execute as Me, Who has access Anyone.

## 6. How to make changes

### A. Add or change a dropdown or radio option
1. In `candidates/index.html`, edit the `<option>` or `<input value="...">`. Visible text can change freely; the `value` must match the script.
2. In `Code.gs`, add the same value to the matching list in `ALLOWED`.
3. Push the HTML, then redeploy the script (section 7).

A value missing from `ALLOWED` makes the form fail with `invalid:<field>`.

### B. Add a new field
1. Add the input to `index.html` and its name to the list in `payload()`.
2. In `Code.gs`, add the header to `HEADERS` at the end, add the value to the `row` array in the same position, and add a limit to `MAX` or a list to `ALLOWED`.
3. Run `setup()` once to append the new column, then redeploy.

### C. Change the file rules
Edit `MAX_FILE_BYTES` and `ALLOWED_FILE_TYPES` in `Code.gs`, and `MAX_FILE_BYTES` and `ALLOWED_FILE_TYPES` in the page script. Keep both sides in sync. Keep `MAX_REQUEST_CHARS` above about 1.4 times the file limit.

### D. Change the notification email
Edit `notify_()` in `Code.gs`. Change recipients through the `NOTIFY_EMAIL` property, not in code.

### E. Change the endpoint
Only needed if a brand-new deployment is created. Update `ENDPOINT` in `candidates/index.html` and push.

## 7. Deploying

Script changes: Deploy > Manage deployments > pencil on the existing deployment > Version: New version > Deploy. This keeps the same `/exec` URL. Do not choose "New deployment" unless you also update `ENDPOINT`.

Site changes: commit and push to `main`. GitHub Actions builds and deploys to Pages. If the deploy job fails, use "Re-run failed jobs". Do not re-run all jobs.

## 8. Testing checklist

1. Hard-refresh the page, wait at least 5 seconds before submitting.
2. Use an email address not used in the last hour.
3. Submit once without a file and once with a small PDF.
4. Confirm: new Sheet row, file in the Drive folder, `file_*` columns filled, email with all three links.

## 9. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Page says "Thank you" but no row or email | Submitted in under 4 s, reused `submission_id` (reload the page), or honeypot filled by autofill |
| `invalid:<field>` | Value missing from `ALLOWED`; update the script and redeploy |
| `invalid:file_type` | File MIME type not in `ALLOWED_FILE_TYPES` |
| `rate_limited` | More than 3 submissions per hour from one email |
| Old email text or old behaviour | Page posts to an older deployment, or the new script version was not deployed |
| "You do not have permission to call DriveApp..." | Missing Drive scope. Declare scopes in `appsscript.json`, run a test function, approve consent, redeploy |
| GitHub "No artifacts named github-pages" | Intermittent Pages race; keep build and deploy as separate jobs and re-run failed jobs only |
| "Multiple artifacts named github-pages" | A full re-run uploaded a second artifact; start a fresh run with a new commit |

To see the real server response, open DevTools > Network, find the `echo` request after the 302, and read its Response. Server logs are under Apps Script > Executions.

## 10. GDPR and security notes

- Keep the Sheet and Drive folder private; share only with named accounts. Do not use "Anyone with the link".
- Use a Google Workspace account with the Cloud Data Processing Addendum accepted for production processing of candidate data.
- Publish a privacy notice covering controller, purposes, lawful basis, recipients (Google, GitHub), retention and data-subject rights.
- Set a retention rule and delete files and rows by `submission_id` on request.
- Never commit submissions, CVs or exports to the repository.
- Files created by the script are owned by the executing account; consider a Shared Drive so ownership does not depend on one person.

## 11. Change log

- Notification email now includes the Sheet link.
- Added optional CV upload to a private Drive folder, with four new Sheet columns.
- Email now includes the CV folder link and the uploaded file link.
- Added licence categories B3 and C.
- Added route `path_b_senior` (Experienced employment); `path_c` reserved.
- Pages workflow split into `build` and `deploy` jobs.
- Declared explicit OAuth scopes in `appsscript.json`.
