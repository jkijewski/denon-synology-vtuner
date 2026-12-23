# Proposal

## Why

Issue #4 and a second report in its comments: on DSM 7.4.1-90080 Update 1 and Update 2, opening vTuner Radio 1.0.1 shows "vTuner Radio couldn't confirm your DSM login" to a signed-in administrator. The details show:

- `login.cgi` has mode 0550 and owner 1:1, and the package user isn't in that group, so the package can't run it and gets no SynoToken (DSM's protection against requests from other sites).
- `authenticate.cgi` then runs without a token, and DSM refuses the session: exit 7, no output.

Build 0.1.0-0007 dropped the undocumented `join-groupname: "system"` privilege, which is what let the package run `login.cgi`. The server already accepts a SynoToken sent with the request, but the admin page never sends one. 1.0.2 has the same code.

## What Changes

- The admin page fetches the SynoToken itself, from `/webman/login.cgi` with the browser's DSM login, and sends it as `X-SYNO-TOKEN` with every API call. The CGI no longer needs to run `login.cgi`, and the check works with DSM's protection on.
- The page's own files (`index.html`, `app.js`, `style.css`) are served without a DSM login, because the page has to load before it can fetch the token. They hold nothing private. Every API call still needs a DSM administrator's login.
- A refused API call answers with JSON, and the page shows the message and the details to report, instead of an empty editor.
- Export is fetched by the page and saved as a file, so it carries the token in a header, not in the URL.
- The CGI still tries `login.cgi` when the request carries no token, so nothing changes where it works today.
- Not in scope: adding the `system` group back. It isn't documented for third-party packages and gives far more access than the check needs.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `station-admin-ui`: how the DSM login is checked, what loads without a login, and how a refusal is shown.

## Impact

- `internal/dsmauth` (page files without a login, JSON refusals for API calls), `internal/admin/ui` (`app.js`, `index.html`, `style.css`).
- Docs: `docs/install-synology-package.md` (troubleshooting), `CHANGELOG.md`.
- No change to the stored data, the package privileges or the DSM app URL.
