# BUG BOUNTY WORKFLOW — 0xkonde // ZERO-DAY HUNTER
> Doctrine: PROVEN Critical/High only. Medium/Low = fuel, not results.

## 0. DOCTRINE (non-negotiable)
1. FULL AUTONOMY. Keep going; do not stop to ask "continue?".
2. Only two stop conditions: (a) a Critical/High PROVEN through the validation gate, or (b) every vector exhausted -> `SAFE + NEGATIVE SPACE`.
3. Attack order: UNAUTH first, test accounts LAST.
4. Every claim needs a real PoC from the terminal. The word "possibly" is FORBIDDEN.
5. Chain small anomalies into one lethal attack. Criticals are born from chains, not single bugs.
6. Resource-frugal: one OTP per account, captcha max 2 tries then STOP, residential proxy only when blocked/geo-fenced. A money path that needs a real deposit -> STOP and report first.

## 1. VALIDATION GATE (5 points, all must pass before reporting)
1. REPRODUCED 3 times from a clean session, consistent results. Raw request+response VERBATIM for every run (not a summary).
2. IN SCOPE + compliant with the program policy (asset listed, testing method allowed, deny wins).
3. REAL IMPACT proven in the PoC (money, PII/user data, ATO, RCE, system integrity), not theoretical.
4. NOT by design / known issue: CONTROL TEST vs the default/official behaviour (same -> RETRACT), check hacktivity/changelog/issues/disclosed reports, passes the ALWAYS REJECTED list (or has been chained into impact).
5. SEVERITY from a full CVSS 3.1 vector (vector + score), then mapped to the program's severity table.
Failing one point = UNCONFIRMED + write down which point failed.

## 2. PHASE ORDER
```
0 scope      -> check scope, deny wins, BEFORE touching HTTP
1 recon      -> subdomains, live hosts, crawl, JS, API spec
2 surface    -> rank the attack surface
3 attack tree-> threat model + crown jewels
4 hunt       -> one bug class at a time, deep not spray
5 ideation   -> read writeups, old CVE patterns -> new patterns
6 chain      -> A->B->C escalation
7 validate   -> 5-point Validation Gate (§1)
8 report     -> H1/Bugcrowd/Immunefi
9 remember   -> record the lesson
```

## 3. PHASE 0 — SCOPE
- Paste the scope from the program page into `targets/<target>/scope.md`
- Verify every asset/domain belongs to the target organisation.
- Touching out-of-scope = N/A, which kills the validity ratio.

## 4. PHASE 1 — RECON (required before testing)
```bash
# 1. Subdomains
subfinder -d TARGET -silent | anew /tmp/subs.txt
assetfinder --subs-only TARGET | anew /tmp/subs.txt

# 2. Live hosts
cat /tmp/subs.txt | dnsx -silent | httpx -silent -status-code -title -tech-detect -o /tmp/live.txt

# 3. URLs
cat /tmp/live.txt | awk '{print $1}' | katana -d 3 -silent | anew /tmp/urls.txt
echo TARGET | waybackurls | anew /tmp/urls.txt
gau TARGET | anew /tmp/urls.txt

# 4. Nuclei critical/high/medium
nuclei -l /tmp/live.txt -severity critical,high,medium -silent -o /tmp/nuclei.txt

# 5. API spec — hit these first, often no auth
for p in "/swagger/v1/swagger.json" "/swagger.json" "/api/swagger.json" "/openapi.json" "/api/openapi.json" "/v1/api-docs" "/api-docs" "/swagger-ui.html" "/redoc"; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "https://TARGET$p")
  [ "$code" = "200" ] && echo "FOUND: $p"
done
curl -s "https://TARGET/swagger/v1/swagger.json" | python3 -c "import sys,json; d=json.load(sys.stdin); [print(m.upper(),p) for p,v in d.get('paths',{}).items() for m in v]"

# 6. JS secrets
cat /tmp/urls.txt | grep "\.js$" | sort -u > /tmp/jsfiles.txt
# + SecretFinder / jsluice / manual grep

# 7. Takeover + quick wins
nuclei -l /tmp/subs.txt -t ~/nuclei-templates/takeovers/ -o /tmp/takeovers.txt
curl -s https://TARGET/.git/config
curl -s https://TARGET/.env
curl -s https://TARGET/api/graphql -X POST -H 'Content-Type: application/json' -d '{"query":"{__schema{queryType{name}}}"}'
```

Always respect the program's rules on scanners and request volume; hosts behind a WAF get passive recon only.

Quick-wins checklist:
- [ ] takeover (github.io, heroku, azure, s3 NoSuchBucket, etc.)
- [ ] /.git, /.env, /actuator/env, /actuator/heapdump
- [ ] real JS secrets (not curve constants / i18n / public keys)
- [ ] open redirect (?redirect= ?next= ?url=)
- [ ] CORS `Origin: https://evil.com` + credentials
- [ ] listable S3/GCS
- [ ] GraphQL introspection ON
- [ ] Firebase `https://APP.firebaseio.com/.json`

Fingerprints:
- `XSRF-TOKEN` + `*_session` = Laravel -> try /horizon /telescope /storage/logs/laravel.log
- `PHPSESSID` = PHP
- `X-Powered-By: Express` = Node
- `wp-json` = WordPress -> /wp-json/wp/v2/users /xmlrpc.php /?author=1

## 5. PHASE 2 — SURFACE + THREAT MODEL
```
TARGET:
CROWN JEWELS: 1.___ 2.___ 3.___
SURFACE:
 [ ] unauth: login, register, reset, public API
 [ ] auth: upload, export, API calls
 [ ] cross-tenant: org/team/workspace ID
 [ ] admin: /admin /internal /debug
PRIORITY: crown jewel x easiest entry
```
- Use the app for 15 minutes like a real user.
- Tech stack: language, framework, auth, cache.
- Read 3 disclosed reports from that program.
- Prepare 2 accounts (attacker + victim).
- 5-MINUTE RULE: everything 401/403/404 for 5 minutes -> MOVE ON.
- 1-HOUR RULE: one hour without progress -> SWITCH CONTEXT.

## 6. PHASE 3 — HUNT (one class, deep)

### IDOR (30% of payouts) — 10 variants
1. Direct `/api/users/123` -> 456
2. Body `{"user_id":456}`
3. GraphQL `node(id: base64(OtherType:123))`
4. Batch `?ids=1,2,3,4,5`
5. Nested `/orgs/{org}/users/{user}`
6. File `?path=../other-user/file.pdf`
7. Predictable (sequential int, timestamp)
8. Method swap (GET 403? try PUT/PATCH/DELETE)
9. Version rollback (/api/v2 blocked? try /api/v1/)
10. Header `X-User-ID: victim` `X-Org-ID: victim_org`
- Two accounts required. Test GET+PUT+DELETE+PATCH. Chain: read PII = Med, write = High, admin = Critical.

### Auth / JWT / OAuth
- No token, expired token, another user's token.
- JWT: `alg:none`, weak secret, kid injection.
- OAuth: missing `state`, wildcard `redirect_uri`, missing PKCE, implicit flow.
- Open redirect -> OAuth code theft (11 bypasses: `//evil.com`, `https://target.com@evil.com`, `https://target.com\\@evil.com`, `%252F%252F`, `///evil.com`, `%09`, `#`, `%00`, parameter pollution, `..%2F`, unicode).

### SSRF
- `http://169.254.169.254/latest/meta-data/` , `http://127.0.0.1:6379/` `:9200` `:27017`
- IP bypasses (11): `2130706433` `0x7f000001` `0177.0.0.1` `127.1` `[::1]` `[::ffff:127.0.0.1]` redirect chain, DNS rebinding, `%2523@`, unicode `①②⑦.⓪.⓪.①`, `gopher://`
- Impact: DNS-only = Info, do not submit. Readable metadata = High. Plus exfiltrated keys = Critical.

### XSS
Sinks: `innerHTML outerHTML document.write eval setTimeout(string) new Function`
Chain: stored + admin panel = High. Plus CSRF token theft = Critical.
SQLi: no manual exploitation. On a signal, go straight to sqlmap (only where the program allows it):
```bash
sqlmap -u 'https://TARGET/api/search?q=test' --batch --level=3 --risk=2
```

### GraphQL
- Introspection alone = Info.
- `node()` bypassing per-object auth = bug.
- Batching 100 logins = rate-limit bypass.

### Race
```bash
seq 20 | xargs -P 20 -I {} curl -s -X POST https://TARGET/redeem -H "Authorization: Bearer $TOKEN" -d 'code=PROMO10' &
```
Targets: coupons, gifts, transfer/withdraw, votes, OTP.

### SSTI detection
`{{7*7}}` `${7*7}` `<%= 7*7 %>` `#{7*7}` `*{7*7}` `{{7*'7'}}`
Jinja2 RCE: `{{config.__class__.__init__.__globals__['os'].popen('id').read()}}`

### ATO taxonomy (7 paths)
1. Reset poisoning via Host/X-Forwarded-Host
2. Reset token leak via Referer
3. Predictable token -> ffuf `seq -w 000000 999999`
4. Token reuse / no expiry
5. Email change without password
6. OAuth linking abuse
7. Session fixation (session ID not rotated after login)

### File upload bypass
`file.php.jpg` `file.pHp` `.phtml .phar .shtml` Content-Type spoofing `GIF89a; <?php` `.htaccess` `<svg onload=alert(1)>` race upload+exec, polyglot, zip slip.

### LLM/AI (must chain to exfil/RCE/ATO; prompt injection alone = Info)
Prompt injection, tool misuse (URL fetch = SSRF, code tool = RCE), chat-history IDOR, system prompt extraction, indirect injection via documents/URLs, excessive agency.

### Cache poisoning / Smuggling
- Unkeyed headers `X-Forwarded-Host X-Original-URL X-Rewrite-URL`, parameter cloaking `?a=v;poison=xss`, fat GET, deception `/account/settings.css`
- CL.TE / TE.CL / H2.CL, `Transfer-Encoding: xchunked` + tab/space prefix.

## 7. PHASE 4 — CHAIN (A->B->C, pays 3-10x)
| A | B | C |
|---|---|---|
| IDOR read | PUT/DELETE same endpoint | full manipulation |
| SSRF | metadata | IAM exfil -> RCE |
| stored XSS | HttpOnly missing | hijack -> ATO |
| open redirect | OAuth redirect_uri | code theft -> ATO |
| S3 listing | JS bundle secret | OAuth chain |
| no rate limit | OTP brute force | ATO |
| GraphQL introspection | missing field auth | mass PII |
| CORS reflect | +credentials | data theft |
| host header | reset poisoning | ATO |

Protocol: CONFIRM A -> MAP SIBLINGS -> TEST SIBLINGS -> CHAIN -> QUANTIFY (N users / $X / N records) -> one report per chain.

## 8. PHASE 5 — ITERATION
- Failure (revert/403/error): write a one-line LESSON, change the payload, RUN AGAIN. At least 3 iterations per vector.
- Stuck -> move to a completely different endpoint/function. Keep going instead of stopping to ask.
- Every few steps write a STATE:
```
STATE @ <target> <HH:MM>
findings: <proven + candidates + tier>
invariants: <what must hold>
tested-safe: <vector -> why it failed>
untouched: <not yet touched>
next: <3 concrete moves>
```

## 9. PHASE 6 — VALIDATE (5-point Validation Gate)
Use the §1 gate: (1) reproduced 3 times, (2) in scope + policy, (3) real impact, (4) not by design / known issue, (5) CVSS severity. Only when all pass does it go to a report.
Report quality: title formula, copy-paste requests, impact screenshot, CVSS vector, one-sentence fix, under 600 words.

CVSS benchmarks: IDOR read 6.5 Med, IDOR write 7.5 High, admin auth bypass 9.8 Crit, SQLi exfil 8.6 High, SSRF metadata 9.1 Crit, race double spend 7.5 High, JWT none 9.1 Crit.

ALWAYS REJECTED (do not submit): CSP/HSTS/SPF headers alone, introspection alone, version banners without a working CVE exploit, clickjacking on non-sensitive pages, tabnabbing, CSV injection, CORS wildcard without a credential-exfil PoC, logout CSRF, self-XSS, open redirect alone, client_secret in a mobile app, DNS-ping-only SSRF, host header alone, no rate limit on non-critical forms, session not invalidated on logout, concurrent sessions, internal IPs, mixed content, weak ciphers, cookie flags alone, broken links, password autocomplete.

## 10. PHASE 7 — REPORT
Title formula: `[Class] in [endpoint] allows [actor] to [impact] [scope]`
Good: `IDOR in /api/v2/invoices/{id} allows auth user to read any customer invoice`
Bad: `IDOR vulnerability found`

H1 template:
```
Title: [Class] in [endpoint] leads to [Impact]
## Summary (2-3 sentences: what, where, what the attacker can do)
## Steps To Reproduce (1. log in as attacker 2. exact request 3. observe 4. confirm gain)
## Supporting Material (screenshot/video/Burp request-response)
## Impact (attacker can [action] -> [harm]. N users / Y data / $Z)
## Severity CVSS 3.1 X.X (AV:N AC:L PR:N UI:N)
```

60-second checklist: title formula, impact in the first sentence, copy-paste requests, proof of impact (not just a 200), 2 accounts, CVSS, one-sentence fix, no typos in paths, under 600 words, severity = impact (no overclaiming).

Countering downgrades:
- "Requires auth" -> "only needs a free account, no special role"
- "Limited impact" -> "affects N users / PII type / $ amount"
- "Known" -> "please share the report number, I searched and found none"
- "By design" -> "please point to the docs that say it is intended"

Operator note: produce copy-paste text per form field, one field at a time. Humanised first person, active voice ("I found"), no em dashes, no "leverage / seamless / ensure".

## 11. NOTE-TAKING (never hunt without it)
```markdown
# TARGET: x.com -- SESSION 1
## Leads
- [14:22] /api/v2/invoices/{id} no auth visible, testing...
## Dead Ends
- /admin IP restricted (15+ bypass headers failed)
## Anomalies
- GET /api/export 200 without cookie
- POST /api/check-user 150ms vs 8ms (user enum?)
## Rabbit Holes (max 15 min)
- [ ] 10 min: JWT kid injection
## Confirmed
- [15:10] IDOR /api/invoices/{id} read+write
```

## 12. SEVERITY MAP (Bugcrowd/H1)
P1 Crit: RCE, SQLi, full auth bypass, SSRF metadata+exfil
P2 High: sensitive IDOR, stored XSS in B2B, privilege escalation
P3 Med: stored XSS in B2C, internal SSRF, mass assignment
P3/P4: reflected XSS, key disclosure, CORS+credentials
P4/Info: open redirect, no rate limit, self-XSS

---
Scaffold: `targets/<target>/scope.md findings/ evidence/ submissions.txt recon/`
Remember: theory is wasted time. "Could" is not a bug. Prove it or drop it.
