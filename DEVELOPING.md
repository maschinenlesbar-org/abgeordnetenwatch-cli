# Developing

`abgeordnetenwatch-cli` is a small, dependency-light TypeScript package: a typed
API client plus a [commander](https://github.com/tj/commander.js)-based CLI.
The only runtime dependency is `commander`; everything else (HTTP, retries,
JSON) is built on Node's standard library.

## Library usage

The CLI package is also the library: its entry re-exports the API client. It is ESM only
(`import`, not `require`), and its types need `@types/node`.

```ts
import {
  AbgeordnetenwatchClient,
  AwApiError,
  AwNetworkError,
  AwValidationError,
} from "@maschinenlesbar.org/abgeordnetenwatch-cli";

const client = new AbgeordnetenwatchClient({
  userAgent: "my-app/1.0 (contact@example.org)", // appreciated by the provider
  timeoutMs: 15_000,
});

// A page of a collection: filters (with an optional [operator]), sorting, paging.
const page = await client.list("politicians", {
  filters: { "last_name[cn]": "Scholz", first_name: "Olaf" },
  sortBy: "last_name",
  sortDirection: "asc",
  rangeEnd: 10, // page size, honoured up to 1000
});
console.log(page.meta.result.total, page.data.map((p) => p.label));

// One record, and the true number of matches.
const party = await client.get("parties", 2);
const women = await client.count("politicians", { filters: { sex: "f" } });
console.log(party.data.label, women);

try {
  await client.get("parties", 999999);
} catch (err) {
  if (err instanceof AwApiError) console.error(err.status, err.detail); // the API answers 500 for a missing id
  else if (err instanceof AwNetworkError) console.error(err.message); // timeout, refused, DNS, size cap
  else if (err instanceof AwValidationError) console.error(err.message); // rejected before any request
  else throw err;
}
```

`list()` returns the `{ meta, data }` envelope (`data` an array), `get()` the envelope of one
record (`data` an object), `count()` the number of matches, `page()` one page as `{ total, data }`
with the total checked like `count()`'s (a total that is no whole number from 0 up, or smaller than
the page reaches, is an `AwParseError`; `list()` passes the envelope on as it came). The collection names are
`ENTITY_COLLECTIONS`; the filters, operators and paging rules are the CLI's (see the README and
[Input validation](#input-validation)), and every input is checked before any request. Every
option may be omitted or given as `undefined`, which means the same (the default).

### Client options

```ts
new AbgeordnetenwatchClient({
  baseUrl: "https://www.abgeordnetenwatch.de", // a mirror; userinfo goes out as Basic auth
  timeoutMs: 30_000, // the whole exchange; 0 disables
  maxRetries: 2, // 429/503 and reset connections, 0..10
  retryDelayMs: 1_000, // linear backoff step, or the server's Retry-After when longer
  maxRedirects: 5,
  maxResponseBytes: 100 * 1024 * 1024, // 0 = unlimited
  userAgent: "my-app/1.0",
  headers: { "X-Request-Id": "abc" },
  onRetry: (event) => console.warn(event), // once per retry, before the wait
  onWarning: (message) => console.warn(message), // an answer delivered changed (U+FFFD), see below
  bigIntegerKeys: new Set(["_version_"]), // members whose numbers arrive as exact strings (none by default)
  transport: customTransport, // (HttpRequest) => Promise<HttpResponse>
});
```

## Layout

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         private workspace manifest: no version, never packed
apps/cli/            @maschinenlesbar.org/abgeordnetenwatch-cli — the published package
  package.json       its version, bin, files (no workspace package in dependencies)
  src/index.ts       library entry: re-exports @maschinenlesbar.org/abgeordnetenwatch-client
  src/cli/           the CLI (below)
  test/              CLI tests and every conformance-*.test.ts
packages/client/     @maschinenlesbar.org/abgeordnetenwatch-client — private, shipped inside the CLI's tarball
  src/               the API client (below)
  test/              tests that only touch the client, + the transport helpers
tools/pack/          prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       version bump + commit + tag (npm run bump)
tools/sbom/          the CycloneDX SBOM tool, own lockfile (release.yml's sbom job only)
tsconfig.docs.json   TypeDoc only: the package entry, with the client read from its sources
openapi.yaml         full OpenAPI 3.0.3 description of the upstream API
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { AbgeordnetenwatchClient } from
  "@maschinenlesbar.org/abgeordnetenwatch-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/abgeordnetenwatch-client/internal/engine`) for
  what the CLI needs beyond that; `"./test/*"` reaches the client's test helpers from the
  CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`.** The root has none; a plain
  `npm version` at the root is refused. Release with `npm run bump -- <patch|minor|major>`,
  which bumps the app, commits (the bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    http.ts      Node http/https transport (swappable for tests)
    engine.ts    request engine: URL building, retries (429/503), redirects, JSON decode
    query.ts     dependency-free query-string builder
    errors.ts    AwError / AwApiError / AwNetworkError / AwParseError / AwValidationError
    validate.ts  Problem rules + assertValid (input checks shared with the CLI)
    types.ts     envelope + entity types, the ENTITY_COLLECTIONS list
    client.ts    AbgeordnetenwatchClient — generic list/get/count over a collection
    index.ts     the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    index.ts     #! bin shim → run()
    run.ts       argv → exit code, error→exit-code mapping
    program.ts   commander program assembly (+ global options)
    shared.ts    option parsers, filter parser, global-option resolver, JSON renderer
    io.ts        injectable IO + deps seam, the logger and the clock
    log.ts       the stderr log: records with ts, level, topic; --log-format text|jsonl
    commands/
      entities.ts  list / get / count / entities
```

## The client is generic

The upstream API is uniform: one `{ meta, data }` envelope, every entity
collection supporting list + detail with the same `range_*` / `sort_*` / field
filter parameters. So the client exposes `list(collection, params)`,
`get(collection, id)` and `count(collection, params)` rather than 18
near-identical method pairs. The authoritative collection list is
`ENTITY_COLLECTIONS` in `packages/client/src/types.ts`; the CLI validates the `<entity>`
argument against it.

The client checks the envelope of every 2xx response: an object with a `meta`
object, `data` an array (`list`) or an object (`get`), and for `count` a
non-negative integer `meta.result.total`. Anything else raises `AwParseError`
(`GET <url>: unexpected response shape: expected ...`). So does an envelope whose
`meta.status` is present and not `ok`, whatever the HTTP status (`GET <url>: error envelope in a
2xx answer: <meta.status_message>`); printed as data, its empty `data` used to read as
"none found" (`count` 0, exit 0). The records themselves are passed through unchecked, with one
exception: a number JSON.parse cannot carry exactly (`1e400`, which became `null`; one past
2^53 that it rounds, in any form: `12345678901234567890`, `12345678901234567890.0`,
`9007199254740993e0`, `9007199254740992.5`; a non-zero one too small for a double, `1e-400`,
which became `0`; or a subnormal one, below the smallest normal double 2.2250738585072014e-308,
that does not print as written: `3e-324` became `5e-324`, while `5e-324` and `1e-310` pass) raises `AwParseError`
(`GET <url>: the number … cannot be represented exactly.`) rather
than print a changed value; below 2^53 and above the subnormal range a decimal fraction keeps a
double's usual precision.
A member named in the engine option `bigIntegerKeys` (none by default: this API sends no number
past 2^53) is the exception: its number is delivered as its exact literal, as a JSON string,
whatever its size (`scanNumbers`, one linear pass that also does the check above).
Text is never changed silently either: bytes that aren't valid in the answer's charset and lone
surrogates written as JSON escapes (`\ud800`) become U+FFFD (the result is well-formed, so `jq`
reads the CLI's output), and `onWarning` gets one message naming the count and the request; the
CLI logs it as a `WARN` record of `abgeordnetenwatch.api`. One bad character never sinks a whole
answer.
Every error about an answer names the request, `GET <url>: …`, with the whole URL (query
included, userinfo redacted, `describeUrl`), like a network error does: a Content-Type other
than JSON (`unexpected Content-Type "…" (expected JSON)`), an unknown charset, an empty body, a
body that is not JSON, a lossy number, a wrong shape and an error envelope.
A body too large to become one string (512 MB and more, possible only with
`maxResponseBytes: 0` or `--max-response-bytes 0`) is an `AwParseError`, `GET <url>: the answer
is too large to read as text (N bytes; the longest string is 536870888 characters).` (ERROR record
of `abgeordnetenwatch.api`, exit 1), not a plain `Error` ("Unexpected error" in the CLI); an error
status with such a body keeps its `AwApiError`, without the body.
Past 2^53 the check compares the number as printed (`String(value)`, the shortest decimal that
reads back as the same double) with the number as written: `12345678901234567890` prints as
`12345678901234567000` and is refused, while `1e23` or `1.7976931348623157E308` (a double a
server printed in its own shortest form) print as the same number and pass.

## Input validation

The library owns every rule about what a request may contain, and checks it before
sending anything. A rule is a pure `Problem` function in `packages/client/src/validate.ts` (or next
to the parameter it checks): it returns the reason a value is invalid, or `undefined`.
Client methods enforce it with `assertValid(name, value, problem)`, which throws
`AwValidationError` (a subclass of `AwError`) with the message `Invalid <name>: <reason>`. A
message that quotes the refused value shows it visibly (`describeValue`: JSON-quoted, userinfo
redacted, cut at 200 characters, and DEL, C1, U+2028/2029 and every format character such as a
zero-width space or a bidi override escaped, `"a\u200bb"`), and so does commander's own echo of a
rejected argument (`escapeCommanderError` in `run.ts`);
methods that return a promise reject with it, and no request is sent. The CLI's
commander parsers call the same functions and turn the reason into a usage error, and
`run.ts` maps an `AwValidationError` raised inside an action to exit 2 as well, logged as
an `ERROR` record of `abgeordnetenwatch.cli`. So the CLI and the library reject the same inputs, and
`apps/cli/test/helpers.ts`'s `parity()` checks that: it runs one input through `run()` and through
the library on one recording mock transport and returns both outcomes.

What the library rejects with `AwValidationError`:

- **Arguments of the wrong type**: a collection outside `ENTITY_COLLECTIONS` (`list`,
  `get`, `count`), a `params` that is not an object (`assertParams`; `count("parties",
  5)` used to send a request) and `filters` that are not an object.
- **The kit's value rules** (`validate.ts`, exported): `textProblem`/`normalizeText` for free
  text, `tokenProblem`/`normalizeToken` for ids, codes, enums and sort keys, and
  `splitList`/`listProblem` for comma lists (this CLI has none). A value that holds nothing but
  whitespace, control and format characters and combining marks is blank.
- **Entity ids** (`get`): anything but a positive integer, as a number or a string of
  ASCII digits (`entityIdProblem`). `0` and `""` would fetch the whole collection, and
  `" 2 "`, `"abc"`, `-1` or `1.5` a generic HTTP 500. `normalizeEntityId` drops leading
  zeros, because the API looks the id up as a string (`0002` was "no such entity").
- **Filters** (`list`, `count`; `packages/client/src/filters.ts`, `validateFilters`): a blank key or
  value, a key that is not a field name with at most one bracket operator (`FILTER_KEY`),
  an operator outside `FILTER_OPERATORS`, a paging or sorting name
  (`RESERVED_FILTER_FIELDS`: `range_start`, `range_end`, `sort_by`, `sort_direction`)
  and a plain key next to a bracket key on the same field. The API drops such a filter
  silently and returns the unfiltered (or partly filtered) set as a success. Also the
  names `__proto__`, `constructor` and `prototype` (`FORBIDDEN_FILTER_FIELDS`; assigning
  `__proto__` to a plain object set the prototype, so the filter vanished from the
  request), and a value that is not one string, finite number or boolean
  (`filterValueProblem`: an array went out as repeated keys, of which the API keeps
  one, `NaN` and objects as text). A text value goes through `textProblem` (`filterTextProblem`)
  and is sent as `normalizeText` (trimmed, NFC): refused when it is blank or holds only
  invisible characters and combining marks, a lone surrogate, a control character other than
  TAB/LF/CR or a format character other than ZWNJ/ZWJ (a zero-width space before a name
  matched nothing, with exit 0). An ordinary unknown field is sent: the API rejects it
  itself with HTTP 500 ("The following parameter(s) are not valid: …").
- **Parameter keys** (`list`, `count`; `assertKnownListParams`): a key outside
  `LIST_PARAM_KEYS` (`filters`, `rangeStart`, `rangeEnd`, `sortBy`, `sortDirection`). A
  misspelled `filter` or a wire name such as `range_end` used to be ignored. The CLI makes
  a repeated single-value option a usage error (`forbidRepeatedOptions`). The CLI
  keeps only what argv needs on top: the split at the first `=` and the check for an
  exact repeated key.
- **Paging and sorting** (`list`, `count`; `validateListParams`): `rangeStart` and
  `rangeEnd` that are not non-negative safe integers (`rangeProblem`), a `sortBy` that is no
  token (`tokenProblem`: blank, invisible, control or half characters) or, trimmed, no field
  name (`sortByProblem`; it is sent as `normalizeToken`, so `"last_name "` sorts by `last_name`
  where it used to be an HTTP 500 that hid the space), a `sortDirection` other than `asc`/`desc` (`SORT_DIRECTIONS`,
  `sortDirectionProblem`) and a `sortDirection` without `sortBy` (`sortPairProblem`; the
  API answers it with HTTP 500). The CLI keeps the argv-to-number parsing
  (`parseIntArg`) and words the pair rule with its flag names.
- **Header values** (constructor; `headerValueProblem`, `headerNameProblem`): a
  `userAgent` or `headers` value that is blank, contains a control character other than
  tab (CR/LF would inject a header), DEL or a character above U+00FF, and a `headers`
  name that is not an HTTP token. Only an absent `userAgent` selects the default
  `abgeordnetenwatch-cli`. The default transport also turns any header Node refuses into
  an `AwNetworkError` instead of a raw `TypeError`.
- **Base URL** (constructor; `baseUrlProblem`): anything but an absolute `http:`/`https:`
  URL, one with a query or fragment, one with surrounding whitespace and one whose user
  name or password has a `%` that doesn't start an escape (write a literal `%` as `%25`;
  the engine percent-decodes the userinfo for the Authorization header). All of them are
  configuration errors, so the class is `AwValidationError`, never `AwNetworkError`
  (which a caller may retry as transient). See the networking policy below.

## Scripts

Node.js 22.12 or later (`engines`; commander 15 needs it). CI (`ci.yml`) type-checks, builds
and tests on Node 22/24/26, then packs the real tarball, checks the pack left nothing behind,
installs it globally with the registry out of reach and runs the bin. `release.yml` (on a
`v*` tag, made by `npm run bump`) runs three jobs. **pack** (read-only) verifies the tag
against `apps/cli/package.json`, tests, runs `npm pack --workspace apps/cli` and records the
tarball's and the notes' sha256 as job outputs. **sbom** (read-only) writes the two SBOMs
(scoped to the `apps/cli` workspace) with the CycloneDX tool from the lockfile-pinned
`tools/sbom/` (`npm ci --ignore-scripts --prefix tools/sbom`, run from its `node_modules/.bin`,
never `npx`). **release**, the only job with `contents: write`, downloads both artifacts,
checks them against the pack job's digests and creates the GitHub Release with `gh`. So no
third-party code runs where the tarball is built or where the write token is. To update the
tool, change its version in `tools/sbom/package.json` and run
`npm install --package-lock-only --ignore-scripts` there; don't chain its install into an npm
script (the `tools/docs` rule). `publish.yml` runs `npm publish --workspace apps/cli`.

```bash
npm run build       # compiles every workspace (tsc -b) to its dist/
npm test            # build, then run node:test over each workspace's dist/test
npm run coverage    # the same tests in one run, with a coverage report
npm run typecheck   # tsc -b over every workspace, as build
npm run docs        # typedoc → out/ (first: npm ci --prefix tools/docs)
npm start -- --help # run the CLI from source build (node apps/cli/dist/src/cli/index.js)
npm run bump -- <patch|minor|major>  # bump apps/cli, commit, tag vX.Y.Z
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

## Tests

The client's tests are in `packages/client/test/` (`query`, `filters`, `http`, `engine`,
`retry-hook`, `client`, `types`), everything that drives the CLI is in `apps/cli/test/`.

- **Unit tests** inject a mock transport (`packages/client/test/helpers.ts`, which
  `apps/cli/test/helpers.ts` re-exports next to the CLI's own helpers) — no network.
- **`http.test.ts`** exercises the real transport against an ephemeral local
  `http.createServer` (redirects, JSON parsing, protocol guard).
- **`types.test.ts`** compiles a consumer file with `exactOptionalPropertyTypes` against the
  built declarations (it starts `tsc`, so it gets 30 s): every option field takes `undefined`,
  which the runtime treats as omitted.
- **`cli.test.ts`** drives `run()` with a stub client and capturing IO, asserting
  on output and exit codes.
- **`log.test.ts`** tests the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`); the CLI-level checks are P23's.
- **`conformance-p*.test.ts`** are the shared checks of the 2026-10-05 fix plan, the
  same files in every maschinenlesbar.org CLI with only an adapter block at the top:
  P1 CLI redaction, P2 library redaction, P3 redirect credentials, P4 base-URL
  validation (its P19 case is skipped: this CLI reads no environment variable), P5 the
  transport contract, P6 the retry policy, P7 pipes and exit codes (runs the built bin),
  P8/P9/P13 charset, envelopes and error classes, P10 strict filters and parameters,
  P20 the stderr warning for a plain-`http:` base URL (its env-variable and other-secret
  cases are skipped: this CLI reads no environment variable and sends no key), P21 the
  README's relative links (README.md ships to npmjs.com, so a link to a document the
  `files` allowlist leaves out must be an absolute GitHub URL), P23 the log records on
  stderr and `--log-format`, P24 the input corpus (a text filter value goes out trimmed and
  NFC or is refused, an entity id, the sort key and the sort direction canonical or refused,
  blank, invisible, control and half characters refused and shown escaped, the same on the CLI
  and in the library), P25 the response corpus (a number a double can't carry exactly, and an empty
  answer, are errors), P27 big and odd answers (printed, or refused in one ERROR record, within
memory, an answer in millions of one-byte chunks too; lone surrogates and invalid bytes
replaced, with a WARN), and P26 output integrity in
its stdout case only (stdout redirected to a file and cut short by a file-size limit is exit 1
with an ERROR record, never exit 0; the `-o` cases are left out: this CLI has no `-o`).
  P28–P31 are the security audit's (2026-10-27): P28 hostile error answers (the number scan
  and the cleaning of server text linear and memory-bounded; the base URL's credentials
  scrubbed from decoded text, a quoted 2xx error envelope and a redirect's Location), P29
  base-URL credentials (a token userinfo scrubbed, a backslash or a mangled scheme refused,
  requests to the parsed host, linear stdout redaction), P30 output links (all skipped,
  `HAS_OUTPUT_OPTION = false`: this CLI has no `-o`; its adapter stands in for the io.ts
  exports it names) and P31 the release pipeline (`release.yml` and the locked
  `tools/sbom/`, read as text).
  They use mock transports or local servers only, never the live API.

## Notes from the live API (2026-06)

- `range_end` is a **page size**, not an absolute index. The API honours it up to
  **1000**; a value above 1000 is ignored and it falls back to the default of 100.
- A **missing id returns HTTP 500** (not 404), with the reason in
  `meta.status_message`; an invalid filter operator also returns 500.
- Filter operators: `eq, ne, gt, gte, lt, lte, cn, sw` (`in`, `ct` are rejected).
- `firstPublicationDate`-style timestamps and most fields are nullable — see
  `openapi.yaml`, which was reconstructed by probing the live API.

## Networking policy (engine.ts)

- **Redirects are followed** (up to `maxRedirects`, default **5**). abgeordnetenwatch
  301-redirects a collection path without its trailing slash (`/api/v2` ->
  `/api/v2/`), so following them is required for the client to work. Only 301, 302,
  303, 307 and 308 are followed. Any other 3xx (300, 304, 305), one with a missing or
  malformed `Location`, one past the limit, and one whose `Location` echoes the base URL's
  credentials (the forms the engine scrubs, raw or percent-encoded, in its path or query)
  surface as an `AwApiError` whose message and `location` field name the target, those
  credentials scrubbed from the `Location` before it is resolved:
  `HTTP 302 for GET <url>: redirect to <target> not followed` (or
  `redirect not followed (no Location header)`).
- **Caller headers are stripped on a cross-origin redirect.** If a redirect
  target's origin (scheme + host + port) differs from the current one —
  including a same-host `https:` -> `http:` downgrade — every header passed in
  `headers` is dropped before the next hop; only the engine's own `Accept` and
  `User-Agent` go along. So no credential (`Authorization`, `Proxy-Authorization`,
  `Cookie`, `X-API-Key`, `X-Auth-Token`, ...) leaks to an arbitrary host named in
  `Location`, nor crosses the wire in cleartext. (This API needs no auth; the guard
  matters for headers added for a proxy or mirror.) It holds as long as the transport
  leaves redirects to the engine: every request carries `redirect: "manual"`
  (`HttpRequest.redirect`, which a fetch transport passes on), and a response whose
  `HttpResponse.url` lies on another origin (a transport that followed a redirect
  itself) is rejected as an `AwNetworkError`. A custom transport that follows
  redirects silently and doesn't report `url` is outside the engine's reach.
- **Base-URL credentials go to their own origin only.** The userinfo of a base URL
  (`https://user:pw@mirror/`) never reaches the transport in the URL: the engine sends
  it as an `Authorization: Basic` header per hop (a caller's own `Authorization` header
  wins). A redirect to the same origin, with a relative or an absolute `Location`, keeps
  it; one that crosses an origin boundary drops it, and a `401`/`403` from the target
  then says so ("the server redirected http→https, which dropped the credentials; use an
  https base URL"). Userinfo in a `Location` is never used.
- **Transient `429`/`503` are retried** up to `maxRetries` (default 2; the CLI's
  `--max-retries` accepts 0..10). Each retry waits the linear backoff
  (`retryDelayMs * attempt`, default 1 s then 2 s), or a `Retry-After` header
  (delta-seconds or an IMF-fixdate HTTP-date, parsed strictly by the exported
  `parseRetryAfter`) when that is longer: the header can lengthen a wait, never shorten
  it, so `Retry-After: 0` or a past date can't turn the retries into a burst. A
  `Retry-After` above `MAX_RETRY_AFTER_MS` (30 s) is not retried at all: the error
  surfaces at once, names the requested wait (`the server asked to retry after 120 s,
  longer than the 30 s the client waits; not retried`) and carries it as
  `AwApiError.retryAfterMs`, and the CLI's hint says to wait that long instead of
  pointing at `--max-retries`. After spent retries the message ends `(after N retries)`
  (`AwApiError.retries`). A malformed `Retry-After` (`-1`, `1.5`, other date formats)
  is ignored. The live API answers a burst with `429` and no `Retry-After`
  for about 1–2 s, so a shorter default (it was 200 ms) failed back-to-back runs. A GET
  whose connection was reset (`ECONNRESET`, `EPIPE`, `ECONNABORTED`, undici's
  `UND_ERR_SOCKET`, anywhere in the error's `cause` chain; `isTransientNetworkError`) is
  retried the same number of times, after `retryDelayMs * attempt`; a refused
  connection, a DNS failure or a timeout is not. When a reset ends the request, the
  `AwNetworkError` names it like an API error does (`GET <url> failed: socket hang up (after 2
  retries)`), with the transport's error as its `cause`. So does every other network failure:
  a timeout (the transport's or the engine's deadline), the size cap, a refused connection, a DNS
  failure (`GET <url> failed: Request timed out after 500ms`, `… failed: connect ECONNREFUSED …`).
  Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
  `{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
  redacted) `}`) is called once per retry right before the sleep, never when there is none, and
  a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
  `abgeordnetenwatch.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host
  only, whole seconds, ms under 1 s). Tests: `packages/client/test/retry-hook.test.ts`, `apps/cli/test/retry-log.test.ts`.
- **The transport contract is enforced by the engine.** `timeoutMs` and
  `maxResponseBytes` hold for every transport, not only the built-in one: the engine
  runs each transport call under the overall deadline (it passes an `AbortSignal` in
  `HttpRequest.signal`, with the timeout error as its reason, which the built-in transport
  honours and a fetch transport should pass on, and rejects at the deadline either way) and
  checks the size of the body it gets back (the message names `maxResponseBytes` and
  `--max-response-bytes`). The built-in transport stops with the signal's reason; for a signal
  some other caller aborted (the MCP server's tool call: its deadline, a cancellation) it says
  "Request aborted by its caller before it finished", never a timeout it didn't have.
  The built-in transport joins the body's chunks as they arrive (every 1024 chunks or
  64 KiB), so the memory it holds follows the bytes, not the number of chunks a server
  sends: one Buffer per one-byte chunk took about 210 bytes of heap per byte.
  Response headers are read in any case and from a `Headers` object or a `Map` too, so
  `Retry-After`, `Location` and `Content-Type` work with a fetch transport; the body may
  be a `Buffer`, any `ArrayBuffer` view (fetch's `Uint8Array`) or an `ArrayBuffer`.
  Whatever a transport throws, and a response without a valid status, headers object
  or body, becomes an `AwNetworkError`. A redirect to a scheme other than
  `http:`/`https:` is refused before the transport is called.
- **Numeric engine options are validated.** `timeoutMs` (0..2^31-1), `maxRetries`
  (0..`MAX_RETRIES`, 10), `retryDelayMs` (0..30 000), `maxRedirects` (0..20) and
  `maxResponseBytes` (0..`Number.MAX_SAFE_INTEGER`) must be integers in range; anything
  else throws `AwValidationError` (`Invalid option timeoutMs: expected an integer from 0
  to ...`) at construction, instead of a negative or NaN value silently disabling a
  limit. So does an options value that is not an object, a `transport` or `sleep` that
  is not a function, and `headers` that are not a plain object.
- **Server text in messages is cleaned and cut.** Whole terminal escape sequences (CSI, OSC
  and the other control strings), then every C0 control but the whitespace ones, DEL, C1 and
  every format character (Cf: bidi controls, zero-width characters, soft hyphen, BOM) are
  removed from server text before it goes into a message, and every run of whitespace becomes
  one space (`sanitizeServerText`: an error `detail`, an error envelope's message, a
  Content-Type, a charset, a redirect target, a transport's reason), so the record's escaping
  never shows a server's ESC as `\u001b` either: it is gone. It reads at most the first
  16 384 characters of the text, and each step is a linear regex replace, so a hostile 16 MB
  error body costs neither seconds nor the heap. The engine's other passes over a whole answer
  (the lone-surrogate repair, the number scan) build their result in a `TextBuilder`, joined
  in batches, never one string piece per repair. An API error's
  `detail` (`meta.status_message`, `detail` or `message` of the body) is cut at 500 characters (`MAX_MESSAGE_TEXT`,
  `cutForMessage`, which counts code points) in the message; `AwApiError.body` keeps the
  whole body. A long URL in a message is cut in the middle, never inside a surrogate pair
  (`cutText`), so the message stays well-formed. Any other value an own message quotes
  from a server answer or the user's input (a redirect target, a Content-Type or charset,
  an id, an entity name, a filter key, operator or value, a parameter name) is cut at
  `MAX_QUOTED_LENGTH` (200, `cutForMessage`; `quoteValue` redacts a value's userinfo
  before the cut), so `err.message` stays bounded for a library caller. `cutForMessage`
  and `MAX_MESSAGE_TEXT` live in `errors.ts` and are re-exported from `engine.ts`.
- **Only `http:`/`https:` base URLs are accepted** — one rule, `baseUrlProblem`, checked
  by `--base-url` at parse time (a usage error) and by the engine constructor on the raw
  value, before it strips trailing slashes (the exported `assertValidBaseUrl`); the
  transport re-checks the scheme per request. A base URL with a query (`?`) or fragment
  (`#`) is rejected too, because paths are appended to it as a string and either would
  swallow every request path, and so is one with surrounding whitespace, which
  `new URL()` would trim silently (`"https://h/ "` requested `/%20/api/v2/...`). So is a
  backslash (WHATWG reads it as `/` in an http(s) URL, so `https://u:pw@a.example\@b.example`
  is a.example, while a reading of the text would see b.example) and a scheme not followed by
  `//` and the host (`http:host`, `http:/host`, `http:///host`, which WHATWG repairs silently
  into `http://host`): `Expected an absolute http(s) URL ("https://" and the host).`. The
  engine requests the base URL as WHATWG parses it (host lower-cased, a default port dropped,
  the path percent-encoded where WHATWG does it), the reading every check makes; messages show
  that spelling, and a custom transport receives it. `credentialsIn` reads a userinfo as WHATWG
  does too: after any slashes and backslashes that follow a special scheme (`http:///u:pw@h`),
  ending at a backslash, so a refused value is never echoed with its password. A `%` in the userinfo that isn't an escape
  (`http://alice:100%@mirror`) is rejected the same way, as a usage error before any
  request, instead of a raw `URIError` when the Authorization header is built.
- **Plain `http:` gets a warning, not a refusal.** `cleartextProblem(baseUrl, secrets)`
  (engine, exported) returns one sentence naming the host (`url.host`, never the userinfo)
  and what travels unencrypted — the base URL's credentials when it carries userinfo — or
  `undefined` for `https:`, an unparseable URL and loopback hosts (`localhost`,
  `127.0.0.0/8`, `::1`). The CLI's `action()` wrapper (`shared.ts`, `warnOnCleartext`)
  logs it once per run as a `WARN` record of `abgeordnetenwatch.http` on stderr, after the options are parsed
  and before the first request; `--help`, `--version` and usage errors never get there.

- **Credentials never reach output.** Userinfo in the base URL
  (`https://user:secret@mirror/`) is allowed, but `redactUrl` (exported from
  [`errors.ts`](packages/client/src/errors.ts)) shows it as `***@` in every error message and in
  `AwApiError.url`, and library messages quote a rejected value through it. The CLI also
  redacts on output: `run.ts` (`redactionFor`, `withRedactedOutput`) takes the exact
  userinfo of every URL argument (`credentialsIn`, exported; a base URL is read as a URL however its scheme is typed,
`typedUrlCredentials`: missing, `alice:pw@host`, or mistyped, `http//alice:pw@host` with the
colon left out, whose userinfo is everything between the first slashes and the last `@`) and replaces it with `***` in
  everything it prints — commander's usage errors, which echo rejected values, an unknown
  command, a stray argument — so a password with spaces, quotes, `#`, `?` or `/` is caught
  as well as an ordinary one. Behind the exact strings, `redactUrlUserinfo`
  ([`errors.ts`](packages/client/src/errors.ts)) replaces any other `scheme://userinfo@` as a
  pattern backstop, in one linear pass however many URLs a text holds: the stdout of a run with
  credentials in argv goes through it, and a regex retried at every word start of a long
  `a.a.…` value in an answer took seconds to hours there. Only a URL with a scheme counts (a bare `a:b@c`
  is a filter value, a search text or a User-Agent as often as a credential), except as
  the `--base-url` value, where a `user:password@host` typed without its scheme is still a
  credential. It is found anywhere in an argument (`urlsWithin`, linear: each `://` found with indexOf,
  at most 64 URLs per argument), not only at its start: after
  a filter's `=`, padded (a value is sent trimmed), after a dash or inside a phrase; and its
  percent-encoded form with the `@` (`bob%3Apw%40`), as the request URL of an error record
  carries it, is replaced too. The log replaces it in each record's *message*, before the record is cut and
  escaped, and writes to the raw stderr: the frame (time, level, topic) is never touched,
  and a password with DEL, C1 or bidi characters is matched in its raw form. `redactUrl` falls back to the same text-based cut (`redactCredentials`,
  exported) for a value that doesn't parse as a URL. The engine keeps the base URL and
  the caller's `headers` in real `#private` fields, so `console.log(client)`,
  `util.inspect` and `JSON.stringify` never show them, and it scrubs the base URL's
  userinfo (raw, percent-decoded and as WHATWG writes it into the URL), and the forms a
  server echoes it back in (the `Basic` value, the decoded `user:password`, the password
  alone from 4 characters: `echoedCredentialForms`; in a userinfo without a password, a
  token, the user name is that secret, sent as Basic `TOKEN:`), from error bodies and details, a
  redirect `Location`, a custom transport's error text and the `cause` chain. A detail is
  scrubbed again once decoded, since a JSON escape (`s3cret\u002dpw`) hides the credential
  from the scrub of the body as sent; for the same reason `AwApiError.body` is, when the base
  URL has credentials and the body is JSON whose decoded text still holds one, the decoded
  JSON written again with them replaced (and `""` for such a body too deeply nested to write
  again). A value the client quotes from a 2xx answer (an error envelope's
  `meta.status_message`) goes through `RequestEngine.quoteServerValue`: scrubbed, cleaned,
  then cut, so a cut never leaves half a password. The CLI replaces the same forms:
  the `Basic` value and the pair on stdout and stderr, the password alone on stderr only,
  since it may well occur in the data. Whatever a custom transport
  throws reaches the caller as an `AwNetworkError` (`GET <url> failed: <reason>`, the
  original as `cause`).

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/abgeordnetenwatch-mcp` (bin
`abgeordnetenwatch-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (findPolitician, getVotingRecord, findPolls, getPollResult, getSideJobs; resolveMandate, readAll), with their traps built in. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the eight tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters; each tool's `source` the request its answer came from, with what a tool only learns while it runs, such as the resolved mandate, read from its answer), the instructions, the licence, the hints the server's messages give. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`AbgeordnetenwatchClient` as `Client`, `AwError` as `ClientError`, …, `apiBase`). This client is built without a login, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop of the client, which follows redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait (the official one: three concurrent calls in ~10 ms), so
nothing is worked around here (decision D5, `.reviews/2026-11-19-exploratory-containers/`).

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../abgeordnetenwatch-cli` (run in create-cli-template; `--check` lists the
drift). This repository was the pilot the kit was taken from (2026-11-19).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the
kit's `harness.ts`). The rules every server follows are the shared conformance tests
`conformance-m1-…` to `conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin,
stdio with the built bin, config, limiter, result shaping, drain, call errors, MCP.md,
credentials, the HTTP bearer token of `--auth-token-file`: `auth.ts`, required where `api.ts`
exports `HTTP_NEEDS_AUTH_TOKEN = true`, for an API called with a personal account), each with
an adapter block naming this repo's calls and mock answers (this API needs no credentials, so
the credentials tests are skipped); `tools.test.ts` holds this server's
own (the eight tools, the traps). The stdio tests start the built bin (30 s each). `tools/interop/` checks the built server against the official
client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28) in ci.yml's `interop` job;
it has its own lockfile and is never installed by the workspace, release or publish runs; the
calls it makes and the mock's answers are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5000:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5000/abgeordnetenwatch-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5000/abgeordnetenwatch-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/abgeordnetenwatch-cli` and `…/abgeordnetenwatch-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill.

## Website

The project website — <https://maschinenlesbar.org/abgeordnetenwatch-cli/> in English
and <https://maschinenlesbar.org/abgeordnetenwatch-cli/de/> in German — is built from
`site/` with [Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web
components and [Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the
TypeDoc API reference under `/api/`. Its content comes from this repository: the README intro
and quick start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`),
`Usage.md`, `GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill
examples in `EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are
`site/_config.yml` (which also says where the published manifest and the built program are:
`manifest: apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements);
the rest of `site/` is identical in every maschinenlesbar.org CLI. Its originals are in
`kit/` of the organisation website's repository (`maschinenlesbar-org.github.io`): change
them there and copy them into every CLI with `node kit/sync.mjs`. `site/kit.json` holds the
kit's version and the checksums; the site build stops if a shared file was edited here. When
the README intro changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/abgeordnetenwatch-cli/
```

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `abgeordnetenwatch.<area>`. `--log-format text` (the
default) writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, unexpected errors),
`api` (the API's answers: an error status, and the hints after it as `INFO`, a
malformed answer, an `AwParseError`: bad JSON, the wrong shape or content type, and a `WARN`
for an answer whose invalid text was replaced with U+FFFD), `http` (the
connection, the cleartext warning) and `output` (an `OutputError`: an answer nested too deeply
or too large to print, which `stringifyJson` tells apart and to which it adds "try --compact"
only when the compact form of that answer prints; an answer whose escaped form (`escapeControlChars`
writes DEL, C1 and the bidi controls as `\uXXXX`, six characters each, built in 64 Ki chunks)
would pass V8's longest string; and a failed or cut-short write to stdout: when stdout is a
regular file, `stdoutWriter` writes every byte with `writeSync` in a loop and turns EFBIG or
ENOSPC into stdout's `error`, which `handleOutputErrors` logs). Code logs through `logOf(deps)` and never writes
diagnostics with `io.err` directly. `run()` builds the logger from argv before commander
parses it (`logFormatFromArgv`, used only for the records of a parse error: the first
`--log-format` counts, and the value of one of the program's own value options is
skipped, as commander reads it; a `preAction` hook then sets the format commander parsed, so
`--user-agent --log-format=jsonl` logs text), so commander's own usage errors are records too: its `error: …` an ERROR of `cli` (a
`(Did you mean …?)` line joined to it), the help it shows after one an INFO record per
line, and the program run without a command (or `help <unknown name>`) an ERROR
"missing command: `abgeordnetenwatch <subcommand>`" before that help, so every failed run
has an ERROR record (`writeCommanderErr`). The log is built with the run's redaction
(`withRedactedOutput`), which replaces a secret in the message only, before it is
escaped: the frame is never touched, and a secret is kept out of the log in either format. `CliDeps.now` makes the
timestamps testable. stdout carries data only. A failed write to stdout other than a
closed pipe (`handleOutputErrors`, in the bin shim, outside `run()`) is an ERROR record of
`abgeordnetenwatch.output` (`Could not write to stdout: …`), in the format argv asks for
(`processLogger`). In a container the bin is PID 1, which ignores a signal nothing listens for
(`docker stop` waited 10 s, then killed): there, and only there, the shim's
`exitOnSignalsAsPid1` listens for SIGINT, SIGTERM and SIGHUP and exits 130, 143 or 129.
Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`) are WARN
records of `abgeordnetenwatch.cli` too: the bin shim installs `installWarningLog`, which
removes Node's default `warning` listener and logs `(node) <name>: <message>` through the
same logger. In `defaultDeps` a record waits for stdout (`stderrAfterStdout`): it is held
while stdout has a backlog and written, in order, once it is gone, so with `2>&1 |` and a
slow reader it never lands inside the data. Conformance test P23 checks all of this, and its body
is shared across the *-cli repos.
