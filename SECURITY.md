# Dependency review

The October 2026 review updates MCP SDK 1.30.0 to 1.32.1,
DOMPurify 3.4.15 to 3.4.17, http-cache-semantics 4.2.0 to 4.3.0,
Sharp 0.35.4 to 0.35.5, smol-toml 1.8.0 to 1.9.1 and
source-map-js 1.2.1 to 1.2.2.

The 31 October 2026 update moves Blume from 2.0.3 to 2.2.6, which brings
patched Astro, Vite, Zod, Hono, undici, body-parser, fast-uri, ip-address and
KaTeX releases on its own, so the overrides that pinned those are gone. The
overrides that remain:

- `@astrojs/react` gets Blume's own `@vitejs/plugin-react` 6.1.1. The 6.1.2
  release requires `oxc-transform-react` 0.152 while Blume and `@astrojs/react`
  require 0.145, a peer set npm cannot satisfy; without the pin npm's resolver
  never finishes. Retire it when Blume moves to a React plugin that agrees with
  `@astrojs/react` on `oxc-transform-react`.
- Typography's postcss-selector-parser 6.0.10 to 7.1.7 fixes
  [GHSA-rj75-hqrm-r3gf](https://github.com/advisories/GHSA-rj75-hqrm-r3gf).
  [The 7.0.0 breaking change](https://github.com/postcss/postcss-selector-parser/releases/tag/v7.0.0)
  makes insertions during iteration safe. No application parser calls need migration;
  the documentation build checks the Typography integration. Retire the override
  once Typography permits a patched parser itself.
- Vercel CLI configuration's zod 4.1.11 to 4.6.7 fixes
  [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5), and
  Vercel routing-utils' path-to-regexp 6.1.0 to 6.3.0 fixes
  [GHSA-9wv6-86v2-598j](https://github.com/advisories/GHSA-9wv6-86v2-598j).
- minimatch 11.0.3 everywhere fixes
  [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) and
  glob 14.0.3 fixes
  [GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4), both
  published on 30 October 2026 with no patched release inside the majors the
  tree asks for. Both sit under build tooling that the static site never runs
  for visitors; `npm run build` exercises them.
- The 5 December 2026 update moves the minimatch override to 11.0.10 for
  [GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w) and
  adds tar 8.1.3 for
  [GHSA-9239-v992-p74f](https://github.com/advisories/GHSA-9239-v992-p74f) and
  the other node-tar advisories fixed only in tar 8. `@mapbox/node-pre-gyp`,
  under Vercel's `@vercel/nft`, asks for tar 7; it is build tooling the static
  site never runs for visitors, and `npm run build` exercises it. Retire the
  tar override once node-pre-gyp permits tar 8. DOMPurify moves from 3.4.18 to
  3.5.1 for
  [GHSA-hrxw-jjj6-2g2j](https://github.com/advisories/GHSA-hrxw-jjj6-2g2j).

- The 28 December 2026 update moves the minimatch override to 11.0.28 and the
  tar override to 8.2.3 so those pins stay on the latest patched releases.

- The 23 December 2026 update pins domutils 2.8.0 and 3.2.2 to 4.1.2 for
  Blume's EPUB and SVG tooling. The [4.1.0 fixes](https://github.com/fb55/domutils/releases/tag/v4.1.0)
  cover all six traversal and feed advisories reported by CI. [4.1.2](https://github.com/fb55/domutils/releases/tag/v4.1.2)
  also requires the patched serializer, which changes some entity encodings.
  [3.0.0](https://github.com/fb55/domutils/releases/tag/v3.0.0) updates domhandler
  and dom-serializer, adds ESM and tightens TypeScript types.
  [4.0.0](https://github.com/fb55/domutils/releases/tag/v4.0.0) is ESM only.
  The [migration details](https://github.com/fb55/domutils/pull/2272) require
  Node 20.19 or newer and remove the deprecated findOneChild and domhandler
  re-exports. Use the package entry point and import node classes from domhandler
  directly. Cookie Docs has no direct imports. Use Node 22 as in CI, regenerate
  the lockfile, clean-install, run doctor and build the static site. No visitor
  runtime or pipeline changes are needed. Remove the override once the upstream
  consumers accept a patched version.

The dependency audit (`npm run audit:dependencies`) fails on any advisory.
The exception it carried for
[GHSA-hp3w-g68c-fv3c](https://github.com/advisories/GHSA-hp3w-g68c-fv3c)
(sprintf-js, reached through gray-matter's js-yaml 3) was removed after GitHub
withdrew that advisory on 22 October 2026.
