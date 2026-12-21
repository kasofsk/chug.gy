# chug.gy

chuggy's public site, and the form that asks for an invite. One static Go
binary serves the pages embedded in it, keeps each request for access as one
JSON line in a file, counts its own page views in a SQLite file, and serves that file back to the holder of an admin
token, or to a person signed in at `/admin`. It makes two kinds of call, both
plaintext inside the cluster: plain HTTP to chuggy's Hydra, to redeem a sign-in
code and read the keys that sign the id_token; and gRPC to chuggy's SpiceDB, to
ask whether the person holds the site permit `read_marketing`.

The site is deployed on chuggy's fabric: `cluster/chug-gy/` in
[gdoteof/chuggy-fabric](https://github.com/gdoteof/chuggy-fabric) runs the
image `cluster/build-system/chug-gy-image-run.yaml` builds from a commit of
this repository, and the host `chug.gy` reaches it through the fabric's tunnel.

## Run it

```sh
just run
```

Serves on `:8080` with the form writing under `dist/` and the docs read from
`../chuggy-docs`, if that checkout exists. The environment configures it:

| Variable | Meaning |
| --- | --- |
| `CHUG_SITE_LISTEN` | The address to listen on. Default `:8080`. |
| `CHUG_SITE_DATA` | The directory `requests.jsonl`, `events.db`, the daily salt and `tmp/` are kept in. Unset, the form answers 503 and `POST /e` answers 204 and keeps nothing. |
| `CHUG_SITE_ADMIN_TOKEN_FILE` | A file holding the bearer token `GET /admin/requests` takes. Unset, the route is 404. |
| `CHUG_SITE_HOST` | The canonical host. A request for another host is redirected to it, except on loopback and for `/healthz`. |
| `CHUG_SITE_OIDC_ISSUER` | The issuer, `https://auth.chug.gy` on chug.gy. The browser is sent to `<issuer>/oauth2/auth`. |
| `CHUG_SITE_OIDC_INTERNAL_URL` | The same Hydra over the pod network, `http://hydra-public.ory.svc.cluster.local:4444`. The code is redeemed at `<it>/oauth2/token` and keys are read from `<it>/.well-known/jwks.json`; no discovery document is fetched. |
| `CHUG_SITE_OIDC_CLIENT_ID` | The Hydra client, `chuggy-chug-gy`. |
| `CHUG_SITE_OIDC_CLIENT_SECRET_FILE` | A file holding that client's secret. Read when needed, not at start. |
| `CHUG_SITE_SESSION_KEY_FILE` | A file holding a key of at least 32 bytes that signs the cookies. Read when needed. |
| `CHUG_SITE_SPICEDB_ENDPOINT` | SpiceDB's gRPC address, `host:port`, reached in plaintext. |
| `CHUG_SITE_SPICEDB_KEY_FILE` | A file holding SpiceDB's preshared key. Read once, at start, less one final newline, so a key that appears or changes after the pod starts needs a restart (`rollout restart`). |
| `CHUG_SITE_DOCS` | A checkout of [kasofsk/chuggy-docs](https://github.com/kasofsk/chuggy-docs), rendered at `/docs` with `llms.txt` beside it. Unset, both go to GitHub. On chug.gy the site's Deployment sets it from the docs image. |

The dashboard at `/admin` needs every `CHUG_SITE_OIDC_*`, `CHUG_SITE_SESSION_KEY_FILE`
and `CHUG_SITE_SPICEDB_*` setting, `CHUG_SITE_HOST` too (it names the
callback), and the files present and long enough (the SpiceDB key non-empty). While any is missing, every
admin page is a 404; `GET /admin/requests` with the bearer token is not affected.

```sh
go test ./...
docker build -t chug.gy .
```

## What is where

- `main.go` is the server: the routes, the form's checks, the file, the
  policy headers, the redirects for short paths such as `/linux`, the
  per-address limiters, and the cap on requests in flight (256; a page waits
  up to 2 seconds for a place, then gets 503 with `Retry-After`, and `POST /e`
  gets it at once; `/healthz` is never held).
- `pages.go` declares the pages, the slots (what a shared route such as `/`
  serves) and the A/B tests, checks them when the server starts, and serves
  them.
- `legal.go` declares the policies (`terms`, `privacy`) and the versions
  published of each, checks them against the files in `legal/published/` when
  the server starts, and serves them at `/<slug>`, `/<slug>/<version>` and
  `/<slug>/<version>.md`.
- `admin.go` is the dashboard: sign-in with Hydra, the SpiceDB check, the signed
  cookies, and the Requests and Pages pages.
- `admin_stats.go` is the dashboard's Traffic and Tests pages: the range and
  "Show all" parameters, the chart, and what each table shows. `stats.go` is
  what they read from `events.db` and count, with the Wilson interval and the
  chance an arm beats the baseline.
- `events.go` is the analytics: `POST /e`, the checks on an event, the daily
  visitor ID and the SQLite store, which the writer fills in batches of up to
  256 events per transaction.
- `docs.go` renders the docs: the README's list is the sidebar, links between
  pages are rewritten to their paths here, and `llms.txt` names the pages
  here. `just run` reads a checkout beside this repository.
- `site/` is embedded into the binary: `pages/` (one template per page, such
  as `home.html`), `partials/` (the request form and the footer), `requested.html`,
  `docs.html`, `legal.html` (a policy's page), `admin/` (the dashboard's templates) with `admin.css`, `site.css`, `site.js`, `analytics.js` (the page events), the fonts, `img/` (the pages' images, served at `/img/`) and the favicon. The work
  graph in the hero is inline SVG in `pages/home.html`.
  `pages/orchestration.html` loads `orchestration.css` and no other stylesheet;
  its screenshots are `img/orchestration-*.webp`, and its font is Archivo
  (`fonts/archivo-latin.woff2`, under the SIL Open Font License).
  `pages/engineering.html`, at `/engineering` and in no test, loads
  `engineering.css` and no other stylesheet; its fonts are Space Grotesk
  (`fonts/space-grotesk-latin.woff2`) and IBM Plex Mono
  (`fonts/ibm-plex-mono-latin-400.woff2`, `fonts/ibm-plex-mono-latin-500.woff2`),
  under the SIL Open Font License, and it reuses `fonts/inter-latin.woff2`.

- `.github/workflows/chuggy-proof.yml` is a workflow started only by hand
  (`workflow_dispatch`); it prints its commit and ref, then succeeds or fails
  as asked.
- `tools/workflowrun/` is the program that starts that workflow, waits for the
  run and exits with its result. The `workflow-run-work` and `workflow-run`
  workloads in `.chug/configurations/default.json` run it, and the plan
  `workflow-proof` uses the second as an evaluator.
- `legal/` holds the texts of the terms of service (`terms.md`) and the
  privacy policy (`privacy.md`) as Markdown. They are drafts awaiting counsel:
  neither is embedded or served. `legal/published/` is what the binary embeds
  and serves: one file for each published version, and a `README.md`.

## Pages and tests

**Add a page.** Write `site/pages/<name>.html`, a whole document (it may use
the partials in `site/partials/`: `{{template "form" .}}`, `{{template "footer" .}}`),
and register it in `pageDefs` in `pages.go` with the same name (lowercase
letters, digits, hyphens), a `Path` of its own (required, exact, and never `/`)
and optionally a `Stylesheet` under `site/`, served with a `?v=` content-hash
key. A page is always served at its own path outside any test, even when it is
also an arm: that visit reads and sets no test cookie. Every
page gets `.Name`, `.Canonical`, `.Test`, `.Arm`, `.StylesKey`, `.PageStylesheet`,
`.PageStylesKey` and `.Policies` (the policies that have a version, which the
footer links). Put `data-page="{{.Name}}"` and the `data-test`/`data-arm`
attributes on `<html>` as `home.html` does, and `data-preview` when `.Preview`
is set: the dashboard's preview at `/admin/pages/<name>` renders a page that
way, with no test and no cookie. The policy header allows a page only what
this site serves: no style or script written into the page, and no font, image
or script from another site. A page's images go in `site/img/`; a browser may
keep one for a day, so a changed image takes a new name.

**Say what a shared route serves.** A route such as `/` is a `slotDefs` entry
in `pages.go`: a `Route` and exactly one of a `Page` (served there outside any
test) or a `Test` (the visitor's arm is served there). A slot cannot take a
page's own path, a page stylesheet's path or a fixed route.

**Declare a test.** Add a `testDef` to `testDefs` in `pages.go`: an ID and arms
(a registered page and a positive weight each; the first is the baseline), and
a slot that serves it: every test is served by exactly one slot, whose route is
the test's. A bad declaration fails `go test` and stops the binary starting.

**Changing a test's arms means giving it a new ID**, so results from different
arms never mix.

The test `home-redesign` runs on `/`: half the visitors get `home`, the
baseline, and half get `orchestration`. Each page can also be reached at its
own address, `/home` and `/orchestration`, which is not part of the test.

A test sets the cookie `chug_test_<id>` (90 days, `HttpOnly`), which holds only
the arm's page name. The form records `page`, `test` and `arm` in each request's
line when they check out.

## Publishing a policy version

A version is one file, `legal/published/<slug>/<version>.md`, where the slug
is `terms` or `privacy` and the version is the date it takes effect, written
`2006-01-02`. Its text carries exactly one line beginning `Effective `, and it
reads `Effective ` and that date as `January 2, 2006`; the drafts say
`Effective [date to be set]`, so a draft cannot be published as it stands.
Declare it in `policyDefs` in `legal.go`, under its policy's `Versions`, with
the digest of the file's bytes, `sha256:` and lowercase hex
(`sha256sum legal/published/<slug>/<version>.md`). The newest version by date
is the policy's current one. A bad declaration, a file that is not declared, or
a digest that does not match fails `go test` and stops the binary starting.

**A published file is never changed once it is on `main`;** a new text is a new
file under a new date. A chuggy deployment's agreement plane is told
`https://chug.gy/<slug>/<version>` as the policy's `url` and the declared
digest as its `digest`. To check what is served:

```sh
curl -fsS https://chug.gy/<slug>/<version>.md | sha256sum
```

While a policy has no version, its routes are 404 and no footer links it.

## What is collected, and what is not

The site measures itself, with no outside script. Each page's own script
(`site/analytics.js`) tells this site's server when a page is opened, how far
it is scrolled (25, 50, 75 and 100 percent), how many seconds it was in view,
which marked links and buttons are clicked, and when someone starts the request
form; the server notes when a request is sent, and which test arm the visitor
saw. It also keeps the time, the country Cloudflare reports, the kind of device
(phone, tablet or computer), where the visitor came from (the referring site's
name, and any `utm_` tags in the link), and a visitor ID. The events are in
`events.db` in the data directory.

The visitor ID is a hash of a salt that is new every day, this site's name, the
address and the browser's User-Agent, cut to 16 bytes, as
[Plausible](https://plausible.io/data-policy) publishes. The salt is deleted
the next day, so a person can be counted within one day and cannot be followed
from one day to the next. No address and no User-Agent is stored. Known bots
are not counted. The email and the other fields of the form never enter the
event store; they go only to `requests.jsonl`, as before. A page opened as an
admin preview, or by a browser under automation, sends nothing.

The site sets two kinds of cookie: the test assignment `chug_test_<id>` (above)
and the admin sign-in cookies. The analytics sets none and keeps nothing in the
browser. In production there is no `/tmp`, so the server makes `tmp/` in the
data directory and sets `TMPDIR` to it before SQLite opens.

## Starting the proof workflow

A chuggy job given the credential `chuggy.github-workflow-runs` can start this
repository's workflows, which proves the credential works. `workflowrun` exits
0 if the run succeeded, 1 if it did not (or ran another commit than
`CHUG_COMMIT`), and 2 if it could not finish. By hand, with a token that may
run Actions workflows:

```sh
echo "$TOKEN" > /tmp/gh-token
GH_TOKEN_FILE=/tmp/gh-token go run ./tools/workflowrun \
  --repo kasofsk/chug.gy --outcome success
```

It uses the default branch, or the branch in `CHUG_REF` if set. The token file
is read again before every call.

## Reading the requests

Each line of `requests.jsonl` is one request: `at`, `email`, `name`, `github`,
`interest` (`use`, `partner`, `invest` or `other`) and `about`, and, when the
form can say, `page`, `test` and `arm`. With a token:

```sh
curl -H "Authorization: Bearer $TOKEN" https://chug.gy/admin/requests
```

## The dashboard

`/admin` is Requests (newest first, filtered by `?interest=`, and
`/admin/requests.csv` for the same rows); `/admin/pages` lists the registered
pages and links each to a preview; `/admin/traffic` and `/admin/tests` read
the events. A person signs in with their chuggy account
(authorization code with PKCE, client `chuggy-chug-gy`); the site then asks
SpiceDB whether `read_marketing` holds on the site for them, and asks again on
every request, remembering the answer for up to a minute. The IDs are encoded as
chuggy encodes them (unpadded base64url of the text): the object is stored as
`site:bWFpbg` (`main`, encoded), and the person is `user:` and their principal,
`<length of issuer>:<issuer><subject>`, encoded; text past 768 bytes is never
sent. If SpiceDB cannot be reached, or does not give a clear answer, the answer is 503. The session is a cookie signed with the session key, good
for 12 hours. Locally, on loopback, the redirect URI is
`http://<host>/admin/callback`, which only a Hydra client registered with it,
or a fake, will complete.
`admin.go`.

**Traffic** (`?days=7`, `30` or `90`, default 30, today included) charts
visitors and views for each UTC day, with the range's totals, and lists pages,
referring sites, campaigns, countries and devices by visitors; `?all=pages`
(or another table's name) shows every row of that table instead of the top 10.
**Tests** has a section for each declared test, then for each test found in
the events that is no longer declared ("Ended"). Both count visitor-days: one
visitor ID on one UTC day. A test's counts are of the visitor-days with a
`view` carrying its test and arm, so no rate passes 1; each rate has its 95%
Wilson interval, and each arm after the baseline the chance it beats the
baseline (10,000 draws from Beta(1 + successes, 1 + failures), seeded by the
data, so a reload shows the same figure). An arm with fewer than 100 visitors
is greyed. Neither page names a winner.
