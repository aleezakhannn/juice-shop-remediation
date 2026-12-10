# Remediation: OWASP Juice Shop

**Date:** 9-10 December 2026
**Source:** Fixes applied directly to Juice Shop's source code (cloned from GitHub), run locally via `npm start` instead of the prebuilt Docker image, so the vulnerable code could be edited.

## Fix 1: SQL Injection in Login

**File:** `routes/login.ts`
**Vulnerable line (before):**
```ts
models.sequelize.query(`SELECT * FROM Users WHERE email = '${req.body.email || ''}' AND password = '${security.hash(req.body.password || '')}' AND deletedAt IS NULL`, { model: UserModel, plain: true })
```

**Fixed line (after):**
```ts
models.sequelize.query(`SELECT * FROM Users WHERE email = :email AND password = :password AND deletedAt IS NULL`, {
  replacements: { email: req.body.email || '', password: security.hash(req.body.password || '') },
  model: UserModel,
  plain: true
})
```

**Why this fixes it:** The original code built the SQL query by directly inserting the raw user input into the query string. Submitting `' OR 1=1--` as the email closed the string early and added a condition that is always true, bypassing the password check entirely. The fix uses named parameter bindings (`:email`, `:password`), so user input is always treated as a literal data value by the database driver, never as part of the SQL syntax.

**Before:** [before-sqli.png](images/before-sqli.png) — logging in with `' OR 1=1--` as the email successfully authenticates.

**After:** [after-sqli.png](images/after-sqli.png) — the same payload now fails to log in.

## Fix 2: DOM-Based XSS in Search

**File:** `frontend/src/app/search-result/search-result.component.ts`
**Vulnerable line (before):**
```ts
this.searchValue = this.sanitizer.bypassSecurityTrustHtml(queryParam)
```

**Fixed line (after):**
```ts
this.searchValue = queryParam
```

**Why this fixes it:** The component read the `q` parameter straight from the URL and explicitly told Angular's sanitizer to trust it as safe HTML (`bypassSecurityTrustHtml`), disabling Angular's default output encoding. Since the template binds this value with `[innerHTML]`, any HTML or script in the URL (such as `<iframe src="javascript:alert('XSS')">`) executed in the browser. Removing the bypass restores Angular's default sanitization, which strips dangerous tags and attributes before rendering.

**Before:** [before-dom-xss.png](images/before-dom-xss.png) — visiting `/#/search?q=<iframe src="javascript:alert('XSS')">` triggers an alert.

**After:** [after-dom-xss.png](images/after-dom-xss.png) — the same URL no longer triggers an alert.

## Rebuild Steps Used

```
npm run build:server
npm run build:frontend
npm start
```

(The frontend build required `--optimization=false` in this environment, because the production optimization step tried to fetch Google Fonts and the lab network could not reach it. This does not affect the security fix itself.)

## Scope and Limitations

- Only 2 of the 3 verified findings were remediated, as required.
- The reflected XSS in search (via the search box, not the URL) was not fixed in this round, and remains a known issue.
- A related XSS bypass on a different line (`restfulXssChallenge`, product review data) was noticed but not in scope for this task and was left unfixed.
- Fixes were applied to a local source checkout, not the Docker image used in earlier tasks, since the image is precompiled and cannot be edited directly.