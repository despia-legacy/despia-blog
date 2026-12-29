---
title: "Lovable to App Store"
seoTitle: "Lovable to App Store"
seoDescription: "Take a Lovable web app to the Apple App Store with Despia. Connect your published project, test a signed iOS build in TestFlight and prepare for review."
datePublished: 2025-10-10T01:56:47.136Z
cuid: cmgk749eo000302juavj634ju
slug: lovable-to-app-store
cover: https://cdn.hashnode.com/res/hashnode/image/upload/v1760061389966/f28377b3-90bc-4de4-9a40-f121eaf57133.png
tags: lovable

---

If your Lovable web app is ready for customers, [Despia](https://despia.com/) can build the iPhone app and deliver it to App Store Connect. We’ll use a Saved items page to show how to test the same account across the website and iPhone.

## Connect Lovable to Despia

Publish the Lovable web project. [Open Studio](https://v3.despia.com/) and enter the published URL in **Dynamic App Store Source**. Start at your usual customer landing page. Open the site as a test customer and save one item. We’ll make the Saved screen reachable directly from the app icon in the optional example below.

Choose a name and icon. [Register your iOS identifiers](https://setup.despia.com/deployment/apple-ios/automatic) and create an App Store Connect record with the matching main bundle ID. If you want the shortcut for launch, configure it below before you build.

## Deliver the Lovable app to TestFlight

In **Publish → iOS → Build Settings → Add Development Team**, [connect your Apple team](https://setup.despia.com/deployment/apple-ios/publishing-credentials) with an App Manager API key, its .p8 file, Key ID and Issuer ID. Use **Publish App** for iOS. After processing, assign the build to an internal TestFlight group and invite an eligible tester.

Install through TestFlight and sign in with the same account. Open Saved and look for the item you picked on the website. Remove it and check that the website reflects the change. If you’re using the shortcut, try the signed-out case below too.

## Submit to the App Store

Upload screenshots showing how to save and retrieve an item. Provide a review login and complete the listing and privacy information. Select the build you tested. Choose **Add for Review** and then [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). For Android, [follow the Lovable guide to both stores](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app).

## Optional — open Saved directly from the iPhone icon

## Add an iPhone shortcut in the web project

For a Lovable project using client-side React, suppose the existing route is `/saved`. Check the path in the router before copying the code. Use this prompt in Lovable. You can optionally [connect the documentation MCP](https://setup.despia.com/lovable/connect-mcp) to let the editor look up the API.

> Read https://setup.despia.com/native-features/quick-actions. Find the route showing the signed-in customer’s saved items. Register window.openSaved in the earliest shared browser entry point. Keep the existing sign-in guard. Use the router if the current page contains unsaved work. Test the shortcut with a signed-out account, an active account and an empty list. Do not create a second Saved screen.

Here’s the small version for an app where navigating away can safely reload the page. Put it in the browser entry module, outside a page that mounts only after the user opens Saved.

```javascript
window.openSaved = () => {
  if (window.location.pathname !== '/saved') {
    window.location.assign('/saved')
  }
}
```

If your project uses hash routing or has unsaved forms, adapt the destination to your existing router and navigation guard. The function requests a page. It never gives someone access to a record. Your normal sign-in and database checks still apply.

## Connect the icon to the function in Despia

Open **Add-ons → Hard Coded → Quick Actions** in Despia and choose **Add New**. Pick a suitable icon, use **Saved items** for the label, leave Quick Link empty and put this exact line in the JavaScript field.

```javascript
window.openSaved()
```

For this shortcut, the native runtime calls your global function directly. You don’t need an NPM import. Save and build a new iOS version. [Quick Actions](https://setup.despia.com/native-features/quick-actions) are compiled into the app, so publishing the website alone cannot add the icon menu.

## Run the shortcut test on an iPhone

| Start here | What you should see |
| --- | --- |
| Fresh installation, signed out | Normal sign-in before any private records appear |
| Signed in with a saved item | Long-press the icon and choose Saved items to open that item’s list |
| Second test account with no items | An empty list without the first customer’s records |
| App already displaying Saved | Tapping the shortcut leaves the screen usable |

If the menu item is missing, check the build number. If the shortcut appears but nothing opens, compare the editor snippet with the function name, including capitalization. Try it after closing the app completely. If it works only after a normal launch, check when the shared entry module registers the function.

If your shortcut opens a member screen, [test Sign in with Apple in Lovable](https://blog.despia.com/lovable-apple-login-native-sign-in) and confirm the member can return to the intended screen after signing in.

Still working on the web project? [Start with the first Lovable mobile build](https://blog.despia.com/building-your-first-native-mobile-app-with-lovabledev) and verify it on your own device before preparing the listing.