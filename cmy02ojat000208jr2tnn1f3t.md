---
title: "Move From Lovable to Claude Code and Keep Your Mobile App"
seoTitle: "Move From Lovable to Claude Code and Keep Your Mobile App"
seoDescription: "Move from Lovable to Claude Code with GitHub. Keep your domain, backend and Despia mobile app, then test one change before switching production hosting."
datePublished: 2026-12-23T11:51:53.501Z
cuid: cmy02ojat000208jr2tnn1f3t
slug: move-off-lovable
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/93dd3866-2b6b-4367-9ff6-c338bf718c2b.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/93dd3866-2b6b-4367-9ff6-c338bf718c2b.png
tags: android-app-development, ios, android, app-store, lovable

---

If you started your web app in Lovable and want to continue in Claude Code, you can keep Lovable connected while you try the new workflow. If your iOS and Android apps already use Despia, changing code editors alone doesn’t require a new mobile build.

There are three separate decisions here. Where will you edit the code? Where will the website run? Which address does the installed app open? Start with the editor and leave the other two alone.

If Lovable still hosts the app, follow the [Lovable publishing steps](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app). If you now deploy it yourself, use the [Claude Code guide to both stores](https://blog.despia.com/publish-claude-code-web-app-ios-android).

## 1\. Get the same Lovable project running in Claude Code

Use [Lovable’s GitHub integration](https://docs.lovable.dev/integrations/github) to sync your existing project. Confirm which repository and branch are connected before making changes. Clone that repository and open a new branch for the first edit.

In the repository root, with [Claude Code installed](https://code.claude.com/docs/en/quickstart), run these commands. Run git status first. If you see unrelated changes, use a fresh clone for this test. Choose another branch name if this one already exists.

```bash
git status
git switch -c mobile-handoff
claude
```

Give Claude Code a read-only task first.

If Claude Code already has [Despia Docs](https://setup.despia.com/mcp-server) connected, it can check what moves with the source code. To add it, run `claude mcp add --transport http despia-docs https://setup.despia.com/mcp` in a separate terminal in this repository. Start a fresh session and check `/mcp`. You can also skip setup and use the link in the prompt.

> Use despia-docs if available. Review <https://setup.despia.com/lovable/ownership>. Separate what you can verify in Git from what I need to check in Lovable, my hosting dashboard and Despia. Flag any redirect or sign-in setting tied to the current production domain.
>
> Read package.json, the lockfile and deployment configuration. Identify the package manager, build command, production host and any server routes. List the environment variable names required to run the app without printing their values. Show where despia-native is imported. Don’t edit or deploy anything.

Compare its answer with the deployment you use today. [Lovable’s hosting guide](https://docs.lovable.dev/tips-tricks/self-hosting) distinguishes React and Vite projects from newer TanStack Start projects that run server code. A static host may serve a page while leaving the server actions it depends on unavailable.

Before the first edit, check which project instructions Claude Code loaded. If your release rules only exist in a Lovable conversation, use the [mobile app CLAUDE.md example](https://blog.despia.com/the-secret-to-building-app-store-ready-mobile-apps-with-lovable-despia) to record the browser fallback and the device tests your team expects.

## 2\. Make one change you can verify

Run the project’s documented install and build commands on the branch. Use a test account and open a protected page directly. Check that the page reloads and that a saved change survives a second sign-in.

Ask Claude Code to change one label on that page in your test branch. Review the diff, then deploy to a test URL. Confirm that the label changes there and the live site stays untouched.

Before you switch the production domain, compare three values with Claude Code. Which folder contains the web app’s package.json? Which folder does the new host install from? Which URL does your Despia build open? If the test deployment cannot resolve a dependency that works locally, [check the NPM workspace that declares Despia](https://blog.despia.com/claude-code-mobile-app-npm-workspaces) before changing the native build.

If you have an existing Despia test build, check which URL it opens. A build pointed at production won’t automatically follow a Git branch. Test the same signed-in flow against the test deployment before promoting it.

## 3\. Keep the mobile app connected

Review the diff and use the existing release workflow when ready. A Git sync can move source changes between tools. Check the deployed site separately. If you keep the same production URL and use native commands already in the binary, moving your editing workflow alone doesn’t change your store identity.

For a change of host, use the [Despia ownership guide](https://setup.despia.com/lovable/ownership). If you’re starting from Lovable’s own React Native mobile project, stop here and check [the mobile project type](https://docs.lovable.dev/features/mobile-apps). These instructions assume a hosted web project used by Despia.

## If your app loads a domain you own

Suppose the installed app opens `https://app.example.com`. You can move the website to another provider and keep that address. The installed app still asks for the same URL.

1. Deploy the current web project to the new host. Recreate its server configuration and environment settings.
2. Test sign-in, direct links to internal pages, API requests and file uploads on the new deployment.
3. Configure your existing hostname and HTTPS certificate. Record the current DNS settings so you can switch back if necessary.
4. Point the domain to the new host. Open a copy of the app that was already installed before the move.

That last step matters. A fresh installation can hide a problem that only affects users with an existing session or a cached version of the site.

## If the installed app opens a lovable.app URL

You can’t change an address already stored in a native build by editing DNS for a different domain. Keep the old address working and plan a native update that points to a [domain you control](https://docs.lovable.dev/features/custom-domain). Test both versions before making any decisions about the old deployment.

If you haven’t published yet, set the custom domain as the production URL before your first build. It gives you one less thing to migrate later.

## Does the GitHub export include everything?

Git gives you the files committed to your repository. Check your database, uploaded files, authentication settings, server functions and external services separately. Make sure you control the accounts that run them and have a way to restore the data.

For the mobile apps, retain access to App Store Connect and Google Play Console. Record the existing bundle ID, Android package name and signing arrangements. Those are what let you continue updating the apps people already have.

## Can you also move the native projects?

Yes. Despia provides [iOS project export](https://setup.despia.com/deployment/apple-ios/manual) and [Android Studio project export](https://setup.despia.com/deployment/google-android/manual). Android source export requires a paid Android license for that project. Build credits alone don’t unlock it.

If you’re changing build providers, retain the Android upload keystore separately. With Play App Signing, the upload key and the key Google uses to sign distributed builds serve different purposes. Keep credentials in secure storage and out of AI prompts.

If you’re only moving off Lovable, you can leave your Despia build process exactly where it is.

## What should I test before switching hosts?

Open an existing link from outside the app on a phone with the current store build. Check the final screen before and after the hosting change. A home page that loads correctly can hide a missing domain association file. The [Lovable deep link guide](https://blog.despia.com/lovable-deep-links) shows which two files to check.

Before switching traffic, save the expected app identifiers and the two public association paths. After the move, [compare the first HTTP response on each path](https://blog.despia.com/universal-links-android-app-links-hosting-migration) before changing your app router. Keep the original hosting configuration available until the installed release opens the same link correctly.

## Give Claude Code a before-and-after test for the same routes

A host migration can look successful when every URL returns the home page. Have Claude Code compare the final screen for each address on both deployments. Use public pages with distinctive text first, then check signed-in journeys separately on a test account.

Save this example as `handoff.json` in your project. Replace the hosts, paths and headings with values you can already see on the Lovable deployment. Pick a detail route that has to load directly.

```json
{
  "hosts": ["https://old.example.com", "https://preview.example.com"],
  "checks": [
    { "path": "/", "heading": "Studio" },
    { "path": "/classes/ceramics", "heading": "Ceramics" },
    { "path": "/help", "heading": "Help center" }
  ]
}
```

`config.checks[1].heading` is “Ceramics”. A fallback page titled “Studio” must fail that check even if the server returns 200.

In an NPM project, install Playwright as a development dependency with `npm install -D playwright` and run `npx playwright install chromium`. Put this script in `handoff.mjs` next to the JSON.

```js
import { readFileSync } from 'node:fs'
import { chromium } from 'playwright'

const config = JSON.parse(readFileSync('handoff.json', 'utf8'))
const browser = await chromium.launch()
const rows = []
try {
  for (const host of config.hosts) {
    for (const check of config.checks) {
      const page = await browser.newPage()
      let status = null
      let passed = false
      try {
        const response = await page.goto(new URL(check.path, host).href)
        status = response?.status()
        await page.getByRole('heading', {
          name: check.heading, exact: true
        }).first().waitFor({ state: 'visible', timeout: 8000 })
        passed = status === 200 && new URL(page.url()).origin === new URL(host).origin
      } catch { passed = false }
      rows.push({ host, path: check.path, status, passed })
      if (!passed) process.exitCode = 1
      await page.close()
    }
  }
} finally {
  await browser.close()
}
console.table(rows)
```

Run `node handoff.mjs`. Expect six rows for this fixture. If the new host alone fails the detail page, check rewrites and production data access. If the origin changes, inspect the redirect before you point the installed app at the new address. A password-protected preview needs a separate authorized test setup. This browser check cannot exercise the native bridge or verify store signing.

## Keep control of your mobile app

[Read the Despia ownership checklist](https://setup.despia.com/lovable/ownership) or [build your mobile app on a domain you own](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=move-off-lovable&utm_content=home_1).

If the project is still hosted in Lovable, you can also [publish the Lovable app to both stores](https://blog.despia.com/lovable-to-mobile-app-how-to-get-on-the-stores) before moving development to Claude Code.