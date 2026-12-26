---
title: "How to Add Despia to a Claude Code Mobile App in an NPM Monorepo"
seoTitle: "Claude Code Mobile App Setup in an NPM Monorepo"
seoDescription: "Building a Claude Code mobile app in a monorepo? Fix a Despia import that works locally but fails in deployment, then test native feedback in the client."
datePublished: 2026-12-26T05:26:19.270Z
cuid: cmy3z88tn000002nz1cide9zs
slug: claude-code-mobile-app-npm-workspaces
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/eb211f34-4149-43d8-a320-236f7c707227.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/eb211f34-4149-43d8-a320-236f7c707227.png
tags: javascript, npm, monorepo, claude-code

---

If Claude Code added `despia-native` to your web app and the import works locally, why would deployment still fail? In an NPM monorepo, the web client can find a package installed at the repository root even when its own `package.json` never mentions it.

That difference matters if your hosting service installs only the web client’s dependencies. We reproduced the failure with two workspaces and fixed it without changing the import.

## Which package should own the Despia SDK?

Suppose you have a customer app in `apps/web` and an admin dashboard in `apps/admin`. You plan to load the customer app’s published URL in [Despia](https://despia.com/) for iOS and Android. Start with the package that imports the SDK. In this example, the Save button lives in `apps/web`.

If a shared package owns the import, inspect that package instead. And if your project has just one package, skip the workspace flags and follow the [Despia setup for Claude Code](https://setup.despia.com/platform-support/claude-code).

## What should I ask Claude Code to inspect?

Open the repository root and switch to [Claude Code’s plan mode](https://code.claude.com/docs/en/common-workflows). Give it a question it can answer from the files.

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

We tested package resolution locally. Check physical feedback separately in an installed build on a supported device. If the browser build fails before the page loads, fix the dependency first. A runtime check cannot rescue an import the build tool cannot resolve.

[Connect the published customer app to Despia](https://despia.com/) and repeat the Save test on the mobile build.
