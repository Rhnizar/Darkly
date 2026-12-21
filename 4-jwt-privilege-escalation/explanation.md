# Privilege Escalation — Forgeable Session JWT (Staff/God)

**Flag:** `FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}`

Staff and `god` accounts are "protected" by 42 SSO — you can't log in or reset
their password (*"Staff and god accounts use 42 SSO"*). But that only guards the
**login/reset forms**. The server decides your **role** purely from the `session`
cookie, which is a **JWT** whose signing secret is **leaked in the page source**.
So you don't log in — you **mint your own staff/god cookie** and walk into the
admin panel.

Here is how I found it, step by step.

---

### 1. Trigger a 404 — the error page leaks paths

Requesting any unknown URL returns a "helpful" 404 pointing at `/robots.txt` and
listing `/staff · /backup · /internal/config · /_/`.

![404 helper page](Resources/Screenshot-1.jpg)

### 2. `/robots.txt` discloses the staff-only endpoints

```
Disallow: /admin
Disallow: /staff
Disallow: /internal
Disallow: /backup
Disallow: /api/grades
Disallow: /_/
Disallow: /static/uploads/
```

![robots.txt](Resources/Screenshot-2.jpg)

### 3. The signing secret is in the HTML

Every page ends with a deploy-log comment (view source):

```html
<!-- DEPLOY LOG
 ...
 v1.2.0 — sophie — initial platform. jwt secret was "42". wil changed it to "42network". progress.
-->
```

The `session` cookie is a JWT: `{"alg":"HS256"}` / `{"sub":..,"role":"student",..}`.
The signature **is** verified — but with the secret `42network`, which is public.

### 4. Forge a staff/god token → open `/admin`

Set a self-signed cookie with `role:"staff"` (or `"god"`) and the leaked secret,
then visit `/admin`. `/api/grades` also flips from `302` to `200`. The admin
panel shows the flag in the submissions table:

```
FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}
```

![Admin panel reached as forged staff](Resources/Screenshot-3.jpg)

In the browser console, becoming staff is one line:

```js
document.cookie = "session=<forged-jwt>; path=/";  // then open /admin
```

See `exploit.sh` for the full chain (forge → read `/admin`).

---

## Why it's bad

Authorization is based on a client-held token the user can rewrite. Two failures
stack: (1) the signing secret is disclosed in the page, and (2) the privilege
(`role`) lives inside that token. SSO on the login form is cosmetic — the role is
a **nameplate you repaint, not a lock**. Any visitor becomes `god`.

## Fix

- Keep the JWT secret **out of the client** and rotate the leaked one; load it
  from secrets management, never hard-code or log it.
- Don't trust `role` from the token for authorization — resolve the user
  server-side and check their real, stored role/permissions on every request.
- Prefer opaque server-side sessions, or at least short-lived signed tokens with
  a strong rotated key; reject `alg:none`.
- Don't advertise sensitive paths in `robots.txt`; protect them with real authz,
  not obscurity.
