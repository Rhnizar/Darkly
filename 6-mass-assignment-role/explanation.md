# Privilege Escalation — Mass Assignment via `PATCH /api/profile`

**Flag:** `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}`

The profile API lets you update your own account, but it **trusts whatever JSON
fields you send** — including `role`. A plain student can `PATCH` their own
`role` to `cadet` (mass assignment / broken object-property-level
authorization). Re-logging in mints a JWT with the new role, which unlocks the
cadet-gated **Staff dashboard** and its flag.

Here is how I found it, step by step.

---

### 1. The hint on the staff page

As a `student`, `/staff` shows the dashboard locked with a very literal hint:

```
Cadet access required. Try PATCH /api/profile with the right fields.
```

![Staff page as a student](Resources/Screenshot-1.jpg)

### 2. PATCH your own role

Send `PATCH /api/profile` with `{"role":"cadet"}` using your normal session.
The server accepts the client-supplied `role` and saves it:

```bash
curl -v -b "session=<your student session>" \
  -X PATCH http://localhost:4942/api/profile \
  -H "Content-Type: application/json" \
  --data '{"role":"cadet"}'
# -> 200 OK ... "role": "cadet"
```

![PATCH request flips role student → cadet](Resources/Screenshot-2.jpg)

### 3. Re-login → open the Staff dashboard → flag

Authorization is based on the `role` claim in the session JWT, so log out and
back in to get a fresh token (now `role:"cadet"`), then open `/staff/dashboard`:

```
🔒 Cadet+ access granted — internal staff flag: FLAG{just_p4tch_y0ur_0wn_r0l3_lol}
```

![Staff dashboard unlocked as cadet](Resources/Screenshot-3.jpg)

The account is now visibly a **CADET** — the badge on the profile (and
`Role: CADET` in Account info) confirms the student was upgraded:

![Profile shows the CADET badge](Resources/Screenshot-4.jpg)

See `exploit.sh` for the one-shot version (reset/login → PATCH → re-login →
read the flag).

---

## Why it's bad

The endpoint binds request fields straight onto the user record with no
allow-list, so a security-sensitive attribute (`role`) is attacker-controlled.
Any student can promote themselves to `cadet` (and from there reach staff-only
features). Privilege must never be settable by the user whose privilege it is.

## Fix

- **Allow-list** the fields a user may change (e.g. first_name, last_name,
  campus, avatar). Never bind `role`, `level`, `id`, `verified`, etc. from the
  request body.
- Change roles only through a separate, admin-only, audited endpoint.
- Re-check authorization against the **server-side stored** role, and don't echo
  sensitive fields (`pw_hint`, `recovery_code`) back in the API response.
