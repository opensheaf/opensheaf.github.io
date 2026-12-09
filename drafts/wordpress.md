# A WordPress plugin for OpenSheaf

*Working paper, draft of 9 December 2026. Non-normative: ideas and
positions, not decisions. Many researchers, groups and small societies
already run a WordPress site. This paper asks what a WordPress plugin can do
for OpenSheaf: host an archive on the site, write it from the site's
administration, present papers and collections in the site's theme, and
announce new versions. It sets out what the specification and WordPress
each impose, the choice of where keys and signing live, a design that
reuses the JavaScript tools instead of writing a third implementation in
PHP, phases, experiments and open questions.*

## 1. The question

An archive is a folder of plain files served over HTTP (section 3 of the
[specification](../opensheaf-specification-0.2.md)). Today an author keeps
one with `osheaf` and usually git, or, without either, with the
[archive template](https://github.com/opensheaf/archive-template) on GitHub
and the [Manager](https://manager.opensheaf.org/) in the browser (the
[deployment paper](deployment.md), section 8). Both routes assume GitHub.

A researcher who already has a WordPress site has a web server, a domain,
an administration they know, and often a list of publications kept by hand.
A plugin could make that site an archive, with no GitHub and no command
line. The question is what such a plugin should do, what it must not do,
and how much of it has to be written anew.

## 2. Four roles

A plugin could take any of four roles, of very different cost:

| Role | What it does | Cost |
|---|---|---|
| **Host** | Serve an archive from the site, at a fixed base URL such as `https://example.org/papers/` | small |
| **Write** | Deposit papers and new versions, give notices, withdraw, keep collections, from the administration | large, unless existing code is reused |
| **Present** | Landing pages in the site's theme; blocks showing a paper or a collection from any archive | medium |
| **Announce** | A post for each new version, carried by the site's feed and by the ActivityPub plugin | small |

Hosting and writing are what make the plugin worth having: the archive lives
on the site the author already keeps. Presenting and announcing are what
make it better than a static host. A fifth role, keeping mirrors of other
archives, is left for later (section 8).

## 3. What the specification asks of a host

Section 3 of the specification, and section 1 of the deployment paper:

- **Fixed paths under one base URL.** `opensheaf.json`, its pages, the
  storage root (`ocfl/`), the indexes and `witnesses/`, each reached by an
  anonymous `GET` of `<base URL>/<path>`. The REST API of WordPress
  (`/wp-json/...`) does not give such paths; a rewrite rule to a handler of
  the plugin does.
- **Bytes as stored.** The discovery document and its pages, the storage
  root and the indexes MUST be served byte for byte: no conversion of line
  endings or character sets, no compression that changes the bytes after
  decoding.
- **HTTPS** and **cross-origin reads** (`Access-Control-Allow-Origin: *`),
  both SHOULD.
- **Whole versions.** A version appears only once all its files are
  served, the discovery document last (the deployment paper, section 3).
- **Scripts kept apart** (section 15.3). The storage root SHOULD be served
  so that its files run no scripts in the origin of the presentation files:
  from another origin, or with `Content-Security-Policy: sandbox`. Only a
  host that sets no headers may instead keep no state in its presentation
  files.
- **No secrets in the archive** (section 15.4): no private key, and no
  token, in any file the archive holds.
- **Landing pages** (appendix A.3), when the archive declares the website
  profile: one page per line with a signed version, at an address that
  never changes, since every version records it as `url` (section 4.4),
  with Signposting and a schema.org JSON-LD record; presentation files are
  generated from the storage root and regenerated after every change.

## 4. What WordPress imposes

### 4.1 Not the Media Library

The Media Library cannot hold an archive. It renames uploads
(`sanitize_file_name` removes characters such as `%`, which the folder
names of some objects contain, for instance the drafts of the hashed
layout, `sheaf%3adraft%3a<label>`), refuses `.json` by default, puts files
in dated folders, and makes `-scaled` copies of large images. The plugin
keeps the archive in a folder of its own and writes it through
`WP_Filesystem`, with the names and bytes the tools give. Files already in
the Media Library can still be chosen at deposit: their bytes are copied
into the new version.

### 4.2 Rewriting plugins and CDNs

Static files are served by Apache or nginx without PHP, and are safe. The
risk is software that rewrites what it serves: optimisation plugins (WP
Rocket, Autoptimize, Jetpack Boost, LiteSpeed Cache), and CDNs that rewrite
or cache HTML (Cloudflare's APO and its other optimisations). The plugin excludes
the archive's paths from them where they offer a way, detects the common
ones and warns, and checks its own deployment (section 6.5).

### 4.3 Headers on Apache and on nginx

On Apache the plugin can set headers in an `.htaccess` file of the archive's
folder. Most managed WordPress hosts run nginx, which ignores `.htaccess`:
there the headers need the host's configuration, which an author of a
personal site rarely controls, or the files are served through PHP, which
sets its own headers.

### 4.4 Scripts among the files of objects

This is the main security question. The files of a paper's sources can
have any name: a file `run.php`, `index.html` or `.htaccess` in a deposit is
legitimate content, never to be refused. In a folder of the web root,
Apache may run `run.php` as code (an arbitrary file write become remote code
execution, on the most attacked CMS there is), obey the `.htaccess`, and serve
`index.html` as a page of the site's origin. On a WordPress site, which
holds logins and administration cookies in that origin, such a page could
act as the logged-in administrator: exactly the state that section 15.3
asks presentation files not to keep in reach of the files of objects.

Turning execution off is fragile: `php_flag engine off` works only with
`mod_php`, while most hosts run PHP-FPM, and nginx follows only its own
configuration. Two designs follow:

1. **In the web root**, with execution and `.htaccess` turned off by the
   host's configuration, and the headers of section 3 set there: fast, but
   right only where the plugin can check all of it.
2. **Outside the web root**, or in a folder the web server refuses, served
   through a small handler of the plugin that streams the stored bytes with
   `Content-Security-Policy: sandbox`, `X-Content-Type-Options: nosniff`,
   `Access-Control-Allow-Origin: *` and a content type by extension, and
   never runs or interprets anything: safe on every host, nginx included, at
   the price of a PHP request per file.

The second is the default proposed here; the first an option on hosts
where the plugin's self-check (section 6.5) confirms that it is safe. A
storage root served from another origin (`storageRoot` is a relative path
below the archive, section 3.1, so this means the whole archive on a
subdomain) is a third way, for those who can create one.

### 4.5 Limits and hosting

- **Uploads.** Shared hosting often caps a request at 2 to 64 MB
  (`upload_max_filesize`, `post_max_size`); the sources of a paper can be
  larger. Uploads are sent in chunks and put together on the server.
- **Time.** PHP requests are cut after 30 to 120 seconds; a deposit is
  written in several requests, the last one making it public.
- **WordPress.com** allows plugins only on its higher plans, with
  restricted access to files; self-hosted WordPress has no such limit.
- **Multisite.** Each site of a network has its own archive.
- **Backups and moves.** The archive is a folder: whatever backs up the
  site's files backs it up, and a move of the site moves it, but its base
  URL, and so every landing page address, must not change (section 3).

## 5. Where the keys are, and who signs

Each version is signed with the current key of its owner (section 7.1).
Where that key lives decides the design.

| | Signing in PHP, on the server | Signing in the browser, as the Manager does |
|---|---|---|
| Cryptography | Available: libsodium in PHP since 7.2 gives Ed25519, Argon2id and SHA-512 | Available: opensheaf-js does all of it |
| The owner's current key | On a WordPress server; a compromised site is a stolen key, an exposure and a rotation (section 6.3) | Never on the server: in the person's key wallet, or opened by a passkey, as in the Manager |
| What has to be written | A third implementation of the format: inventories, the exact bytes of every JSON file, key logs, signatures, collections, branches, landing pages, verification | A storage backend for opensheaf-js, beside the GitHub and disk storages it has |
| Agreement with `osheaf` | To be established and kept, test by test | Already tested: opensheaf-js is compared with opensheaf-py file for file |

The JavaScript port needed several audits before it agreed with
opensheaf-py on every finding; a PHP port would start that work again and
keep it going with every change of the draft. Signing in the browser avoids
it, and keeps the private key off a server that is attacked daily. This
paper proposes it: the PHP side of the plugin never reads, writes or
interprets the format, it stores and serves files.

A site whose author wants unattended operations (a collection updated every
night) would need a key on the server. That is left open (section 10); if
it is ever offered, it should be a separate owner, such as a site's
reading list, never the author's own papers.

## 6. A design

### 6.1 Overview

- **The administration page** loads the Manager's code (the opensheaf-js
  bundle and its forms), shipped with the plugin. Each operation is carried
  out in the page, as in the Manager: read the archive, carry the operation
  out in memory, sign with the owner's current keys, write the result.
- **A storage backend for WordPress** in opensheaf-js, `WordPressStorage`,
  beside `GitHubStorage` and the disk storage: list files, read a file, and
  write one operation as a whole.
- **The PHP side**: REST routes for that storage, the handler that serves
  the archive, the self-check, and the integration with WordPress (blocks,
  announcements).

### 6.2 The REST routes

- `GET` the list of files with their sizes and a revision of the archive
  (a counter or a digest of the list), and `GET` a file's bytes.
- `POST` an operation: the files to add or replace, the files to remove,
  and the revision it was computed on. The plugin writes the files into a
  staging folder, takes a lock, checks that the revision has not moved
  (otherwise it refuses, and the page carries the operation out again on
  the new state, as the Manager does when a branch has moved), moves the
  files into place, writes `opensheaf.json` last, and releases the lock.
  Large files arrive first through a chunked upload route and are referred
  to by the operation.
- Every route requires a capability of its own (`opensheaf_manage`) and
  WordPress's REST nonce. Paths are checked as section 15.2 asks of
  untrusted input: relative, inside the archive, no `.` or `..` segment, no
  link followed.

### 6.3 Keys in the browser

As in the Manager: an owner's current keys come from the person's key
wallet, or are opened by a passkey through the unlock page, and are kept in
the page's memory only. The plugin's server never receives them, and the
page refuses to run in a frame. The setup of an owner (its rotation keys
exported and printed) happens in the page too.

### 6.4 Verification

The verifier of opensheaf-js runs in the administration page over the same
storage, and reports as `osheaf verify` does. Shared hosting cannot run
`osheaf`; a public archive can also be verified from outside, by `osheaf
verify` on a downloaded copy, or by a scheduled workflow elsewhere.

### 6.5 The self-check

A page of the administration fetches files of the archive back from its
public URL, as an anonymous reader would, and compares bytes and headers:
byte for byte, `Content-Security-Policy: sandbox` on the storage root,
cross-origin reads, no script run (a test file named `.php` served as its
bytes), names with `%` reached. It names any plugin or CDN that changed
something.

## 7. Presenting and announcing

### 7.1 Landing pages

Two ways to give the landing pages of appendix A.3:

- **Static pages written into the archive**, by the operation itself from
  the archive's templates, as the tools write them now. They are verified
  as they are; a template drawn from the active theme makes them look like
  the site.
- **Pages rendered by WordPress**, from the storage root, as a custom post
  type in the site's theme, with the Signposting links and the JSON-LD
  record added in `wp_head`. They look like the rest of the site, but are
  a second writer of landing pages, which must give the same canonical
  `sheaf:` URIs and the same addresses forever (a change of the site's
  permalinks must not move them), and the verifier sees them only over
  HTTP.

Static pages come first. Whether pages rendered by the site's software meet
appendix A.3 ("generated from the storage root ... regenerated after every
change") is a question for the specification (section 10).

### 7.2 Blocks

- **Paper**: a `sheaf:` URI resolved and verified in the reader's browser,
  showing the title, the authors, the version pinned, its status, and links
  to its files in its archive (never including them, section 15.3).
- **Collection**: a reading list or a journal issue, member by member.

They read other archives from the browser, and so need those archives to
allow cross-origin reads, which section 3 recommends.

### 7.3 Announcements

Optionally, each new version becomes a post, or an entry of a feed of its
own, with its title, its version, its `sheaf:` URI and a link to its landing
page. The site's RSS feed carries it, and with the ActivityPub plugin, the
fediverse. This is the announcement of new versions that the
[Matrix paper](matrix.md) (section 6.1) discusses for another channel.

## 8. Later: mirrors

A scheduled task could keep copies of other archives, where their rights
allow it (section 11.2), and so make the site a place of preservation for
the works its author relies on (section 11.1). It needs a reader in PHP
that checks digests while copying, but nothing that signs; it is a separate
piece of work.

## 9. Experiments

1. **Hosts.** Serve a small archive from a WordPress site on Apache with
   `mod_php`, Apache with PHP-FPM, nginx, a managed WordPress host and
   WordPress.com with plugins, in both designs of section 4.4; check it with the
   self-check and with `osheaf verify` on a copy downloaded over HTTP.
2. **Rewriting.** The same with WP Rocket, Autoptimize, Jetpack Boost,
   LiteSpeed Cache and Cloudflare in front: which change bytes, and which
   can be told to leave the archive alone.
3. **Execution.** A deposit holding `run.php`, `.htaccess` and
   `index.html`: confirm that none runs or takes effect, in each setting.
4. **Size and time.** A deposit of 200 MB on a host with a 16 MB limit and
   30 seconds per request.
5. **The storage backend.** `WordPressStorage` in opensheaf-js, tested as the
   other storages are, with the parity tests against opensheaf-py: the same
   operation on a WordPress archive and on a folder gives the same files.
6. **Concurrency.** Two administration pages depositing at once: one
   succeeds, the other carries its operation out again on the new state.

## 10. Open questions

1. **For whom.** Individual researchers first, or also groups, journals and
   institutions (several owners, multisite, accepted copies)?
2. **Keys on the server.** Never, or as an option for a separate owner
   (section 5)?
3. **Serving.** Through the plugin's handler by default, as proposed, or
   from the web root where the host allows it?
4. **Landing pages.** Static pages first, as proposed; and should appendix
   A.3 say whether pages rendered by a CMS from the storage root are
   presentation files in its sense? If so, it is a question for an issue.
5. **Distribution.** The WordPress plugin directory, or GitHub only? The
   directory accepts GPL-3.0, the licence of opensheaf-js and the Manager,
   and requires the bundled JavaScript to come with its source or a link to
   it, and no code loaded from elsewhere.
6. **Other CMSs.** The same design (a storage backend for opensheaf-js and
   a thin server side) would fit Drupal, Grav or Ghost; is WordPress the
   right first one?
