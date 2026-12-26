---
title: "How to Fix a Missing Offline Manifest in a SvelteKit Mobile App"
seoTitle: "SvelteKit Mobile App Offline Setup With Despia"
seoDescription: "Missing despia/local.json in your SvelteKit mobile app build? Generate the offline manifest after adapter-static runs and check the files before launch."
datePublished: 2026-12-26T05:26:29.718Z
cuid: cmy3z8gv6000002mfc3so51pd
slug: sveltekit-mobile-app-offline
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5d9339da-0a7c-478f-adc2-f232757cda07.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/5d9339da-0a7c-478f-adc2-f232757cda07.png
tags: javascript, svelte, vite, sveltekit

---

Your SvelteKit build finished successfully. Despia Local Server still can’t find `/despia/local.json`. Before you rebuild the mobile app, check **which directory contains the manifest**.

In our test, the file existed under `.svelte-kit`. We were deploying `build`. Generating the manifest after the static adapter finished put it in the directory that actually shipped.

## Can my SvelteKit app run offline?

[Despia Local Server](https://setup.despia.com/local-server/introduction) can serve downloaded frontend assets from the device. Your build needs a usable HTML entry and the files it loads. A server endpoint that returns live account data still needs a connection unless you provide an offline path for that data.

This guide is for a static SvelteKit deployment. If each request depends on a server to render personalized HTML, review [Local Server versus a service worker](https://blog.despia.com/despia-offline-not-working-local-server-vs-pwa) before changing adapters.

## Where did SvelteKit put the manifest?

We used a one-page site with a prerendered root route and [SvelteKit’s static adapter](https://svelte.dev/docs/kit/adapter-static). The versions were SvelteKit 3.7.0, `@sveltejs/adapter-static` 4.0.2, Vite 8.4.6 and `@despia/local` 1.0.9 on Node 24.12.0.

Our first build used the [Despia SvelteKit integration](https://setup.despia.com/local-server/reference) with `despiaLocalSvelteKit({ entryHtml: 'index.html' })` after the SvelteKit plugin. From the project directory, we checked both the intermediate output and the deployable site.

```bash
npm run build
find .svelte-kit build -name local.json
ls build/index.html
```

| File | First build | After the fix |
| --- | --- | --- |
| `build/index.html` | Present | Present |
| `build/despia/local.json` | Missing | Present |

On the first run, `find` returned `.svelte-kit/despia/local.json`. If the manifest is already in the folder you deploy and its contents are current, skip the configuration change and go straight to verification.

## Generate the file after the static build

For this project we kept the existing SvelteKit plugin and static adapter. We removed the Despia Vite plugin registration and its import so only one step would write the manifest. We then used the [documented Despia CLI](https://setup.despia.com/local-server/reference) against the finished output.

Install the build dependency if your project doesn’t have it.

```bash
npm install --save-dev @despia/local
```

Add the `postbuild` entry to the existing `scripts` object in `package.json`. Here is the relevant part of our test project.

```json
{
  "scripts": {
    "build": "vite build",
    "postbuild": "despia-local build index.html"
  }
}
```

Keep your other scripts. If you already have a postbuild step that copies assets, run the manifest command after those files arrive. Substitute your actual output folder and HTML entry if they differ.

Run `npm run build`. NPM runs the [matching postbuild script](https://docs.npmjs.com/cli/v11/using-npm/scripts/) when lifecycle scripts are enabled. A host that runs `vite build` directly skips that NPM step. Check the deployment log for `despia-local build index.html`.

## Check every listed file before you deploy

Run this from the project root in a shell that supports here documents. It checks the entry and every listed asset against the folder you intend to upload.

```bash
node --input-type=module <<'NODE'
import assert from 'node:assert/strict'
import { readFileSync, statSync } from 'node:fs'
import { join } from 'node:path'

const root = 'build'
const manifest = JSON.parse(readFileSync(join(root, 'despia/local.json'), 'utf8'))
const { entry, assets } = manifest
assert.equal(entry, '/index.html')
assert.ok(Array.isArray(assets))
assert.ok(assets.includes(entry))
for (const asset of assets) {
  assert.ok(statSync(join(root, asset)).isFile(), asset)
}
console.log(entry, assets.length, 'files verified')
NODE
```

Our one-page fixture printed `/index.html 13 files verified`. Your count will vary. The CLI in our test printed `Included undefined assets` even though the JSON contained 13 paths. Reading the file resolved that ambiguity.

## What should I test on the phone?

Publish the contents of the output directory. Open `/despia/local.json` on the same origin your Despia build uses. A host can return a fallback HTML page with a successful HTTP status, so check that the response is JSON and open one of the listed JavaScript paths.

Our test covered the production build and local files. For the device test, let the installed app load online first. Disable networking, close the app and reopen it. Check the initial screen and a second route separately. If the shell opens but account data is missing, inspect the network request before changing the manifest again.

[Set up your SvelteKit project in Despia](https://despia.com/) and repeat that test with the routes your customers need offline.
