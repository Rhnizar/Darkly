# CSRF — No Origin Validation on Profile Update

**Flag:** `FLAG{csrf_4ny_0r1g1n_1s_w3lc0m3}`

The profile update endpoint (`POST /profile/me/settings`) changes account state
but has **no CSRF protection**: no CSRF token, and it **accepts the request
whatever the `Origin` header says**. A cross-site request from any attacker page
is processed as if it came from the site itself. The server even admits it —
replying *"Cross-origin update accepted (no CSRF token)"* with the flag.

Here is how I found it, step by step.

---

### 1. The target: the profile update form

`POST /profile/me/settings` updates first name / last name / campus for the
logged-in user. A state-changing POST with no hidden CSRF token in the form.

![Profile update form](Resources/Screenshot-1.jpg)

### 2. Replay it cross-origin with curl

Send the same POST but with a **foreign `Origin`** header (`evil.example.com`).
The server doesn't check it — the update goes through and the response hands back
the flag:

```bash
curl -i -X POST "http://localhost:4942/profile/me/settings" \
  -b "session=<any-logged-in-session>" \
  -H "Origin: https://evil.example.com" \
  --data-urlencode "first_name=John" \
  --data-urlencode "last_name=Doe" \
  --data-urlencode "campus=Wilcity"
# -> 302 Location: /profile/me/settings?csrf_flag=FLAG{csrf_4ny_0r1g1n_1s_w3lc0m3}
```

The verbose exchange — note the forged `Origin` on the request and the flag in
the `302` response:

![curl request with forged Origin → flag in response](Resources/Screenshot-3.jpg)

A same-origin (or absent) `Origin` just returns `?success=1`; a cross-site
`Origin` is what proves the missing validation.

### 3. The server confirms the cross-origin write

Loading the resulting page shows the banner with the flag:

```
Cross-origin update accepted (no CSRF token): FLAG{csrf_4ny_0r1g1n_1s_w3lc0m3}
```

![Cross-origin update accepted — flag](Resources/Screenshot-2.jpg)

See `exploit.sh` for the one-shot version.

---

## Why it's bad

With no CSRF token and no origin/referer check, any website the victim visits can
silently submit this form in their name (and the same pattern applies to the
other POST endpoints, e.g. password change / avatar upload), changing their
account data without consent.

## Fix

- Require an **anti-CSRF token** (per-session or double-submit) on every
  state-changing request and verify it server-side.
- **Validate `Origin`/`Referer`** against an allowlist and reject mismatches.
- Set session cookies `SameSite=Strict` (or `Lax`) and `Secure`.
- Use POST (never GET) for state changes — and don't rely on that alone.
