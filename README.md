# Serverless Contact Form with Email

A static contact form that sends submissions via email using AWS Lambda, API Gateway, and SES — no backend server required.

## Architecture

Browser (index.html + app.js)
  → API Gateway (HTTP API, POST /contact)
    → Lambda (contactFormHandler, Node.js)
      → SES (sends email)

## Files

- `index.html` — contact form markup
- `style.css` — styling
- `app.js` — front-end logic; POSTs form data to the API Gateway endpoint
- `index.mjs` (deployed to Lambda, not in this repo folder) — backend handler that validates input and sends email via SES
- `form_handler.py` — alternative/reference backend (Python + DynamoDB), not yet deployed — planned for a future iteration

## AWS Resources Used

- **SES**: verified email identity (sandbox mode) used as both sender and recipient
- **IAM Role**: `contact-form-lambda-role` — AmazonSESFullAccess + AWSLambdaBasicExecutionRole
- **Lambda**: `contactFormHandler` (Node.js 20.x)
  - Env vars: `SOURCE_EMAIL`, `DEST_EMAIL`, `ALLOWED_ORIGIN`
- **API Gateway**: HTTP API `contact-form-api`
  - Route: `POST /contact`
  - CORS: Origin `*`, Headers `content-type`, Methods `POST, OPTIONS`
  - Stage: `$default` (auto-deploy)

## Setup Summary

1. Verify sender/recipient email in SES (Verified identities).
2. Create IAM role for Lambda with SES + basic execution permissions.
3. Create Lambda function, paste handler code, deploy.
4. Set Lambda environment variables (`SOURCE_EMAIL`, `DEST_EMAIL`, `ALLOWED_ORIGIN`).
5. Create HTTP API in API Gateway, integrate with Lambda, add `POST /contact` route.
6. Configure CORS on the API.
7. Update `app.js`'s `API_URL` to the API Gateway invoke URL.
8. Test by submitting the form and checking CloudWatch logs for errors.

## Debugging Journey — Every Error We Hit, Why, and the Fix

Getting from "deployed" to "actually working" surfaced six separate, stacked problems. Documenting them here since each one taught something about how these AWS pieces actually behave.

### 1. Page loaded unstyled, JS didn't run — `net::ERR_FILE_NOT_FOUND`

**Symptom:** Opening `index.html` directly in the browser (`file://...`) showed an unstyled page, and DevTools Console showed `Failed to load resource` for both `css/style.css` and `js/app.js`.

**Why:** The HTML referenced `js/app.js` and `css/style.css` as if they lived in subfolders, but the actual files (`app.js`, `style.css`) sat flat in the same folder as `index.html`. The browser looked in subfolders that didn't exist.

**Fix:** Edited the `<script>` and `<link>` tags in `index.html` to point directly to `app.js` and `style.css` (no folder prefix), matching the real file layout.

### 2. Lambda code pasted as CommonJS into an ES Module file

**Why:** AWS Lambda's console created `index.mjs` (the `.mjs` extension signals an ES Module), but the first version of the handler code was written using `require()` / `exports.handler`, which is CommonJS syntax and doesn't work in `.mjs` files.

**Fix:** Rewrote the handler using `import` / `export const handler = ...` syntax to match the ES Module file.

### 3. Form submit did a full page reload instead of calling the API

**Symptom:** Network tab showed only one blocked request for `index.html` — no request to the API at all.

**Why:** This turned out to be a symptom of problem #1 — since `app.js` had failed to load, no `submit` event listener was ever attached to the form, so the browser did its default behavior (a normal page navigation) instead of the intercepted `fetch()` call.

**Fix:** Resolved once problem #1 was fixed and `app.js` actually loaded.

### 4. `Failed to fetch` — CORS preflight blocked

**Symptom:** Console showed: `Access to fetch ... has been blocked by CORS policy: Response to preflight request doesn't pass access control check: No 'Access-Control-Allow-Origin' header is present.`

**Why:** Browsers send an automatic `OPTIONS` preflight request before a cross-origin POST with a JSON body, to ask the server "are you okay with this origin/method/headers?" API Gateway is supposed to auto-answer this using its CORS configuration — but the CORS settings hadn't actually been saved correctly (see #5).

**Fix (partial, revealed a deeper bug):** Investigated the CORS config page directly.

### 5. CORS settings showed "No Origins are allowed" despite having been configured

**Why:** In the API Gateway CORS UI, **Methods** are added as removable chips by selecting from a dropdown — but **Origin** and **Headers** need you to type the value AND click a separate **Add** button next to the field. Typing `*` into the Origin box and just clicking Save (without clicking "Add" first) discarded the value. Only the Methods (`POST`, `OPTIONS`) had actually saved.

**Fix:** Re-entered `*` for Origin and `content-type` for Headers, clicking **Add** next to each field before Save, turning them into chips. Confirmed by revisiting the CORS page and seeing "1 Origin is allowed" instead of "No Origins are allowed."

### 6. CORS fixed, but got a plain `500` error with no visible logs

**Symptom:** Form now showed "Submission failed" (a real API response, not a network failure) with a 500 status, but CloudWatch showed "Log group does not exist."

**Why:** The Lambda's IAM role (`contact-form-lambda-role`) only had `AmazonSESFullAccess` attached — it never had permission to create a CloudWatch log group or write log events. Lambda functions need `AWSLambdaBasicExecutionRole` (or equivalent) for that, and it isn't attached automatically when you pick "use an existing role."

**Fix:** Attached the `AWSLambdaBasicExecutionRole` managed policy to `contact-form-lambda-role`. Log group appeared on the next invocation.

### 7. Real Lambda error: `ReferenceError: document is not defined`

**Why:** The front-end script (browser JS, using `document.getElementById`) had accidentally been pasted into the Lambda's `index.mjs` instead of the actual backend handler code. `document` only exists in a browser — Lambda has no DOM, so it crashed immediately on every invocation.

**Fix:** Replaced the Lambda's code with the correct backend handler (SES-sending logic, no DOM references).

### 8. SES `MessageRejected: Email address is not verified`

**Why:** The SES identity for the sender/recipient email had been *created* early on, but the verification link AWS emailed was never actually clicked — the identity sat in "Verification pending" the entire time, even though every other piece (Lambda, API Gateway, IAM) was already correctly wired up.

**Fix:** Found the AWS verification email (check Spam folder if missing), clicked the link, confirmed status flipped to "Verified" in SES → Identities.

### Result

After fixing all eight, form submission returned `{ success: true }`, showed "Message Sent!" in the UI, and the actual email arrived (landed in Spam — expected, since sending an email to yourself from yourself is a common spam-flag trigger, not a config problem).

## Known Issues / Notes

- SES account is in **sandbox mode** — can only send to verified addresses. Request production access to email arbitrary users.
- `form_handler.py` (Python/DynamoDB version) is a fuller reference implementation matching the original assignment brief, not yet wired up — would require a DynamoDB table and adjusting the API Gateway payload format (it expects REST API v1 event shape, not the default HTTP API v2 shape).

## TODO

- [ ] Decide whether to switch backend to `form_handler.py` (Python + DynamoDB)
- [ ] If keeping DynamoDB requirement, create `ContactFormSubmissions` table and add DynamoDB permissions to the Lambda role
- [ ] Move SES out of sandbox for production use
- [ ] Host front end (e.g. S3 static website) instead of running locally