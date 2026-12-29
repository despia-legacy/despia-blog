---
title: "How to Add Despia to a Claude Code Mobile App in an NPM Monorepo"
seoTitle: "Claude Code Mobile App Setup in an NPM Monorepo"
seoDescription: "Building a Claude Code mobile app in a monorepo? Fix a Despia import that works locally but fails in deployment, then test native feedback in the client."
datePublished: 2026-12-26T05:26:19.270Z
cuid: cmy3z88tn000002nz1cide9zs
slug: claude-code-mobile-app-npm-workspaces
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/97b3fa39-6eb3-4e3f-be63-015f87f8935f.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/97b3fa39-6eb3-4e3f-be63-015f87f8935f.png
tags: javascript, npm, monorepo, claude-code

---

If Claude Code added `despia-native` to your web app and the import works locally, why would deployment still fail? In an NPM monorepo, the web client can find a package installed at the repository root even when its own `package.json` never mentions it.

That difference matters if your hosting service installs only the web client’s dependencies. We reproduced the failure with two workspaces and fixed it without changing the import.

With the SDK in the web package, [take your Claude Code project from its hosted URL to both stores](https://blog.despia.com/publish-claude-code-web-app-ios-android).

## Which package should own the Despia SDK?

Suppose you have a customer app in `apps/web` and an admin dashboard in `apps/admin`. You plan to load the customer app’s published URL in [Despia](https://despia.com/) for iOS and Android. Start with the package that imports the SDK. In this example, the Save button lives in `apps/web`.

If a shared package owns the import, inspect that package instead. And if your project has just one package, skip the workspace flags and follow the [Despia setup for Claude Code](https://setup.despia.com/platform-support/claude-code).

## What should I ask Claude Code to inspect?

Open the repository root and switch to [Claude Code’s plan mode](https://code.claude.com/docs/en/common-workflows). Give it a question it can answer from the files.

If you want Claude Code to check the SDK while it traces the import, run this optional [Despia Docs setup](https://setup.despia.com/mcp-server) in a terminal at the repository root before starting Claude Code.

```bash
claude mcp add --transport http despia-docs https://setup.despia.com/mcp
```

Use `/mcp` in Claude Code to check the connection. The documentation describes the SDK. Only your repository and hosting settings can tell Claude which workspace actually gets deployed.

> Use despia-docs if connected. Consult <https://setup.despia.com/platform-support/claude-code> for the SDK setup and <https://setup.despia.com/native-features/haptic-feedback> for the Save action.
>
> Find the Save button in the customer app and the package that owns it. Read the root and workspace manifests, the lockfile and the deployment configuration. Where is despia-native declared? Which directory does production install from? Cite the files you used. If the deployment root is only in a hosting dashboard, say what I need to check. Don’t edit anything yet.

Compare the answer with your host’s actual install and build commands. A deployment that installs the whole repository can behave differently from one that copies a single workspace.

## How can the import work when the dependency is missing?

Run these checks from the repository root, replacing the workspace paths with yours.

```bash
node -p "require.resolve('despia-native', { paths: ['./apps/web'] })"
npm pkg get dependencies.despia-native -w apps/web
npm pkg get dependencies.despia-native -w apps/admin
```

The first command checks [Node’s module resolution](https://nodejs.org/api/modules.html). The other two read the [workspace manifests](https://docs.npmjs.com/cli/v11/commands/npm-pkg/). A path under the root `node_modules` can be entirely normal. The important question is whether the importing package declares the dependency.

We tested Node 24.12.0, NPM 11.6.2 and `despia-native` 1.0.28. Both workspaces started with no dependencies.

| Test | Result |
| --- | --- |
| Install the SDK only at the root and resolve it from the web folder | Node found the root copy |
| Copy only the web manifest into an empty project outside the repository and try to resolve it | `MODULE_NOT_FOUND` |
| Declare the SDK in the web workspace, copy its manifest into a fresh project and install | Node resolved the installed SDK |

This isolates dependency resolution. It won’t reproduce an entire hosting platform or a build that depends on other private workspaces.

## Install Despia in the web workspace

For the [NPM workspace layout](https://docs.npmjs.com/cli/v11/using-npm/workspaces/) above, run the following from the root.

```bash
npm install despia-native -w apps/web
npm pkg get dependencies.despia-native -w apps/web
git diff -- apps/web/package.json apps/admin/package.json package.json package-lock.json
```

Our web package reported `"web": "^1.0.28"`. The admin package stayed unchanged. Review the root declaration separately because another package may still depend on it. Before deploying, run the same install and build that your host uses in a fresh checkout.

## Make the dependency check part of the build

Consider this reduced `apps/web/package.json` before the install. The customer app imports Despia, but this file has no dependency declaration for it.

```json
{
  "name": "customer-web",
  "private": true,
  "scripts": { "build": "vite build" },
  "dependencies": {}
}
```

After installing, look inside `dependencies` for the version range NPM wrote. Read it as `pkg.dependencies["despia-native"]`. With dot notation the hyphen would be interpreted as subtraction. Don't copy an arbitrary version from another project.

Save the following as `check-mobile.mjs` at the root beside `apps`. Run `node check-mobile.mjs` from that directory before your web build. It reads each manifest directly, so a package installed elsewhere cannot make this check pass.

```js
import { readFileSync } from 'node:fs'

const rows = []
for (const path of ['.', 'apps/web', 'apps/admin']) {
  const pkg = JSON.parse(readFileSync(path + '/package.json', 'utf8'))
  const direct = pkg.dependencies?.['despia-native']
  const dev = pkg.devDependencies?.['despia-native']
  rows.push({ path, name: pkg.name, direct: direct ?? '—', dev: dev ?? '—' })
  if (path === 'apps/web' && !direct) process.exitCode = 1
}
console.table(rows)
```

Adjust the list to match your repository. This example expects the web client to own the runtime dependency. A separate shared library that imports Despia may need its own declaration under your workspace policy.

| What the table shows | What to check next |
| --- | --- |
| Only the root has a direct entry | Run the workspace install and inspect its diff. |
| Web has only a development entry | Check whether deployment omits development packages. |
| Web has a direct entry but deployment fails | Check the lockfile, install directory and actual build logs. |

A passing check verifies the declaration. Follow it with `npm run build -w apps/web` and a deployment preview. That second step catches an invalid version, a broken import or a build configuration problem the table cannot see.

## Add native feedback to the existing Save action

In the client module that owns the action, import the SDK once.

```javascript
import despia from 'despia-native'
```

Inside the existing browser-side handler, add these lines **after the save succeeds**.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('successhaptic://')
```

Keep the visible confirmation for browser users and people who disable haptics. Try a failed save too. It should never reach the [success feedback command](https://setup.despia.com/native-features/haptic-feedback).

After Claude Code changes the handler, ask it to run the [React haptic command test](https://blog.despia.com/react-mobile-app-haptics-cursor-codex) against a test page. Check the browser count and the simulated app count separately. If the import resolves but the simulated count is two, inspect the form and button handlers before changing workspace dependencies.

We tested package resolution locally. Check physical feedback separately in an installed build on a supported device. If the browser build fails before the page loads, fix the dependency first. A runtime check cannot rescue an import the build tool cannot resolve.

[Connect the published customer app to Despia](https://despia.com/) and repeat the Save test on the mobile build.

If your generated code tries to call a global SDK object and gets undefined, [check how Despia is loaded in the page](https://blog.despia.com/window-despia-is-undefined-what-to-call-instead) before adding another script.