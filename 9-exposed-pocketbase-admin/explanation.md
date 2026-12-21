# Exposed PocketBase Admin Console (`/_/`) + Weak Superuser Credentials

**Flag:** `FLAG{th3_und3rsc0r3_sl4sh_kn0ws_th3_w4y}`

The app's PocketBase backend is published to the network on port **8090**, so its
**superuser dashboard at `/_/`** and the admin REST API are reachable from
outside — they should be firewalled to localhost. The superuser password is
**weak/leaked** (`Darkly42Admin!`, also exposed in the XXE-readable
`/internal/config`), so anyone can log in and read the entire database, including
collections never meant to leave the server.

Here is how I found it, step by step.

---

### 1. The hint points at `/_/`

`robots.txt` disallows `/_/`, and the 404 page literally says *"Also try: …
`/_/`"*. On the app (`:4942`) that path is 404, but the **PocketBase backend**
(`:8090`) serves it:

```
$ curl -s -o /dev/null -w "%{http_code}" http://localhost:8090/_/
200
```

### 2. Weak / leaked superuser credentials

The superuser logs in with `admin@42network.local` / `Darkly42Admin!` — a weak
password, also leaked in `/internal/config` (see vuln #7, XXE):

```
$ curl -s -X POST http://localhost:8090/api/admins/auth-with-password \
    -d '{"identity":"admin@42network.local","password":"Darkly42Admin!"}'
{ "token":"eyJhbGci…", "admin":{ "email":"admin@42network.local" } }
```

![Discovery chain — exposed /_/ to superuser auth to flag](Resources/Screenshot-1.jpg)

### 3. Full database access → the internal audit flag

With the superuser token (or just by browsing the dashboard) every collection is
readable, including the internal-only `internal_audit`:

![PocketBase admin console — internal_audit flag](Resources/Screenshot-2.jpg)

```
note: "god-tier export OK — flag retained for the security audit:
       FLAG{th3_und3rsc0r3_sl4sh_kn0ws_th3_w4y}"
```

See `exploit.sh` for the one-shot version.

---

## Why it's bad

The PocketBase superuser console is full control of the database: read/modify any
record, dump every user, change roles, exfiltrate secrets. Exposing it to the
network and protecting it with a weak, leaked password means total compromise of
the backend — authentication, data, and integrity all fall at once.

## Fix

- **Do not expose** the PocketBase backend/admin UI to the network. Bind it to
  localhost and reach it only over a trusted channel (SSH tunnel / VPN), or put
  it behind an authenticated reverse proxy with an allow-list.
- Use a **strong, unique superuser password** and rotate the leaked one.
- Keep backend secrets out of app-readable endpoints (`/internal/config`) and
  out of version control.
- Enable MFA on the admin account if available, and audit superuser logins.
