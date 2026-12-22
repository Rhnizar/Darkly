# Path Traversal / LFI — Project Download Endpoint

**Flag:** `FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}`

`GET /projects/download?file=<name>` serves project guides from a fixed
`resources/` directory, but it **joins the path without sanitizing** the `file`
parameter. Supplying `../` climbs out of that directory and reads arbitrary
files on the server.

Here is how I found it, step by step.

---

### 1. The hint is in the page source

Viewing the Projects page source (DevTools → Elements) reveals developer
comments that give the bug away:

> `<!-- dorian: /projects/download serves any file you ask for. wil: it's a feature, not a directory listing. -->`
> `<!-- hey if you're reading source: faq_darkly.pdf has a note at the bottom. -->`

(The `/backup` endpoint corroborates the target: its response headers leak
`x-backup-exclude: data/private_notes.txt`, naming a sensitive file kept out of
the public webroot.)

![Source comments on the Projects page](Resources/Screenshot-1.png)

### 2. Climb out with `../`

`file=welcome.pdf` returns the intended guide, but the path is built by plain
concatenation, so `../` escapes `resources/`. One level up sits
`private_notes.txt`:

```
GET /projects/download?file=../private_notes.txt   →   200 OK (text/plain)

# 42 Network — internal ops note (NOT for the public webroot) — wil
# reminder: rotate the pb_admin password after the security audit. (we won't.)
# emilie keeps saying /projects/download joins paths without sanitizing. it's fine.
recovery_flag=FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}
```

![Burp Repeater — traversal request leaks the internal note and flag](Resources/Screenshot-2.png)

### 3. The filter is incomplete

There *is* a filter, but it only blocks deeper climbs (`../../etc/passwd` → `403`).
A single `../` sails through — which is all that's needed to reach the secret.

See `exploit.sh` for the one-liner.

---

## Why it's bad

Reading files outside the intended directory discloses secrets, source, config
and credentials. Here it leaks an internal ops note (and a pointer at the
unrotated PocketBase admin password). A stronger traversal or a different base
directory could expose far more — SSH keys, `.env`, the database file.

## Fix

- **Never build filesystem paths from user input.** Map an allow-list of names
  to fixed paths, or serve files by opaque ID, not by filename.
- If a path must be derived, canonicalize it (`os.path.realpath`) and verify the
  result is still **inside** the intended base directory before opening it;
  reject anything containing `..`, absolute paths, or encoded separators.
- Keep sensitive files out of (and above) any web-served directory entirely.
- Don't leave hints in HTML comments or verbose headers (`/backup`).
