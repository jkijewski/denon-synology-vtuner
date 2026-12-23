# Tasks

## 1. Login check

- [x] 1.1 Serve `/`, `/index.html`, `/app.js` and `/style.css` without the DSM login (GET and HEAD, exact paths), and the redirect to `index.cgi/`, and verify other paths and methods are refused with `go test ./internal/dsmauth`
- [x] 1.2 Answer refused API calls with JSON (`error`, `refused`, `details`), and verify that the details have no cookie or token with `go test ./internal/dsmauth`

## 2. Admin page

- [x] 2.1 Fetch the SynoToken from `/webman/login.cgi` in DSM, send it as `X-SYNO-TOKEN` on every API call, and fetch it again after a 401
- [x] 2.2 Show a refusal's message and details and hide the editor
- [x] 2.3 Fetch the export and save it as a file, so the token stays out of the URL
- [x] 2.4 Verify in a browser against a stand-in for DSM where `login.cgi` can't be run and `authenticate.cgi` needs the token: signed out shows the sign-in message, signed in loads, saves and exports; and verify the Docker `/admin/` page still works without DSM

## 3. Docs and release

- [x] 3.1 Update the troubleshooting row in the install guide and the changelog
- [ ] 3.2 Build the package, install it on the NAS, and verify the admin UI opens, saves and exports
- [ ] 3.3 Ask a reporter of issue #4 to test the build on DSM 7.4.1 Update 1 or 2
