# XXE — XML External Entity → SSRF on Agenda Import

**Flag:** `FLAG{d3fus3dxml_n3xt_spr1nt_pr0m1s3}`

The agenda importer parses uploaded XML with Python's **stdlib `xml.etree`**
(the deploy log brags *"disabled defusedxml temporarily"*), so **external
entities are enabled**. We upload XML that defines an entity pointing at the
server's own **`/internal/config`** — an endpoint *"restricted to localhost
only"*. Because the server itself is localhost, it happily fetches that URL and
**reflects the contents back** as the imported event title (XXE used as SSRF).

Here is how I found it, step by step.

---

### 1. The importer parses any XML, entities and all

`/agenda` has an "Import XML agenda" form (`POST /agenda/import`). The page even
says *"External entities are supported for advanced calendar integrations."*

![Agenda XML import form](Resources/Screenshot-1.jpg)

### 2. The payload (`Resources/xxe-payload.xml`)

Define an external entity that resolves to the localhost-only config endpoint and
place it where the output is echoed (the event title):

![XXE payload](Resources/Screenshot-2.jpg)

```xml
<!DOCTYPE agenda [ <!ENTITY xxe SYSTEM "http://localhost:4942/internal/config"> ]>
<agenda>
    <event>
        <title>&xxe;</title>
        <date>2042-01-15</date>
    </event>
</agenda>
```

### 3. Import it → the server leaks `/internal/config`

The importer resolves `&xxe;` server-side and shows the response as the imported
event's title:

![Imported event = leaked config](Resources/Screenshot-3.jpg)

```json
{"jwt_secret":"42network","pb_admin_email":"admin@42network.local",
 "pb_admin_password":"Darkly42Admin!","app_version":"1.0.0","campus":"wilcity",
 "darkly_flag":"FLAG{d3fus3dxml_n3xt_spr1nt_pr0m1s3}"}
```

![Zoom: exfiltrated secrets + flag](Resources/Screenshot-4.png)

Besides the flag, this leaks the **JWT secret** (`42network`, see vuln #4) and the
**PocketBase admin credentials** — a serious SSRF/secret-disclosure chain.

See `exploit.sh` (uploads `Resources/xxe-payload.xml`) for the one-shot version.

---

## Why it's bad

An XXE lets an attacker make the server read local files and reach internal-only
URLs (SSRF), then exfiltrate them through the parser's output. Here it bypasses
the "localhost only" control on `/internal/config` and dumps every secret the app
holds.

## Fix

- Parse XML with a hardened library: **`defusedxml`**, or disable DTDs/external
  entities and entity expansion in the parser.
- Don't echo parsed XML content back to the user.
- Treat uploads as untrusted; the "localhost only" allow-list is not a substitute
  for disabling external entities (the server itself is localhost).
- Keep secrets out of a URL-reachable `/internal/config`; use real secrets
  management and network isolation.
