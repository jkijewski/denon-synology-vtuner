# Design

## Context

The admin UI is a DSM URL app at `/webman/3rdparty/vtunerradio/index.cgi/`. DSM runs `index.cgi` as the package user for every request, page files included. `vtunerd cgi` checks the DSM login with DSM's own CGIs, then forwards the request to the server with the shared admin token.

DSM documents `authenticate.cgi` for third-party apps. With DSM's protection against requests from other sites turned on (the default), it needs the session's SynoToken in `QUERY_STRING`. The package got that token by running `login.cgi`, which recent DSM updates allow only for the `system` group (owner 1:1, mode 0550).

## Decisions

**The browser fetches the token.** A same-origin `fetch('/webman/login.cgi?enable_syno_token=yes')` returns the session's token as JSON, the same answer the CGI used to parse. `app.js` caches it, sends it as `X-SYNO-TOKEN` on every API call, and fetches it again after a 401, in case the DSM session changed. DSM passes the header to the CGI as `HTTP_X_SYNO_TOKEN`, which `requestToken` already reads. This is how DSM's own pages send the token, and a page on another site can't read it.

**The page's files load without a login.** `<link>` and `<script>` requests can't carry a header, so `/`, `/index.html`, `/app.js` and `/style.css` (exact `PATH_INFO`, GET or HEAD) are forwarded without the login check. They are the open-source page and hold no data. The redirect from `index.cgi` to `index.cgi/` also needs no login. Everything else, including any other path or method, is checked as before.

Alternatives considered:
- Add the `system` group back: undocumented and far broader than needed, and Package Center review is against it.
- A static launcher page outside the CGI: DSM's web server would serve it without the content security policy, and the page's API calls would still need the token.
- Put the token in a cookie or in URLs: a cookie goes with requests from other sites, and URLs end up in logs and history.

**Refusals the page can show.** For `PATH_INFO` under `/api/`, a refusal is JSON `{"error", "refused": true, "details": [...]}`, with the same details as the HTML page. The details still never hold a cookie, a token or DSM's output. The page shows them in a box and hides the editor.

**Fallback kept.** Without a token in the request, the CGI still runs `login.cgi`, and then `authenticate.cgi` with or without a token, so older pages and NASes where it works behave as before.

## Risks

- `login.cgi`'s browser answer is not documented. If DSM stops returning the token there, the page sends no header and the check falls back to today's behaviour, so it fails no worse than now. The details then show `login.cgi run: permission denied` without `SynoToken: from the request`.
- Reaching DSM through a reverse proxy under a sub-path would break the absolute `/webman/login.cgi` URL. DSM's URL apps already assume DSM is at the root.
