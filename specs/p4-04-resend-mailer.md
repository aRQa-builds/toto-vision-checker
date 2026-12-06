# P4-04-R: sign-in mail through Resend instead of Cloudflare Email Service

## Output format (read first)
Reply with the complete file `lottery_checker/mailer.py`, line 1 to the last line, in ONE fenced block. Never `# ... existing code ...`, a placeholder or a partial hunk: every line you omit is deleted from disk. Copy every line you do not change byte for byte. Keep the last line `MAILER_END = True`.

## 0 - Why
Owner decision 2026-12-07 (option 1). Cloudflare Email Sending is Workers Paid only and the account is on Workers Free, so the Cloudflare route cannot work. Sign-in mail goes through Resend on the existing `noreply.zenqi.cc` domain (Resend Free allows one domain, so the sender must be on it).

## 1 - Scope
One file: `lottery_checker/mailer.py`. Touch `ENDPOINT`, the module docstring, and the body of `send_login_link` only. `MailError`, `_post`, `SUBJECT`, `BODY` and the `post=` / `env=` parameters stay as they are.

## 2 - Behaviour
- `ENDPOINT` is the plain string `"https://api.resend.com/emails"` (no `{account}`).
- Docstring says Resend, not Cloudflare.
- The only credential is env `RESEND_API_KEY`. `CLOUDFLARE_EMAIL_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` are no longer read and no longer count as configured.
- If `RESEND_API_KEY` is missing or empty: keep the existing `TOTO_DEV_LINKS == "1"` branch (log the link as a WARNING, never the email address, return), otherwise raise `MailError("sign-in mail is not configured")`.
- Default sender is `login@noreply.zenqi.cc`; env `TOTO_MAIL_FROM` still overrides it.
- JSON body: `from`, `to` as a **list** with the one address (`[email]`), `subject`, `text`.
- Headers: `Authorization: Bearer <key>`, `Content-Type: application/json`, and a non-empty `User-Agent` (use `"ZenQiTotoChecker/0.1 (+https://toto.zenqi.cc)"`). Resend rejects a request with no User-Agent (HTTP 403, code 1010) and Python's default is not safe to rely on.
- Error handling is unchanged: `OSError` -> `MailError(f"sign-in mail could not be sent ({type(e).__name__})")`; a non-2xx status -> `MailError(f"sign-in mail was refused (HTTP {status})")`. The key must never appear in an error message or log.

## 3 - Gate
`py -3 -m pytest tests/test_mailer.py -q` (four tests red now, all eight green after). Then the full suite `py -3 -m pytest -q` stays green (660).

## 4 - Not in this slice
`docs/web-api.md` switch-on text, PROJECT_BRAIN row 8 and the Grayskull env var are Lead and owner work after the gate is green.
