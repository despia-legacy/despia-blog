---
title: "Base44 Offline Mode for a Mobile App"
seoTitle: "Base44 Offline Mode for a Mobile App"
seoDescription: "Set up offline mode in a Base44 mobile app. Test local assets, cached records and account isolation on a phone before adding offline editing."
datePublished: 2026-08-09T09:17:42.267Z
cuid: cmsllaeal00000ahnaaat53lr
slug: base44-offline-mode-service-workers-and-local-data
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/343c63e7-64d2-4899-af7b-6c52434101c2.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/343c63e7-64d2-4899-af7b-6c52434101c2.png
tags: webapi, webapp, pwa, indexeddb, base44

---

Does your Base44 app open without a connection but show an empty screen where the data belongs? Loading the interface and recovering the last saved records are separate jobs.

Use the [Base44 mobile publishing guide](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide) to get a Despia build onto each phone before testing with the network off.

## What can the installed app load?

Start with the published project. Identify the HTML, JavaScript, styles and images that render the first screen. Then list the account and data requests that begin after launch. A service worker running on a website doesn’t automatically make those requests available offline in an installed app.

If you control the frontend build, Despia’s [local server plugin](https://setup.despia.com/local-server/reference) can produce a manifest for the assets. Install the build dependency with `npm install --save-dev @despia/local`. Configure the matching plugin for your build tool, deploy the output and verify that `/despia/local.json` returns the manifest. If your hosted workflow doesn’t expose build configuration, check that you can provide this output before promising offline startup.

## If you already have a web service worker

Use the [Despia service worker instructions](https://setup.despia.com/native-features/service-workers) for an existing PWA. In the editor, open **App → Settings → Offline Support**, select **PWA**, increment the version code and rebuild. The worker still needs to be registered by the website and to cover the routes you want to serve.

Open the deployed worker path directly. If it returns your home page, the hosting fallback is intercepting it. Check the scope of the registration in a browser before testing the same site in the installed app. A page loading once while disconnected doesn’t establish that every route and lazy-loaded file is available.

## How to isolate a missing asset

For an exported frontend with the local server plugin installed, the documented CLI can generate a manifest after your regular build. When your output directory is `dist`, use this command.

```bash
npx despia-local dist
```

Check for `dist/despia/local.json` and deploy the whole output directory. Test with a temporary visible version label before and after deployment. If the manifest changed but a feature still fails, inspect whether it loads a file from another host or waits on a live API.

Choose the offline strategy that fits your build. Don’t enable two independent cache strategies to diagnose one stale page.

## What about Base44 records?

Start with one read-only list. While online, save only the records the current user needs and is allowed to retain. Store the last successful refresh time. On a later offline launch show the saved list with that time and a visible offline indicator. If this is the first launch and there is no saved list, explain that a connection is needed.

Separate local data by account. If you can’t establish which account is active, keep private records hidden. A failed network request alone doesn’t establish whether someone has signed out.

## Verify the result on the phone

1. Sign in online and open a list containing a distinctive test record.
2. Close the app, turn off connectivity and launch again. Check both the shell and the record.
3. Reconnect, change the record remotely and refresh. Confirm the old version is replaced.
4. Sign out, switch accounts and repeat. The second account should never see the first list.

Only add offline editing after you can explain what happens when two people change the same record.

For web releases, compare the deployed version with the installed app using [Despia’s update guide](https://setup.despia.com/best-practices/updates/overview).

## What happens when two accounts share a phone?

Save one test record while signed in, sign out and open the app without a connection. Confirm a second account cannot see the first account’s cached data. Reconnect and check that a pending write still belongs to the original account. The [Local Server manifest](https://setup.despia.com/local-server/reference) describes build assets. It does not supply these account rules.

If the Base44 page shell loads but the record list is empty, inspect the data request separately from the [local build manifest](https://setup.despia.com/local-server/reference). [Test a cold start in Despia](https://despia.com/).
