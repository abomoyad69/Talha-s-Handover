## Landing Page – Architecture and How-To Guide

- **What it is**: The landing area handles login, registration, password reset, listing assigned surveys, and running a survey runtime UI. Private Survey in short.
- **Where it lives**: Server routes in `routes/LandingPage.js`, views in `views/Landing-Page/*.ejs`, client logic in `public/scripts/landing-isurvey.js` and shared client libraries under `public/scripts`.

### Key Files

- **Server**
  - `routes/LandingPage.js`: All landing endpoints (login/register/forgot/reset/surveys/runtime, auth checks, OTP, profile save, lock mgmt).
  - `common/validators/landing-page-register.validator.js`: Express middleware to validate DTOs.
  - `common/dtos/landing-page-register.dto.js`: Registration input schema and validation rules.

- **Views**
  - `views/Landing-Page/landing-index.ejs`: Base includes, token helpers, language handling, shared libs.
  - `views/Landing-Page/landing-login.ejs`
  - `views/Landing-Page/landing-register.ejs`
  - `views/Landing-Page/landing-forgot-password.ejs`
  - `views/Landing-Page/landing-reset-password.ejs`
  - `views/Landing-Page/landing-surveys.ejs`
  - `views/Landing-Page/landing-runtime.ejs`
  - Partials/dialogs: `landing-header.ejs`, `landing-profile-dialog.ejs`, `landing-about-dialog.ejs`, etc.

- **Client**
  - `public/scripts/landing-isurvey.js`: Survey runtime bootstrapping, save/submit handlers, theme and language application.
  - Shared libs: `public/scripts/general/*`, `public/scripts/js-survey/*`, `public/scripts/js-grid/*`.

- **Styles/Assets**
  - `public/style/scss/landing-page.scss`
  - Themes: `public/themes/*.css`
  - Images: `public/style/images/base_files/*`

- **Config**
  - `Configs.js` and `Configs.*.json`: `landingPageLink`, `publishMediaPathAPI`, `theme`, rate limits, timers, flags.

### Server Endpoints (high-signal)

- Navigation
  - GET `/landing-page/` → redirects to `/landing-page/surveys`
  - GET `/landing-page/surveys` → render `landing-surveys.ejs` with user’s surveys
  - GET `/landing-page/runtime/:templateID/:surveyID/:uniqueKey?` → render `landing-runtime.ejs` with metadata/configs, session lock

- Auth views
  - GET `/landing-page/login` → `landing-login.ejs`
  - GET `/landing-page/register` → `landing-register.ejs`
  - GET `/landing-page/forgot-password` → `landing-forgot-password.ejs`
  - GET `/landing-page/reset-password?token=...` → `landing-reset-password.ejs`

- Auth APIs
  - POST `/landing-page/auth-login` → issues JWT cookie and returns token
  - GET `/landing-page/auth-check` → validates token, returns user info
  - POST `/landing-page/auth-logout` → clears cookie, expires session

- Registration/OTP
  - POST `/landing-page/send-confirmation-email` → send OTP, store & auto-expire
  - POST `/landing-page/check-otp` → verify OTP
  - POST `/landing-page/auth-register` → validates DTO, creates profile + establishment link

- Password Reset
  - POST `/landing-page/forget-password` → email reset link
  - POST `/landing-page/reset-password` → verify token and update password

- Profile
  - POST `/landing-page/save-profile` → update profile; optional password change (with strong password + old password check)

- Survey data
  - POST `/landing-page/save-answers` → sanitize and persist answers
  - POST `/landing-page/respondent-submit` → mark submitted
  - POST `/landing-page/check-unique-key` → require unique key when multiple respondent records

- Session lock management (Redis)
  - POST `/landing-page/release-survey-lock`
  - POST `/landing-page/update-lock-activity`
  - POST `/landing-page/admin-unlock-surveys`

Notes: Data via TypeORM (`common/orm-connection`, `entities/*`); messages via `routes/messages.js`.

### View Composition and Includes

- `landing-index.ejs` injects config (`landingPageLink`, `subLandingPageLinkForEjs`, `filesApi`, `runtimeVersion`), defines `fixLink()`, `setToken()/getToken()`, and loads shared libs (axios, jQuery, Bootstrap, general utilities, js-grid, js-survey).
- Language toggle stored in `localStorage` (`landingPageLanguage`), sets RTL/LTR and toggles RTL CSS.
- Individual pages (`landing-*.ejs`) rely on these globals and add their own markup.

### Client Runtime (Survey)

- `landing-runtime.ejs` passes: `templateID`, `surveyID`, `uniqueKey`, `data`, `config`, `metaDataAr/En`, `periods`, `activePeriodID`, `defaultLang`, `groupID`, `readOnly`, `navigationMode`, `tabID`.
- `landing-isurvey.js`:
  - Builds `_JSQuestioner` with metadata, handles language, theme, progress.
  - Saves via `save-answers` and submits via `respondent-submit`.
  - Applies design/theme (`themes/*.css`, `Configs.Design`).

### Validation and DTO

- `LandingPageRegisterDTO` enforces:
  - `licenseSource` required, `licenseNO` integer.
  - `password` strong (>=8) and matches `confirmPassword`.
  - Valid `email`, integer `otp`.
  - `nameOfRespondent` non-empty, `phoneNumberOfRespondent` valid mobile.
- Apply with `validateDTO(LandingPageRegisterDTO)` middleware on register route.

### Configuration Touchpoints

- `Configs.js` controls:
  - Links: `landingPageLink`, assets: `publishMediaPathAPI`.
  - UI: `theme`, `DesignJSON` (consumed in runtime).
  - Flags: `showRegisterPage`, `signUp`, `forgetPassword`.
  - Limits/timers: `RATE_LIMIT`, `countDownTimerInSeconds`.

### How to Edit (safe steps)

- UI page: edit/create `views/Landing-Page/*.ejs`; ensure `landing-index.ejs` includes are present; pass data via `res.render`.
- Route: add in `routes/LandingPage.js`; keep response shapes stable; pass template vars (`landingPageLink`, `subLandingPageLinkForEjs`, `runtimeVersion`, etc.).
- Registration rules: update `common/dtos/landing-page-register.dto.js`; keep `validateDTO(...)` on route.
- Styling: landing shell in `public/style/scss/landing-page.scss`; survey theme in `public/themes/*.css` or via `Configs.Design`.
- Language: keep both AR/EN strings; `landing-index.ejs` already flips RTL/LTR and loads RTL CSS.
- Auth: use `auth-login` → store token (`setToken()`), guard with `auth-check`, logout via `auth-logout`.
- Locks: preserve calls to `/check-survey-access`, `/update-lock-activity`, `/release-survey-lock` in any new runtime flow.
- Security: keep sanitization in `save-answers`; profile updates require strong/old password checks.

### Common Tweaks

- Toggle register page: set `showRegisterPage` in `Configs.js`.
- Customize surveys list: adjust query in `/surveys` handler and its rendering in `landing-surveys.ejs`.
- Change OTP countdown: `Configs.countDownTimerInSeconds` and `inValidateOtpAfterPeriod(...)`.
- Add dialogs/partials: create `views/Landing-Page/landing-*.ejs` and include from pages.

—

Essential pointers:
- Routes and data injection: `routes/LandingPage.js`.
- Shared includes and language: `views/Landing-Page/landing-index.ejs`.
- Survey runtime behavior: `public/scripts/landing-isurvey.js` + `public/scripts/js-survey/*`.

