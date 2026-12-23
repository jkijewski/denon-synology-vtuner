# Spec Delta

## Purpose

Lets the admin UI confirm the DSM login on DSM versions that don't let packages run `login.cgi`.

## ADDED Requirements

### Requirement: DSM login checked with the browser's SynoToken
The admin page SHALL fetch the SynoToken of the browser's DSM session from DSM and SHALL send it with every admin API call. The DSM login check SHALL use a SynoToken sent with the request, and SHALL work when the package can't run DSM's `login.cgi`.

#### Scenario: login.cgi closed to the package
- **GIVEN** a DSM administrator is signed in, and DSM refuses to let the package run `login.cgi`
- **WHEN** the administrator opens vTuner Radio from the DSM main menu
- **THEN** the admin UI opens and shows the catalog

#### Scenario: Export carries the token
- **WHEN** the administrator exports a station list
- **THEN** the call sends the SynoToken in a header, not in the URL, and the file is saved

### Requirement: Page files load without a login
The page's own files (`index.html`, `app.js`, `style.css`) SHALL be served without a DSM login, by their exact paths and only for GET and HEAD. Every other request SHALL need a DSM administrator's login.

#### Scenario: Page files
- **WHEN** someone without a DSM session requests `app.js`
- **THEN** the file is served

#### Scenario: Anything else
- **WHEN** someone without a DSM session requests an API call, another path, or a page file with another method
- **THEN** the request is refused and doesn't reach the server

### Requirement: Refusals shown in the page
When the DSM login check refuses an API call, the answer SHALL be JSON with the message and the details of the check, and the page SHALL show both and hide the editor. The details SHALL NOT contain a cookie, a SynoToken or the output of a DSM CGI.

#### Scenario: Not signed in
- **WHEN** someone opens the admin UI without a DSM session
- **THEN** the page asks them to sign in to DSM and shows no editor
