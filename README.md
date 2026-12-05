<div align="center">

<h1>@uiwwsw/workbox</h1>

<p>Offline fallback page for when your server is down: a generated service worker shows a pre-cached HTML outage page on network errors, timeouts and HTTP 5xx.</p>

<p>
<a href="https://www.npmjs.com/package/@uiwwsw/workbox"><img alt="npm version" src="https://img.shields.io/npm/v/@uiwwsw/workbox?style=flat-square"></a>
<a href="LICENSE"><img alt="license" src="https://img.shields.io/npm/l/@uiwwsw/workbox?style=flat-square"></a>
<a href="https://github.com/uiwwsw/workbox/actions/workflows/test.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/uiwwsw/workbox/test.yml?branch=main&style=flat-square"></a>
<img alt="node" src="https://img.shields.io/node/v/@uiwwsw/workbox?style=flat-square">
<img alt="dependencies: 0" src="https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square">
<img alt="not affiliated with Google Workbox" src="https://img.shields.io/badge/not%20affiliated%20with-Google%20Workbox-lightgrey?style=flat-square">
</p>

<p>
<a href="https://www.npmjs.com/package/@uiwwsw/workbox">npm</a> ·
<a href="https://github.com/uiwwsw/workbox/blob/main/docs/REFERENCE.md">Reference</a> ·
<a href="https://github.com/uiwwsw/workbox/issues">Issues</a> ·
<a href="README.ko.md">한국어</a>
</p>

</div>

**Not affiliated with Google Workbox (the `workbox-*` packages).** Not made or endorsed by Google; shares no code.

Offline fallback page for any website: this CLI generates a service worker that serves a pre-cached static HTML page (an outage or maintenance page) to returning visitors when the server fails, times out or returns HTTP 5xx. It needs no bundler and no dependencies, only one JSON config file.

## Why use it

- **Zero dependencies, no bundler.** One JSON config and the `outage-worker` command.
- **Covers server failures too.** Network errors, timeouts (8 s by default) and HTTP 5xx responses all show the outage page.
- **Caches only what you list.** The outage page and its assets; never app pages, API responses, cookies or signed-in content. 401, 403, 404, 429 and `/api` pass through.
- **Safe next to existing workers.** It refuses to register over another worker's scope, never forces `skipWaiting`, and leaves other caches alone.
- **Editing the outage page updates it.** A content hash in the cache name installs a fresh cache.

## What works now

- The `outage-worker` CLI writes the worker file from a JSON config.
- `createWorker`, `writeWorker`: Node API for build scripts.
- `registerOutageWorker()`: Browser registration; throws if another worker overlaps the scope.
- Fallback on network error, timeout (default 8000 ms), HTTP 5xx.
- Only the fallback HTML and listed `assets` are cached.
- 401, 403, 404, 429 and `/api` paths pass through.
- Zero runtime dependencies, TypeScript declarations included.

## Not done

- First visits are not covered; only visits after the worker is installed.
- No way to merge into an existing service worker.
- Cleared or evicted storage, disabled service workers and plain HTTP are not covered.
- No offline storage of pages that loaded normally.
- No handling of API errors inside loaded pages or client-side router transitions.
- No routing, caching strategies or precaching API.
- No attack protection.

## Install

```sh
npm install @uiwwsw/workbox
```

Requires Node.js 20 or newer.

`outage.config.json` (`public/unavailable.html` must exist):

```json
{
  "fallback": "/unavailable.html",
  "outDir": "public"
}
```

Run before the build:

```sh
npx outage-worker outage.config.json
```

Register from the browser entry point:

```js
import { registerOutageWorker } from '@uiwwsw/workbox/register';

registerOutageWorker().catch(console.error);
```

## Docs

[Reference](https://github.com/uiwwsw/workbox/blob/main/docs/REFERENCE.md): options, behavior, architecture, releases.

## License

MIT. See [LICENSE](LICENSE).