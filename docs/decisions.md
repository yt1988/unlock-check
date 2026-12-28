# Technical decisions and what was measured

Why the code is the way it is, and what was tried, measured or dropped, with the date it was found. The methods
themselves (official API, location, redirect test, guess) and what a browser can't tell are in
[README.md](../README.md); every check in the command-line scripts is in [coverage.md](coverage.md). Newest
additions go at the end of each section.

## Verdicts

- **A check never says "available" when it can't tell.** A reader that can only read one way (a service that
  answers "no" in a way the page understands, but anything else in ways it doesn't) returns `{ ok: null }`, and
  `judge()` falls back to the guess: reachable over the route, and the country most services see checked against the
  service's list. The verdict is then labeled a guess. (2026-11-04)
- **A guess without a published list** says the country is the other services', not the service's own: the page
  doesn't know where that service thinks you are. (2026-11-04)
- **The guess is taken early.** Services judged by the country the others see used to wait for the slowest readable
  answer. That country is now taken once 80% of the readable services have answered, or after 4 seconds; when the
  remaining answers change the majority, the services already judged by it are judged again. (2026-11-04)
- **The progress bar counts verdicts**, as the totals above it do, not requests sent or answered: counting requests,
  the bar stalled for seconds and then jumped, and didn't match the totals. While it waits, it names the last five
  services still out. (2026-11-04)
- **The main page waits for its button.** It sends over 150 requests at once, which some networks and proxies treat
  as a burst; a category's or a service's page asks few and starts at once. The option to start on opening is kept in
  the browser (`localStorage`). A shared result's "test mine" link adds `?run=1`, which starts the check and is
  removed from the address once read. (2026-11-04, 2026-11-05)
- **A shared result asks no service.** The share link (`#r=1.<time>.<tz>.<id>~<verdict><method><country>_…`)
  carries each service's verdict, method and country, never an address; the receiving page only renders it. (2026-11-02)
- **The good-news headline says "some services work", not "everything works".** It used to read "ChatGPT, Claude,
  Gemini, Netflix and Disney+ all work"; beside a run of 60 of 154 (and the checkup's F) that read as if only those
  five had been checked, which is the one thing a conclusion must not do. The five are still named, after "some
  services work", so the sentence says exactly what was measured. The "part" headline is unchanged. (2026-11-12)
- **One service gets 10 seconds; after that it is a timeout.** A trace probe can spend 8 seconds reading its answer
  and then 24 seconds testing reachability (three loads), so one unreachable service (Bahamut Anime Crazy, measured
  2026-11-19) held a run at 153 of 154 for 32 seconds while the share button stayed disabled. Every service is now
  settled 10 seconds after the run starts, as "couldn't connect" with the number of seconds in its explanation; an
  answer that arrives later cannot replace it. The totals, report card and share button therefore arrive within
  10 seconds whether or not one service is slow or blocked (an ad blocker that refuses the JSONP frame is covered by
  the same limit). (2026-11-19)

## Exits

- **Exit grouping comes from the site-wide core; unlock merges by country.** (2026-11-23) Services that report an
  address are grouped by `src/egress.js` (vendored from the 1ms.dog shell, VERSION 7), one exit per /16 or /64; the
  page then merges a country's exits into one, because what it compares is the country each service reports, and an
  ISP's IPv4 and IPv6 are one place to it. A service that reports only a country joins that country's group. The
  time-zone → country table moved to the core's `tzCountry()`; the local copy is gone. The core's table is the full
  IANA list (552 zones), with backward-link aliases mapped to the place's own country, and the shell's `/_ms/me`
  timezone stays as the fallback for a browser zone it doesn't know. (2026-11-23)
- **Measurement endpoints are deployment data.** (2026-11-25) The page no longer carries our own probe hosts. On
  1ms.dog the shell's Worker adds `<meta name="ms-anchors">` and `<meta name="ms-egress">` to every tool page's head
  from its own variables; `src/egress.js` VERSION 7 reads them with `readAnchors()`. A self-hosted copy has no meta
  (the tool's own Worker stays static, with no script), and the exit note's split hint is hidden: it doesn't claim
  split routing it can't measure. The countries, IP, time-zone and DNS notes stay. The DNS lookup's name server and
  the hourly status source are outside this batch.

## Redirect tests

- Measured in Chrome 141 from Japan and from a server in Los Angeles; the tables are in the README. Netflix answers
  only its own country's path directly, so trying the countries other services see first finds its region in one or
  two requests. (2026-11-01)
- Netflix serves crawlers without redirects: headless Chrome's `HeadlessChrome` user agent gets 0 redirects
  everywhere. Test redirect checks with a normal browser user agent. (2026-11-01)
- Every redirect test counts up to 3 of the service's own redirects: a "not available here" page sends the visitors
  it does serve home, which takes a redirect or two. (2026-11-04)
- One retry when nothing loaded: among sixty requests at once, Viu's page once missed the time limit. (2026-11-04)
- Paramount+, Tubi, Pandora and Viu tell both sides (measured from Japan, Hong Kong and the US). Pluto TV, ESPN+ and
  Fubo redirect inside their regions too (ESPN+ to `/denied` from a US proxy), so they are guesses. (2026-11-04)
- **The ceiling is probed at 20, not 21.** Chrome and Firefox follow 20 redirects, so the old `at(21)` calibration
  probe could never load: it put an `ERR_TOO_MANY_REDIRECTS` in every run's network log and console, for nothing.
  `/h/20/…` that loads now answers 20 directly; only below 20 (Safari's 16) is the largest n that loads searched for,
  between 19 and 0. (2026-11-12)
- A page whose resource policy refuses other sites (`Cross-Origin-Resource-Policy: same-origin` or `same-site`) fails
  in the browser whatever its status, so it can't be counted (claude.ai/login, gemini.google.com,
  aistudio.google.com). Such a service is checked another way or guessed. (2026-11-01)

- **The redirect limit is the browser's documented one, and hop probes start with the run.** (2026-12-28, #206
  follow-up) Chrome/Chromium/Firefox follow 20 redirects and WebKit (Safari and every iOS browser) 16; those engines
  use the documented limit directly, any other engine still calibrates (and remembers the value). The 20-redirect
  calibration probe cost ~4.3 s on a 150 ms-latency connection and sat in front of every hop test. Hop and Netflix
  root probes now start as soon as reachability says the site opens, instead of waiting for the country majority;
  when the k=0 probe fails, addedHops runs the remaining k probes together (same minimum k); Netflix's first country
  batch runs while the US root probe is in flight and is aborted if the root loads. The measurement is unchanged:
  same probes, same verdicts, same 10 s per-service limit. Throttled (150 ms latency, 1.6/0.75 Mbps) Chromium:
  `/zh-cn/disney-plus/` 8.9 s → 5.5 s from navigation, `/zh-cn/gemini/` 5.4 s → 2.8 s, `/zh-cn/netflix/` (US root)
  9.4 s → 5.3 s locally.
- A page whose only check is a late one (`early` empty, e.g. `/gemini/`, `/meta-ai/`, `/netflix/`) no longer waits
  out the 4-second country window: `need` 0 now calls `ready()` at once. (2026-12-28)

## Waiting and result timing

- **The result line can appear before the last blocked long-tail service times out, but only when it is final.**
  On the main page the headline depends only on the five services in `verdict()`; once the first guess is applied and
  those five have verdicts, `renderSum` shows it while totals/notes/share still wait for `S.done`, provided either
  all early answers are in or the current country leader is so far ahead that even every pending early answer voting
  together cannot overtake it. It is never shown before the first guess and there is no provisional headline.
  (2026-12-28)
- **DNS and Wikipedia notes don't hold the result.** `dnsP` is no longer awaited before `S.done`; when it resolves
  it re-renders the notes. The result line, totals and share button no longer wait up to 6 seconds for a note.
  (2026-12-28)
- **Progress names the last services sooner.** From 15 services out (or 5), the progress line lists up to five names
  plus `+N`, so a stalled long tail says what it is waiting for. (2026-12-28)

## Services, measured

- **STARZ**: its region endpoint answered "available, US" from a Japanese exit: its 403 only refuses datacenter
  addresses. It is a reachability check (guess). (2026-11-04)
- **NHK ONE**: outside Japan its API answers `"other"`, not an error; the reader reads `"other"` as not available.
  (2026-11-04)
- **TELASA**: answers 400 under load, so its reader is soft (`{ ok: null }` for anything but a clear answer).
  (2026-11-04)
- **CATCHPLAY+**: code `0` is available, with the country in `data.isoCode`; code `100016` is not, with the country
  in the message. Anything else is unknown. (2026-11-04)
- **Mola TV, Optus Sport**: removed; their domains no longer resolve. The hourly check found it on its first run with
  them. (2026-11-04)
- **A page the build no longer generates is removed from `public/`.** (2026-11-30) Removing those two services left
  their twenty page directories in the committed output, so the deploy kept serving checks that no longer run. The build
  now walks `public/` after writing and deletes any `index.html` whose path it did not generate (with its directory),
  leaving the URL to the shell's 404; a test compares the two sets in both directions so the next removal cannot
  leave one behind. No 301: those services are not coming back, and sending visitors to a category page would suggest
  there is still an entry.
- **Not included**: Sora (the app closed in 2026), PlayStation Store (not region-locked), Midjourney (its pages refuse
  other sites); checks that need a third party's embedded API keys or that submit sign-up forms. The full list, with a
  reason for each, is in coverage.md. (2026-11-04)
- **Meta Muse (muse.ai) is a reachability guess, with no country list.** (2026-12-16, audit #187 item 4) Checked
  from the US and Japan on 2026-12-16: `muse.ai/` serves the landing page from any country (`x-matched-path:
  /oidc/logged-out`), `/robots.txt` is `Access-Control-Allow-Origin: *` and answers 200 (a reachability probe),
  `/signup`, `/login` and `/home` answer 401 without a Meta login, and the site has no `cdn-cgi/trace` and no public
  region API a page can read (a `/unavailable` page exists but the landing page does not redirect to it). Meta's
  newsroom has announced Muse in the US (2026-09-08), Canada, Singapore (2026-10-28), Australia (2026-11-17), the UK
  (2026-11-24) and the EU (2026-12-07), but publishes no complete list, so the service is offered as a reachability
  guess: it opens, and the page shows the country the other services see; it does not claim whether sign-up works.
  The Muse service page says so in its FAQ in all ten languages. The "AI sign-up check" hub waits until AI assistant
  referrals hold at 20+ a week (they were about 12 a day on 2026-12-16).
- **Wikipedia's block check** (whether an address is blocked from editing as an open proxy or hosting range): its API
  answers any site (`origin=*`) and names the blocked range. It is the one identity signal a page can read for free.
  (2026-11-04)

## The hourly check

- **It reuses the page's code** (`src/services.mjs`, `src/lib.mjs`), so the server and the page can't disagree about
  how an answer is read. The server only answers whether each check still works: a datacenter address doesn't see
  what a visitor sees (Netflix and DAZN, among others, refuse datacenters). (2026-11-04)
- **Only a false "available" counts as drift.** A "not available" where the published list offers the service is what
  a datacenter refusal looks like (DMM TV calls the server foreign); it is recorded as `dc: true` and not held against
  the check. A datacenter can't produce a false "available", so that one means the endpoint changed. (2026-11-04)
- **One retry**, as the page does: a first connection is sometimes dropped. (2026-11-04)
- **Two runs in a row** before the page acts on a broken check, so one bad hour doesn't change verdicts. The page
  ignores a status file more than 3 hours old. (2026-11-04)
- **A week of history** in the same file (`runs`, the last 168 runs, and a letter per run per service), so the status
  page needs no database and the server keeps no other state. (2026-11-04)
- **Cache**: the file changes once an hour; the server lets browsers cache it for 5 minutes. The main page takes the
  cached copy; the status page asks with `cache: "no-store"`, since it is about freshness. (2026-11-04)

## Layout

- **Phones**: below 760 px the action bar takes two lines (the progress and the checkup link, then the option and the
  buttons); below 420 px the option takes a row of its own. German's buttons are wide enough that beside them the
  option's label got 58 px and spilled out. The checkbox is 26 px on phones, 2 px over the 24 px tap target floor, and
  doesn't shrink. (2026-11-06)
- **The status table** hides its header row with `visibility: collapse`, not `display: none`, so the columns of the
  later tables keep the widths of the first. (2026-11-04)
- **A service page's verdict is one short line; the basis is a disclosure.** Cloudflare's LCP element table found
  `#focus>p.fo-d` as the LCP on 26% of unlock's desktop loads, p75 8,877 ms (2026-11-23): the explanation
  was filled after the probe and was the largest text on the page. The panel now names the service in its header,
  shows the verdict as the short word the totals use (`可用`, `不可用`, `无法确认`, `打不开`) with the country, and puts
  the explanation behind a "判断依据" disclosure. The verdict row and the disclosure row have fixed heights and a
  skeleton, so the result does not move the page (CLS ≈ 0 in Chromium), and the connection-wide notes (IP, DNS, time
  zone) stay on the main page, where they belong. Measured in Chromium at 375×667 and 1440×900 in zh-CN, en, de, ru
  and ja: LCP is now the h1 or the intro at 100–130 ms instead of the late result. (2026-11-23)

## What the console shows

- **The CSP error on `/assets/jsonp` is Cloudflare's beacon, not the check.** Cloudflare Web Analytics injects
  `static.cloudflareinsights.com/beacon.min.js` into every HTML response, including the sandboxed JSONP helper. The
  helper's policy lets only the services' scripts run, so the beacon is blocked and the browser logs a CSP error in
  the page's console. The helper itself runs: in clean Chromium from the same network, BBC iPlayer answered "not
  available" and Tencent Video "available" on the production page. The policy is not widened to silence it.
  (2026-11-19)
- **Fonts load under `font-src 'self'`.** Geist and Geist Mono come from `/assets/fonts/` on this origin, and a run
  showed no font request failure or CSP message; the JSONP frame's `default-src 'none'` has no fonts to block.
  (2026-11-19)
- **Every icon the page builds in JavaScript carries `xmlns`.** Safari's Dark Reader serialises each `<svg>` with
  `outerHTML` and loads the copy as a `data:image/svg+xml` image; the namespace is not an attribute, so `outerHTML`
  drops it and the standalone copy fails to decode ("Unable to load image data:image/svg+xml…"). Markup icons are
  covered by the shell's rewrite on the way through (`src/index.js`, `.on("svg")`), but it does not reach content a
  script inserts, so the two strings in `src/app.js` — the external-link icon `EXT` and the note list's chevron —
  write it themselves (#146 一.3). Measured in the preview: the same element decodes with the attribute (150×150)
  and fails without it. The share dialog's close button is the shell's vendored file and waits for its next version.
  (2026-11-26)
- **`/hop.txt` and every reach probe end in `net::ERR_ABORTED` by design.** `loads()` aborts as soon as the response
  headers arrive: only whether it loads matters, and the body would otherwise be downloaded over 150 times. The fetch
  has already resolved when the abort happens, so the check reads it normally; the console entry is noise.
  (2026-11-19)

## Visitor-facing text

- **Older browsers get the page's own words for "N minutes ago".** (2026-12-04) `Intl.RelativeTimeFormat` is not in Safari
  12–13 or Chrome 70, and `src/app.js` constructed it while the page was setting up: the error stopped the whole page
  from rendering (#159). It is now built only behind a `typeof … === "function"` check, and `timeAgo()` in
  `src/lib.mjs` falls back to `ago_m` / `ago_h` ("N 分钟前", "N minutes ago") in all ten languages. Tested three ways:
  the pure function with and without a formatter, every language's shipped strings through the fallback, and the built
  bundle's single guarded construction; measured in WebKit with the API deleted — the main page renders its 154 rows
  with no page error, while the old call throws "not a constructor". `Intl.NumberFormat` unit formatting is not used
  anywhere on the page, so it needs no guard; `Intl.DisplayNames` is already behind `try/catch` in `country()`.

  The site rule is that internal measurement and helper hosts never appear where a visitor can see them, so the
  answer now says "our server in Tokyo" and "this site's name server" in all ten languages. `test/hosts.test.mjs`
  scans the i18n files, every built page, the README and llms.txt for them; the code that builds those requests
  keeps the real addresses.
- **A service page's description is built from the page's data.** (2026-11-30) Bing Webmaster reported fifteen pages whose
  description was 60–95 characters, too short to say who the page is for. One sentence with the service's name swapped no
  longer does: `scripts/build.mjs` picks one of four templates by what the check reads (its own region API, its edge, the
  redirect hops, or the guess) and fills a clause from the country list the service publishes (one country, a list, a
  refusal list, or none), so pages differ in what they promise, not just in the name. The length targets (Chinese 75–85
  characters, English 150–160) are search engines' guidance, not a spec: the service name and country list move the count
  by ~30, so the median sits on the band and the ends spill a few characters rather than branching the sentence by length
  (same ruling as the AS pages' descriptions, 2026-11-30). Measured after the build: zh-CN 75–92, zh-TW 75–93, ja 81–119,
  ko 92–129, en 150–183; every flagged page is 75–84 and `status/` and `ai/` are written on their own, not from a service
  template.
- **Mango TV's token does not need `crypto.randomUUID`.** (2026-12-27, #206 item 1) `tk2()` built Mango TV's device
  id with `crypto.randomUUID()`, which Chrome before 92, Safari before 15.4 and Firefox before 95 lack. The 7-day error
  table's four `current` rows were all old browsers or WebViews (Chrome 77–91, iOS 14.6 CriOS 86, Safari 15.3, all on
  `/zh-cn/`; the same rows appear in earlier weeks), so it was a real boundary rather than only a log line: the Mango TV
  check rejected on every such visit. When `crypto.randomUUID` is missing the id is now a v4 UUID made with
  `crypto.getRandomValues`, which those browsers have (and the page already uses for the DNS token); the other call
  site is unchanged. Tested with the built bundle's guard and fallback and in Chromium with `crypto.randomUUID` deleted
  (the Mango TV check builds its token with no page error).
- **Old-kernel audit after `randomUUID`.** (2026-12-28, #206 follow-up) `Object.fromEntries` (Safari 12.0 and Chrome 72
  lack it) is replaced by the `fromEntries()` loop in `src/lib.mjs` and `src/app.js`; `Intl.PluralRules` is constructed
  behind a `typeof` guard with `select: () => "other"`; `AbortSignal.timeout` has an `AbortController`/`DOMException`
  fallback in `src/app.js` and `src/status.js`; `ResizeObserver` is guarded in embed mode with a load/timer fallback.
  There are no `flatMap` or `Promise.allSettled` call sites in `src/`. Verified in Chromium with
  `Object.fromEntries`, `flatMap`, `Promise.allSettled`, `Intl.PluralRules`, `AbortSignal.timeout`,
  `crypto.randomUUID` and `ResizeObserver` deleted: the main page renders 155 rows and runs, `/zh-cn/chatgpt/` answers
  "可用 日本", `/zh-cn/mango-tv/` sends a v4 `tk2` and answers "可用 中国", with no page error.
- **Share component v12, the shared-result AI quick path and AI-page links.** (2026-12-28) Copied the shell's
  `share.js`, `share.css` and `qr.js` verbatim to `public/assets/share/` (v12, including `e756cd3`: the mobile banner's
  `.ms-recv-t` is `flex: 0 0 auto`, the 44 px CTA is full width, button text uses `var(--ink-fg, #fff)` at weight 600,
  with `aria-live` and focus handling); imports use `?v=12`. The shared-result banner is inserted before `.hero`, above
  the result. Below `#vh` sits a "Test AI services only (fast)" link to the same language's `/ai/` category page (it
  starts by itself and counts as the visitor's own test via `r.remove()`), while the banner button and `#run` keep the
  full "Test all N services" action. Measured at 375 and 320 px: the banner is 122 px tall, the quick link sits at
  y=416/483 in a 667 px viewport, and neither overflows; no second unrelated tool link. The AI category and AI service
  pages carry one contextual line (`ai_rel`) linking to egress, ipqs and check from the shell's metas (hidden without
  them), in all ten languages; no new pages.

## Embedded in the checkup

- **The JSONP frame allows the checkup as an ancestor.** `frame-ancestors 'self'` on `/assets/jsonp` is checked
  against every ancestor, and inside the checkup the chain is `check.1ms.dog → unlock.1ms.dog → /assets/jsonp`:
  'self' matched the page but not the checkup, so both JSONP probes (BBC iPlayer, Tencent Video) failed in embed mode
  and the checkup marked the tool stopped. The frame now uses the list the shell gives the page, plus 'self':
  `'self' https://check.1ms.dog https://web.telegram.org`. It is opened with `sandbox="allow-scripts"` (opaque
  origin), so those ancestors gain no access by being allowed to frame it. (2026-11-12)
