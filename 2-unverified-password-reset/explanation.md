# Unverified Password Reset — Predictable Token → Account Takeover

**Flag:** `FLAG{r3s3t_t0k3n_w4s_just_md5_lol}`

The "Forgot your password?" flow is broken two ways at once:

1. It **never verifies you own the email** — the reset token is handed straight
   back to the requester instead of being emailed to the owner.
2. The token isn't even random — it's just **`md5(email)`**. So you don't need to
   intercept anything: you can **compute** any account's reset token offline and
   set a new password for them.

Result: full **account takeover** of any resettable account. The flag is the
victim's **account recovery code**, shown on their settings page once you're in.

Here is how I found it, step by step.

---

### 1. Request a reset for a target email

Emails are public on every profile. I go to `/reset-password` and submit a
victim's address — here `benjamin@student.42.tech`.

![Reset request](Resources/Screenshot-1.jpg)

### 2. The token comes straight back — and it's `md5(email)`

Instead of emailing a link, the app redirects me to the *"Enter your new
password"* form with the token already in the URL:

```
/reset-password?email=...&token=<token>
```

Comparing it to `md5(<email>)` shows they're identical — the token is fully
predictable:

```bash
TOKEN=$(printf '%s' "benjamin@student.42.tech" | md5sum | awk '{print $1}')
curl -s "$BASE/reset-password/confirm" \
     --data-urlencode "email=benjamin@student.42.tech" \
     --data-urlencode "token=$TOKEN" \
     --data-urlencode "new_password=qwerty"
```

![New-password form served directly](Resources/Screenshot-2.jpg)

### 3. Log in as the victim → read the flag

With the password I just set, I sign in as `benjamin` and open **Profile
settings**. His **Account recovery code** is sitting right there:

```
FLAG{r3s3t_t0k3n_w4s_just_md5_lol}
```

![Benjamin's settings expose the flag](Resources/Screenshot-3.jpg)

See `exploit.sh` for the one-shot version (compute token → reset → log in →
print the flag).

---

## Why it's bad

A reset token must be **unpredictable** and delivered **only** to the account's
verified email. Here it's `md5(email)` and returned to the requester, so anyone
who knows a target's email (all public) can take over the account with no
interaction from the victim.

## Fix

- Generate tokens from a **CSPRNG**, store them hashed, make them single-use and
  short-lived. Never derive a token from the email (or any guessable value).
- **Email** the reset link to the verified address; never return it in the
  response.
- Don't expose user emails publicly; rate-limit reset requests and notify the
  owner on reset.
- Don't display long-lived secrets (recovery codes) in plaintext in the UI.
