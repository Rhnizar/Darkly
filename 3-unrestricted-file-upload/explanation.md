# Unrestricted File Upload — Profile Avatar

**Flag:** `FLAG{unr3str1ct3d_upl0ad_g0_brrr}`

The profile **Avatar** uploader is supposed to take an image. In reality it
accepts **any file type** — no extension check, no MIME check, no magic-byte
check. You can upload a `.php` web shell (or anything else) and the server takes
it, happily replying **"Unrestricted upload accepted"** with the flag.

Here is how I found it, step by step.

---

### 1. Open the profile settings

Logged in (here as `jdoe`, an account taken over in vuln #2), I go to
**Profile settings** → **Avatar** → *Upload image*.

![Avatar upload form](Resources/Screenshot-1.jpg)

### 2. Pick a non-image file

Instead of a PNG/JPG I choose **`shell.php`** — a tiny PHP web shell
(`<?php system($_GET["c"]); ?>`). The form doesn't restrict the picker.

![shell.php selected](Resources/Screenshot-2.jpg)

### 3. The server accepts it and drops the flag

Clicking **Upload** `POST`s the file to `/upload/avatar`. The server stores it
and redirects back with a banner:

```
Unrestricted upload accepted: FLAG{unr3str1ct3d_upl0ad_g0_brrr}
```

![Flag banner](Resources/Screenshot-3.jpg)

The upload endpoint returns
`302 → /profile/me/settings?upload_flag=FLAG{unr3str1ct3d_upl0ad_g0_brrr}`,
confirming the file was accepted with zero validation.

---

## Why it's bad

Accepting arbitrary files is one of the most dangerous web flaws. If the upload
directory is web-served and the server executes scripts (PHP here), an attacker
uploads a web shell and gets **remote code execution**. Even without execution,
it enables stored XSS (`.html`/`.svg`), malware hosting, and content-spoofing.
(The platform even ships jdoe's "avatar" as a 2 MB `Darkly.pdf` — proof non-image
files sail through.)

## Fix

- **Whitelist** allowed types by extension **and** verified content
  (magic bytes), e.g. only real `png`/`jpeg`/`webp`.
- Re-encode/normalize images server-side; strip metadata.
- Store uploads **outside the web root** (or on a separate, no-exec domain),
  rename to a random server-generated name, and serve with a fixed
  `Content-Type` and `Content-Disposition: attachment` where appropriate.
- Never let the upload directory execute scripts; cap file size.
