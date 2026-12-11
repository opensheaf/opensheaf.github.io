# A WordPress plugin for OpenSheaf

*Working paper, draft of 11 December 2026. Non-normative: ideas and
positions, not decisions. Many researchers, groups and small societies
already run a WordPress site. This paper asks what a WordPress plugin can do
for OpenSheaf: host an archive on the site, write it, present papers and
collections in the site's theme, and announce new versions. It sets out what
the specification and WordPress each impose, where keys and signing should
live (in the browser, and not in the origin of the site's administration), a
design that reuses the JavaScript tools instead of writing a third
implementation in PHP, phases, experiments, and the decisions taken on its
open questions.*

## 1. The question

An archive is a folder of plain files served over HTTP (section 3 of the
[specification](../opensheaf-specification-0.2.md)). Today an author keeps
one with `osheaf` and usually git, or, without either, with the
[archive template](https://github.com/opensheaf/archive-template) on GitHub
and the [Manager](https://manager.opensheaf.org/) in the browser (its
[README](https://github.com/opensheaf/manager#readme); the
[deployment paper](deployment.md), section 8, describes such a tool in
general). Both routes assume GitHub.

A researcher who already has a WordPress site has a web server, a domain,
an administration they know, and often a list of publications kept by hand.
A plugin could make that site an archive, with no command line, and with
GitHub needed at most for keeping keys (section 5.3). The question is what
such a plugin should do, what it must not do, and how much of it has to be
written anew.

## 2. Four roles

A plugin could take any of four roles, of very different cost:

| Role | What it does | Cost |
|---|---|---|
| **Host** | Serve an archive from the site, at a base URL such as `https://example.org/papers/` | small |
| **Write** | Deposit papers and new versions, give notices, withdraw, keep collections | large, unless existing code is reused |
| **Present** | Landing pages in the site's theme; blocks showing a paper or a collection from any archive | medium |
| **Announce** | A post for each new version, carried by the site's feeds and by the ActivityPub plugin | small |

Hosting and writing are what make the plugin worth having: the archive lives
on the site the author already keeps. Presenting and announcing are what
make it better than a static host. A fifth role, keeping mirrors of other
archives, is left for later (section 8).

## 3. What the specification asks of a host

From the specification (sections 3, 3.1, 4.4, 15.3, 15.4 and appendix A.3),
and, where marked, from the deployment paper:

- **Fixed paths under one base URL.** `opensheaf.json`, its pages, the
  storage root (`ocfl/`), the indexes and, under the website profile, the
  presentation files, each reached by an anonymous `GET` of
  `<base URL>/<path>`. The REST API of WordPress (`/wp-json/...`) does not
  give such paths; files on disk, or a handler of the plugin, do. The base
  URL is a location, not a name, and may change (section 3).
- **Bytes as stored.** The discovery document and its pages, the storage
  root and the indexes MUST be served byte for byte: no conversion of line
  endings or character sets, no compression that changes the bytes after
  decoding.
- **HTTPS** and **cross-origin reads** (`Access-Control-Allow-Origin: *`),
  both SHOULD; the design of section 5.2 needs HTTPS in any case, since
  WordPress accepts application passwords only over it.
- **Whole versions** (not in the specification; the deployment paper,
  section 3). A version appears only once all its files are served, in this
  order: contents, the version's inventory and its checksum, its signature
  files (in the object's witness folder, section 7.2), the object's
  inventory and its checksum, then pages and indexes, and the discovery
  document last. Files are removed (a takedown, a draft deleted) only once
  the new discovery document is in place.
- **Scripts kept apart** (section 15.3). The storage root SHOULD be served
  so that its files run no scripts in the origin of the presentation files:
  from another origin, or with `Content-Security-Policy: sandbox`. A host
  that sets no headers and serves one origin can do neither; its
  presentation files SHOULD then keep no state (cookies, logins, stored
  data). A WordPress origin holds logins, so that fallback is closed to it
  (section 4.4).
- **No secrets in the archive** (section 15.4): no private key, and no
  token, in any file the archive holds.
- **Landing pages** (appendix A.3), when the archive declares the website
  profile: one page for each line of an owner the archive hosts that has a
  signed version, at an address built from its name, which never changes,
  and which versions with a DOI record as `url` (section 4.4), with
  Signposting, a
  schema.org JSON-LD record and the `citation_*` tags read by Google
  Scholar; presentation files are generated from the storage root, never
  edited by hand, and regenerated after every change; the archive's Atom
  feed of new versions is named by `feed` in the discovery document
  (section 3.1).

## 4. What WordPress imposes

### 4.1 Not the Media Library

The Media Library cannot hold an archive. It renames uploads:
`sanitize_file_name` removes `%` and `=`, among other characters, and every
archive holds the OCFL markers `0=ocfl_1.1` and `0=ocfl_object_1.1`, while in
the hashed layout every object's folder name holds `%3a` (`sheaf%3a...`,
section 3.2). It also refuses `.json` by
default, puts files in dated folders, and makes `-scaled` copies of large
images. The plugin keeps the archive in a folder of its own, with the names
and bytes the tools give. Files already in the Media Library can still be
chosen at deposit: their bytes are copied into the new version.

A file named with `%` is requested with `%25` in its URL (`%253a`); some
firewalls of hosts refuse such double encoding, which the self-check tests
(section 6.6).

### 4.2 Rewriting plugins and CDNs

Software that rewrites or caches what the site serves is the risk:
optimisation plugins (WP Rocket, Autoptimize, Jetpack Boost, LiteSpeed
Cache), which buffer and rewrite output, and CDNs. On Cloudflare, Polish
recompresses images and strips their metadata (which changes the bytes of
figures in the storage root), Rocket Loader and e-mail obfuscation rewrite
HTML, and APO caches HTML at the edge, the static landing pages included,
and may serve old ones; a "Cache Everything" rule would also keep an old
`opensheaf.json`. The plugin excludes the archive's paths from them where
they offer a way, detects the common ones and warns, and checks its own
deployment (section 6.6).

### 4.3 Headers on Apache and on nginx

On Apache the plugin can set headers in an `.htaccess` file of the archive's
folder. Many managed WordPress hosts run nginx, which ignores `.htaccess`:
there the headers need the host's configuration, which an author of a
personal site rarely controls, or the files are served through PHP, which
sets its own headers.

### 4.4 Scripts among the files of objects

This is the main security question of hosting. The files of a paper's
sources can have any name: a file `run.php`, `index.html` or `.htaccess` in
a deposit is legitimate content, never to be refused. In a folder of the
web root, Apache may run `run.php` as code (an arbitrary file write become
remote code execution, on the most attacked CMS there is), obey the
`.htaccess`, and serve `index.html` as a page of the site's origin. On a
WordPress site, which holds logins and administration cookies in that
origin, such a page could act as the logged-in administrator.

Turning execution off is fragile: `php_flag engine off` works only with
`mod_php`, while most hosts run PHP-FPM, and nginx follows only its own
configuration. Three designs follow:

1. **In the web root**, with execution and `.htaccess` turned off by the
   host's configuration, and the headers of section 3 set there: fast, but
   right only where the plugin can check all of it.
2. **Outside the web root**, served through a handler of the plugin. It is
   hooked early (on `parse_request`, before WordPress's canonical redirects
   on `template_redirect` can add a slash or move the request), discards
   every output buffer, and streams the stored bytes with
   `Content-Security-Policy: sandbox`, `X-Content-Type-Options: nosniff`,
   `Access-Control-Allow-Origin: *`, and a content type from a fixed table
   by extension (`application/json` for `.json`, `text/plain` for
   `.sha512`, `application/octet-stream` for anything unknown), never
   sniffed; it runs and interprets nothing. It works wherever requests for
   files that are not on disk reach WordPress. Many nginx configurations,
   the one in WordPress's own documentation included, answer some requests
   themselves (static extensions such as `.png` or `.js` with no fallback to
   WordPress, dotfiles refused, `.php` given to PHP-FPM whether the file
   exists or not): there files of the archive with those names never reach
   the handler, and the configuration needs a change, which the self-check
   detects. On Apache, requests reach WordPress only with permalinks other
   than plain, since WordPress writes no rewrite rules otherwise, and
   Apache's default configuration refuses names starting with `.ht` before
   any rewrite. Hosts that confine PHP with `open_basedir` may forbid a
   folder outside the web root.
3. **On a subdomain** (`papers.example.org`), the whole archive, since
   `storageRoot` is a relative path below the archive (section 3.1).
   WordPress's cookies are bound to their host by default, so the logins
   are out of reach; but the storage root then shares its origin with the
   archive's own presentation files, which must keep no state, or the
   storage root still needs `sandbox` (section 15.3). Landing pages rendered
   by WordPress (section 7.1) are not possible there.

The second is the default proposed here, the first an option where the
self-check confirms that it is safe, and the third a choice for those who
can create a subdomain.

Outside the web root is not always where it seems: on shared hosting a
second domain often lives inside the main site's folder
(`public_html/addon.example/`), so that a folder next to WordPress's is in
the main site's web root. The plugin therefore has no default data folder
(the administrator chooses one, which the plugin looks for over HTTP at
the addresses where the site would serve it), and stores every file under
a name that never runs: on the disk, each segment of a path has its dots
written `~2e` and its tildes `~7e`, so that `run.php` is `run~2ephp` and
`.htaccess` is `~2ehtaccess`, with no extension for a server to act on.
The encoding is reversible and needs no index; a file on the disk under
another name is not part of the archive (decided in
[#83](https://github.com/opensheaf/opensheaf.github.io/issues/83)).

The same holds for the presentation files. The templates of the tools give
landing pages inline scripts, and load MathJax from a CDN; served in the
site's origin, those scripts would run beside the administrator's cookies,
so that whoever controls a template, the CDN or the writing of the archive
could act as the administrator. The handler serves the presentation files
with `Content-Security-Policy: sandbox allow-scripts`, without
`allow-same-origin`: their scripts run, in an origin of their own, cut off
from the site's cookies and storage.

### 4.5 The handler as an HTTP server

Serving through PHP, the handler takes on what a web server does for static
files:

- `HEAD`, and `Range` requests, which browsers' PDF viewers use on large
  files.
- `ETag` or `Last-Modified`, and `Cache-Control`: long and `immutable` for
  files inside the version folders of sealed objects, never for drafts,
  which may be rewritten or deleted (section 10.1); short for
  `opensheaf.json`, the objects' root inventories and the presentation
  files (the deployment paper, section 3, "Caches"). A takedown (section
  13.2) deletes files that caches and CDNs may still hold, and is followed
  by a purge where the CDN offers one.
- The Signposting `Link` headers that appendix A.3 asks for "where the host
  allows", which a static host often cannot send and the handler can.

### 4.6 Files and the file system

- **Names.** Logical paths follow section 4.1, stored under the names of
  section 4.4. The host's file system should accept every character a
  name may hold; Windows hosts forbid `: * ? " < > |` and fold case, and
  macOS folds case by default. Where the file system folds case or
  Unicode normalisation, the plugin keeps names apart itself: a name of an
  operation that the disk holds under another is refused, and a file is
  served under its own name only. Such a host is accepted (decided in
  [#83](https://github.com/opensheaf/opensheaf.github.io/issues/83)): an
  archive copied from it to one that does not fold case is the same; one
  copied the other way may not fit, which the copy reports.
- **Writing.** `WP_Filesystem` writes through FTP or SSH on hosts where
  PHP's files belong to another user; it then needs credentials that a
  request cannot ask for. The plugin requires direct access to the file
  system. Even then `WP_Filesystem::move` deletes the destination before
  renaming onto it, which leaves a moment with no `opensheaf.json`; the
  plugin calls PHP's `rename()` itself, and explains why to the reviewers
  of the plugin directory, whose checks warn about it.
- **Uploads.** Shared hosting often caps a request at 2 to 64 MB
  (`upload_max_filesize`, `post_max_size`); the sources of a paper can be
  larger. Uploads are sent in chunks and put together on the server.
- **Time.** PHP requests are cut after 30 to 120 seconds; a deposit is
  written in several requests, the last one making it public.

### 4.7 Hosting

- **WordPress.com** allows plugins on its paid plans only, and its server's
  configuration is not the site's; self-hosted WordPress has neither limit.
- **Multisite.** Not supported until groups and institutions come
  (decision 1): the plugin refuses to be activated on a network. Users,
  and so their application passwords, are shared by all the sites of a
  network, and a password made for the Manager on one site would be
  confined nowhere on the sites where the plugin is not active (decided in
  [#83](https://github.com/opensheaf/opensheaf.github.io/issues/83)).
- **Backups and moves.** The archive is a folder: whatever backs up the
  site's files backs it up, and a move of the site moves it. Its base URL
  may change (section 3), but the landing page addresses, which never
  change (appendix A.3) and which versions with a DOI record as `url`
  (section 4.4), do not: a site
  moving to another domain leaves them broken unless the old domain
  redirects to the new one.

## 5. Where the keys are, and who signs

### 5.1 On the server, or in the browser

Each version is signed with `threshold` distinct current keys of its owner
(section 7.1). Where those keys live decides the design.

| | Signing in PHP, on the server | Signing in the browser, as the Manager does |
|---|---|---|
| Cryptography | Where PHP has ext/sodium (bundled since 7.2): Ed25519 and Argon2id, with SHA-512 from `hash()`; WordPress's fallback, sodium_compat, gives Ed25519 but not Argon2id | Available: opensheaf-js does all of it |
| The owner's current keys | On a WordPress server; a compromised site has them, and the owner must expose them in a new version of its key log, signed by its rotation keys, or end (section 6.3) | Never on the server |
| What has to be written | A third implementation of the format: inventories, the exact bytes of every JSON file, key logs, signatures, collections, branches, landing pages, verification | A storage backend for opensheaf-js, beside the GitHub and disk storages it has |
| Agreement with `osheaf` | To be established and kept, test by test | Already tested: opensheaf-js is compared with opensheaf-py file for file |

The JavaScript port needed several audits before it agreed with
opensheaf-py on every finding; a PHP port would start that work again and
keep it going with every change of the draft. Signing in the browser avoids
it, and keeps the private keys off a server that is attacked daily. This
paper proposes it: the PHP side of the plugin signs nothing and computes
nothing of the format; it stores files, applies them in the order it is
given, and serves them with the headers it is given (section 6.2).

A site whose author wants unattended operations (a collection updated every
night) would need keys on the server. The plugin will not offer it
(section 10): no private key is ever kept on the server, for any owner.

### 5.2 Which origin the signing page runs in

Signing in the browser keeps the keys off the server, not out of the site's
reach. A page in the site's administration (`wp-admin`) runs in the origin
of the site, beside the scripts of every plugin and theme loaded there and
any flaw in them; a key that cannot be exported can still be used to sign by
any script of that origin; and the page's own code comes from the server,
so a compromised site can serve a page that takes the keys at the next
unlock. This is why the Manager has an origin of its own
(`manager.opensheaf.org`): only that origin receives tokens from the
sign-in service and may open the passkey's popup.

Two ways follow:

- **The Manager, on its own origin, writing to the site.** The plugin's
  storage routes (section 6.2) answer cross-origin requests from the
  Manager's origin, authenticated with a WordPress application password
  (core since 5.6). The keys are unlocked in the Manager, as today, and
  the plugin ships no writer of the format.
- **A page in `wp-admin`.** The plugin ships the Manager's code. The page
  loads no other script (a strict `Content-Security-Policy` of its own) and
  refuses every frame, same origin included (`frame-ancestors 'none'`;
  WordPress itself sends only `SAMEORIGIN`). It stays exposed to a
  compromised server, and needs routes to the keys of its own (below).

This paper proposes the first: it keeps the keys in the Manager's origin,
and leaves the plugin small. It gives the Manager a new secret, and the
password needs care:

- **It is not scoped.** An application password carries every capability
  of its user, on every REST route and over XML-RPC. It belongs to a user
  made for the Manager, whose role has only `opensheaf_manage`, and the
  plugin accepts application passwords only on its own routes (checking
  `rest_get_authenticated_app_password()` in `rest_authentication_errors`).
  Even so it can write the archive, its presentation files included, which
  is why those are sandboxed (section 4.4). The Manager writes as that
  user only, never as an administrator (decided in
  [#83](https://github.com/opensheaf/opensheaf.github.io/issues/83)): the
  approval page refuses the Manager's `app_id` to any other user, and
  refuses a request whose answer goes back to the Manager's origin without
  the Manager's `app_id` (a Manager taken over asking an administrator for
  a password that works everywhere); a password for the Manager made by
  another user, through the REST API or a form posted to the approval
  page (which makes the password before it checks the request), is revoked
  when made, and refused everywhere. Deactivating or removing the plugin
  revokes the Manager's passwords, which nothing would confine any more.
- **CORS protects nothing here.** WordPress already answers every REST
  route for any origin, with credentials; the plugin answers its routes for
  the Manager's origin, but the password, not CORS, is what protects them,
  since it works from any client outside a browser.
- **Getting it.** The Manager asks for it through WordPress's own flow
  (`wp-admin/authorize-application.php`), which returns the user's login
  and the password in the query string of its `success_url`. That query
  string would travel to the Manager's host in the request for the page,
  where the host's logs may keep it (GitHub Pages and its CDN, for
  `manager.opensheaf.org`). So the `success_url` is the plugin's route
  `opensheaf/v1/connect` on the site itself, with the Manager's address as
  `to`: it answers with a redirect to the Manager carrying the login and
  the password in the fragment, which a browser never sends to a server.
  Only the site's own log sees them, that of the site that made them. The
  route redirects only to the Manager's origins, lest it carry passwords
  anywhere else, and with `Referrer-Policy: no-referrer`; the approval page
  refuses a request from the Manager whose `success_url` does not go
  through it, and the Manager refuses a password found in its query
  string. The Manager takes the answer out of its address at once, and
  accepts it only for the site the tab asked to connect. (Other options
  weighed: replacing the password as soon as it arrives, which a logged
  one would then not outlive; a service worker answering from its cache,
  which a first visit or a hard reload bypasses; the password copied by
  hand.)
- **Keeping it.** As the GitHub token now: in the tab's `sessionStorage`
  at most, never in the browser's lasting storage, and forgotten at
  sign-out, when the Manager also revokes it
  (`DELETE /wp/v2/users/me/application-passwords/<uuid>`), so that
  passwords do not pile up; application passwords never expire.
- **Where it fails.** Application passwords need HTTPS; some security
  plugins, Wordfence among them, turn them off by default; and some
  PHP-FPM or CGI hosts drop the `Authorization` header. The self-check
  tests the last (section 6.6).

A compromised Manager origin could then also write the site's archive, as
it can already sign for the owners whose keys are unlocked in it; the
role and the sandbox keep it from the rest of the site.

### 5.3 How the keys are reached

The Manager's routes to the keys do not reach a page on another origin as
they stand. Its key wallets are private GitHub repositories, read with a
token that the sign-in service gives only to the origins on its list; the
passkey popup of `unlock.opensheaf.org` answers `manager.opensheaf.org`
only (`POPUP_OPENERS` of `opensheaf/unlock`). A page elsewhere reaches a
wallet only if the person gives it a personal access token that can read
the wallet, and the passphrase of the keys. With the first way of section
5.2 nothing changes. With the second, the plugin needs a wallet stored
elsewhere (a file the person keeps, or the site itself, encrypted) and an
unlock of its own, or an unlock that accepts any opener, which would change
its security model. Either way, a wallet that needs no GitHub is what makes
the plugin free of GitHub entirely. Both kinds of wallet are to be offered,
the person choosing (section 10); the Manager remains the only page that
unlocks keys.

## 6. A design

### 6.1 Overview

- **The writer** is the Manager, extended with a storage backend for
  WordPress: each operation is carried out in the page, as now (read the
  archive, carry the operation out in memory, sign with the owner's current
  keys, write the result).
- **`WordPressStorage`** in opensheaf-js, beside `GitHubStorage` and the
  disk storage: list files, read a file, write one operation as a whole.
- **The plugin** (PHP): the storage routes, the handler that serves the
  archive (section 4.4), the self-check, and the integration with
  WordPress (blocks, announcements).

### 6.2 The storage routes

- `GET` the list of files with their sizes and a revision of the archive
  (a counter, or a digest of the list), and `GET` a file's bytes.
- `POST` an operation: the files to add or replace, the files to remove,
  the order in which to apply them (computed by `WordPressStorage`, as
  section 3 gives it), the headers to send with given files (the
  Signposting `Link` headers of landing pages, the caching of version
  folders), and the revision it was computed on. Large files arrive first
  through a chunked upload route and are referred to by the operation.
- Every route requires a capability of its own (`opensheaf_manage`), and
  either an application password (from the Manager) or WordPress's REST
  nonce (from `wp-admin`). Paths are checked as sections 4.1 and 15.2 ask
  of untrusted input: relative, inside the archive, no empty, `.` or `..`
  segment, no `\`, in NFC, no link followed.

### 6.3 Writing a version whole

The plugin writes the files of an operation into a staging folder beside
the archive, on the same file system so that a rename is atomic. It takes a
lock, checks that the revision has not moved (otherwise it refuses, and the
page carries the operation out again on the new state, as the Manager does
when a branch has moved), and moves the files into place in the order the
operation gives (section 3), a new version folder by one rename of the
folder; files to remove go last. The object's inventory and its checksum
file are two renames, so a reader may see them disagree for an instant; it
reads again, as after any change of a remote copy.

The staging folder keeps a journal of the operation: what is staged, what
has been moved. If PHP is stopped half-way (its time limit, a crash), the
next request, or the expiry of the lock, finishes the moves from the
journal before anything else, so that the archive is never left with a
version folder its inventory does not list, or a version without its
signature files. The lock is released at the end.

### 6.4 Keys

As in the Manager (section 5): the owner's current keys come from the
person's key wallet, or are opened by a passkey, and are kept in the page's
memory only. The site's server never receives them. The setup of an owner
(its rotation keys exported and printed) happens in the page too.

### 6.5 Verification

The verifier of opensheaf-js runs in the page over the same storage, and
reports as `osheaf verify` does. Shared hosting cannot run `osheaf`; a
public archive can also be verified from outside, by `osheaf verify` on a
downloaded copy, or by a scheduled workflow elsewhere.

### 6.6 The self-check

A page of the administration fetches files of the archive back from its
public URL, as an anonymous reader would (with `credentials: 'omit'`, since
caching plugins and CDNs pass logged-in requests by), and compares bytes
and headers: byte for byte; `Content-Security-Policy: sandbox` and
`nosniff` on the storage root, and `sandbox allow-scripts` on the
presentation files; cross-origin reads; test files named `x.php`, `x.png`,
`x.js`, `.x` and `.htx` served as their bytes, nothing run; a name with `%`
reached as `%25`; `Range`, `HEAD` and the caching headers; names differing
only in case kept apart; and an `Authorization` header reaching PHP. It
names any plugin, CDN or server rule that changed something.

## 7. Presenting and announcing

### 7.1 Landing pages

Two ways to give the landing pages of appendix A.3:

- **Static pages written into the archive**, by the operation itself from
  the archive's templates, as the tools write them now. They are verified
  as they are; a template drawn from the active theme makes them look like
  the site.
- **Pages rendered by WordPress**, from the storage root, as a custom post
  type in the site's theme, with the Signposting links, the JSON-LD record
  and the `citation_*` tags added in `wp_head`. They look like the rest of
  the site, but they are a second writer of landing pages, which must give
  the same canonical `sheaf:` URIs and the same addresses forever (a change
  of the site's permalinks must not move them); the verifier sees them
  only over HTTP; and posts kept in the site's database, which its editors
  can change, sit badly with presentation files "never edited by hand".

Static pages come first. Whether pages rendered by a CMS from the storage
root are presentation files in the sense of appendix A.3 is a question for
the specification, open in issue
[#81](https://github.com/opensheaf/opensheaf.github.io/issues/81).

### 7.2 Blocks

- **Paper**: a `sheaf:` URI resolved and verified in the reader's browser,
  showing the title, the authors, the version pinned, its status, and links
  to its files in its archive (never including them, section 15.3).
- **Collection**: a reading list or a journal issue, member by member.

Blocks are presentation in the site's origin, showing what other archives
hold: titles and abstracts are shown as text, never as HTML, and
mathematics with a renderer that runs no scripts of the archive's (section
15.2). They read other archives from the browser, and so need those
archives to allow cross-origin reads, which section 3 recommends. They ship
the reader of opensheaf-js (resolution and verification), not its writer.

### 7.3 Announcements

The archive's Atom feed of new versions (`feed`, section 3.1, appendix A.3)
is part of the archive, written with its presentation files; the plugin
links it from the site. Optionally, each new version also becomes a post,
with its title, its version, its `sheaf:` URI and a link to its landing
page, made by the Manager through WordPress's own route for posts, which
the site's RSS feed and, with the ActivityPub plugin, the fediverse
carry. This is the announcement of new versions that the
[Matrix paper](matrix.md) (section 6.1) discusses for another channel.

## 8. Later: mirrors

A scheduled task could keep copies of other archives, where their rights
allow it (section 11.2), and so make the site a place of preservation for
the works its author relies on (section 11.1). A mirror copies up to the
latest signed version, so it verifies signatures against key logs, and it
records forks of key logs (section 6.3). In PHP that is part of a third
implementation, even though it signs nothing; a mirror kept by the browser
tools, or by `osheaf` elsewhere, avoids it.

## 9. Experiments

1. **Hosts.** Serve a small archive from a WordPress site on Apache with
   `mod_php`, Apache with PHP-FPM, nginx with the configuration of
   WordPress's documentation, a managed WordPress host and WordPress.com,
   in the designs of section 4.4; check it with the self-check and with
   `osheaf verify` on a copy downloaded over HTTP.
2. **Rewriting.** The same with WP Rocket, Autoptimize, Jetpack Boost,
   LiteSpeed Cache and Cloudflare (Polish, Rocket Loader, APO) in front:
   which change bytes, and which can be told to leave the archive alone.
3. **Execution.** A deposit holding `run.php`, `.htaccess`, `index.html`,
   `fig.png` and `.x`: none runs or takes effect, and each is served as its
   bytes, in each setting.
4. **Size and time.** A deposit of 200 MB on a host with a 16 MB limit and
   30 seconds per request.
5. **The storage backend.** `WordPressStorage` in opensheaf-js, tested as the
   other storages are, with the parity tests against opensheaf-py: the same
   operation on a WordPress archive and on a folder gives the same files.
6. **Concurrency.** Two pages depositing at once: one succeeds, the other
   carries its operation out again on the new state.
7. **PDFs under `sandbox`.** A PDF served with
   `Content-Security-Policy: sandbox` opened in Chrome, Firefox and Safari:
   some browsers have shown such PDFs blank, and appendix A.3 relies on the
   header.
8. **Encoding and file systems.** A name with `%253a` behind the host's
   firewall; a host where `WP_Filesystem` is not direct; a host that folds
   case.
9. **Application passwords.** The authorisation flow from the Manager,
   revocation at sign-out, a host that drops `Authorization`, and a site
   with Wordfence.
10. **Interrupted writes.** PHP stopped at each step of a move; the next
    request finishes the operation from the journal.
11. **Sandboxed landing pages.** The templates' scripts and MathJax under
    `sandbox allow-scripts`, in Chrome, Firefox and Safari.

## 10. Decisions

The open questions of the first drafts were decided on 10 December 2026.

1. **For whom.** Individual researchers first: one owner per site. Groups,
   journals and institutions (several owners, multisite, accepted copies)
   come later.
2. **Where the signing page runs.** In the Manager, on its own origin,
   writing to the site through the plugin's routes (section 5.2); not in
   `wp-admin`.
3. **Keys without GitHub.** Both kinds of wallet, the person choosing: a
   file the person keeps, or the site itself, encrypted. Keys are unlocked
   in the Manager only (section 5.3).
4. **Keys on the server.** Never, for any owner (section 5.1).
5. **Serving.** Through the plugin's handler by default; from the web root
   or a subdomain where the person can configure it (section 4.4).
6. **Landing pages.** Static pages written into the archive first (section
   7.1). Whether pages rendered by a CMS are presentation files in the sense
   of appendix A.3 is open in issue
   [#81](https://github.com/opensheaf/opensheaf.github.io/issues/81).
7. **Distribution.** On GitHub while the design settles; submitted to the
   WordPress plugin directory once it is stable, following its rules (a
   licence compatible with the GPL, the sources of bundled JavaScript, no
   code loaded from elsewhere, and the services it contacts documented and
   agreed to).
8. **Other CMSs.** WordPress first. The storage backend of opensheaf-js is
   kept generic, so that Drupal, Grav or Ghost can follow.

An encrypted wallet on the site (decision 3) leaves its ciphertext to anyone
who takes over the site, who can then try passphrases offline; the wallet's key
derivation and the passphrase are what protect it, and the Manager should
say so when the person chooses it.

## 11. Questions decided after the audits

Two audits of the plugin on 11 December 2026 found bugs, since fixed in
opensheaf/wordpress, and four questions of design, discussed in issue
[#83](https://github.com/opensheaf/opensheaf.github.io/issues/83) and
decided the same day. Each is stated as it was put, then decided:

1. **The default data folder.** The plugin makes `opensheaf-data` next to
   WordPress's folder, and refuses a data folder below WordPress's folder,
   its content folder or the document root. On shared hosting a second
   domain often lives inside the main site's folder
   (`public_html/addon.example/`): the data folder then lands in the main
   site's web root, where the web server serves it and may run a file of a
   deposit named `run.php`, or obey its `.htaccess`. The plugin writes a
   deny-all `.htaccess` and `web.config` there, which only some servers
   honour. Options: no default (the administrator chooses the folder, and
   the self-check fetches a test file over HTTP to see that it is not
   served); files stored under names that can never run (each segment
   encoded, the logical names kept in an index); or both. **Decided:
   both** (section 4.4). There is no default data folder; one chosen is
   looked for over HTTP; the names are encoded reversibly (dots `~2e`,
   tildes `~7e`), which needs no index.
2. **Multisite.** Section 4.7 says each site of a network has its own
   archive. The plugin has one default data folder for every site, and the
   data folder is a setting of each site, which a site's administrator can
   point at another site's archive. Options: the site's id in the default
   folder, and the setting kept to the network's super administrators; or
   multisite left out until groups and institutions come (decision 1). A
   second audit found a third side: application passwords belong to users,
   who are shared by the network, so a password made for the Manager on
   one site works on every site of the network where the plugin is not
   active, and is confined nowhere there. Deactivating the plugin now
   revokes the Manager's passwords; on a network, the options are to
   require the plugin network-activated, or to make the passwords on a
   site of their own (an app_id per site, refused on the others).
   **Decided: left out** until groups and institutions come (section 4.7):
   the plugin refuses to be activated on a network.
3. **File systems that fold case.** Section 4.6 says the plugin refuses
   such a host. The plugin now keeps names apart instead: a name that the
   disk holds under another is refused, and files are served under their
   own names only. Whether to refuse the host anyway (an archive copied
   from it to a host that does not fold case is the same; one copied the
   other way may not fit) is open. **Decided: such a host is accepted**,
   with names kept apart by the plugin (section 4.6).
4. **Administrators' passwords.** An application password is kept to the
   plugin's routes when its user's only role is *OpenSheaf Manager*, or
   when it was made for the Manager's `app_id`. The second depends on the
   page that asks for the password: a Manager that was taken over could
   ask an administrator for a password without that `app_id`, and get one
   that works everywhere. Options: refuse an authorisation request that
   comes back to a Manager's origin without the Manager's `app_id`; accept
   only the user made for the Manager, never an administrator; or both.
   **Decided: both** (section 5.2).
