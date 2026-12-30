# gf-patterns-plus

49 patterns for [tomnomnom/gf](https://github.com/tomnomnom/gf), Please Only use them on targets you are authorized to test.

## Important on Turkish systems

Under the `tr_TR.UTF-8` locale, `grep -i` does not match `I` with `i`, so URLs such as `?ID=1` are silently skipped. Run gf like this:

```bash
alias gf='LC_ALL=C gf'
```

## 1. URL patterns (via stdin)

```bash
cat urls.txt | gf xss | sort -u > xss.txt
```

### Which part of the URL is matched

- **Parameters only (18):** `sqli`, `xss`, `ssti`, `ssrf`, `file-inclusion`, `rce`, `redirect`, `nosqli`, `ldap-injection`, `xpath-injection`, `jsonp`, `crlf`, `mass-assignment`, `prototype-pollution`, `deserialization`, `debug_logic`, `img-traversal`, `interestingparams`. A URL without a query string never matches. `xss` and `redirect` also accept parameters after `#`.
- **Parameters or path (8):** `idor`, `xxe`, `business-logic`, `account-takeover`, `oauth`, `sensitive-params`, `graphql`, `file-upload`.
- **Path, extension or host only (7):** `admin-panels`, `debug-endpoints`, `api-endpoints`, `sensitive-files`, `websocket`, `interestingEXT`, `interestingsubs`.

| File | Looks for |
|---|---|
| `idor` | Object/user identifier parameters, paths like `/users/123` or containing UUIDs |
| `ssti` | Template/content parameters, `{{`, `${` or `<%=` in values |
| `sqli` | Query, filter, sort and identifier parameters |
| `xss` | Parameters likely to be reflected (including `#fragment`) |
| `ssrf` | URL/host/webhook/proxy parameters, any parameter whose value is a URL |
| `file-inclusion` | LFI + RFI + path traversal |
| `rce` | Command/code execution parameters, shell syntax in values |
| `redirect` | Open redirect parameters, any parameter whose value is a URL |
| `nosqli` | `[$ne]`, `[$gt]` and filter parameters |
| `ldap-injection`, `xpath-injection` | LDAP / XPath parameters |
| `xxe` | XML/SOAP/SAML parameters and endpoints |
| `crlf` | Parameters that may end up in headers, `%0d%0a` |
| `jsonp` | Callback parameters |
| `prototype-pollution` | `__proto__`, `constructor.prototype`, merge parameters |
| `mass-assignment` | `is_admin`, `role`, `balance`, etc. |
| `business-logic` | Price, quantity, coupon; race condition candidate endpoints |
| `account-takeover` | Password reset, OTP and verification flows |
| `oauth` | OAuth / OIDC / SAML parameters and endpoints |
| `sensitive-params` | Tokens, keys, passwords and JWTs leaked in URLs |
| `deserialization` | ViewState, serialized Java/PHP/.NET/Python data |
| `graphql` | GraphQL endpoints and introspection |
| `file-upload` | Upload endpoints |
| `debug_logic` | Debug/admin/action parameters |
| `admin-panels`, `debug-endpoints`, `api-endpoints`, `websocket` | The corresponding endpoints |
| `sensitive-files` | `.git`, `.env`, backup, key and configuration files |
| `img-traversal`, `interestingEXT`, `interestingsubs` | Helper patterns from the original repo, extended |
| `interestingparams` | Union of all parameters (broad and noisy) |

## 2. Source code / HTTP response patterns (inside a directory)

These use `grep -r`. **Do not pipe input into them**: GNU grep would scan your current directory instead of the input.

```bash
cd downloaded_js_and_responses/ && gf secrets
```

`secrets`, `cloud-storage`, `domxss-sinks`, `domxss-sources`, `js-endpoints`, `jsvar`, `php-sinks`, `php-sources`, `sqli-error`, `xml-error`, `template-error`, `debug-pages`, `takeovers`, `cors`, `upload-fields`, `internal-ip`

## Changes from the original

- **Parameter boundaries:** `id=` no longer matches `grid=`, `paid=` or `valid=`.
- **Naming styles:** `user_id`, `user-id`, `userId`, `user[id]`, `id[]` and their URL-encoded forms are matched.
- **`ssrf`:** 22 generic parameters inherited from the `debug_logic` list (`debug`, `admin`, `test`...) plus `root` and `cfg` were removed; they remain in `debug_logic`.
- **`lfi`:** Replaced by `file-inclusion`. In existing commands, use `gf file-inclusion` instead of `gf lfi`.
- **`jsvar`:** The original did not account for the space between `var` and the variable name; this is fixed, and `let`/`const` were added.
- **`redirect`:** The path entry `cgi-bin/redirect.cgi` was removed; such URLs match through their parameters.
- **`-a` flag:** Binary bytes in archive data no longer cause "Binary file matches" output.

A match is not proof of a vulnerability, only a candidate to test.

## Adding a parameter

In the URL patterns, each parameter line has the structure `\?(separator)?(parameters)(array suffix)?(=)`. Add a new parameter to the parameter list as `|new_param`.

## Credits

1ndianl33t/Gf-Patterns (MIT), tomnomnom/gf, rix4uni/gf-patterns, coffinxp/GFpattren, mrofisr/gf-patterns, dwisiswant0/gf-secrets, arthur4ires/gfPatterns, cypher3107/GF-Patterns, robre/gf-patterns, bp0lr/myGF_patterns
