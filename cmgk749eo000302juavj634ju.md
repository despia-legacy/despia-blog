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

If you’ve finished a Lovable web app and want to put it on the Apple App Store, you can use [Despia](https://despia.com/) to build a signed iOS app from the website you already publish. You’ll use Lovable for the customer experience, Despia for the iPhone build and App Store Connect for testing and review.

We’ll also give returning customers a shortcut. A long press on the app icon will open their saved items. That gives you a concrete way to test the difference between launching the app on a new phone and returning with a signed-in account.

## 1. Publish the Lovable project your customers should open

In Lovable, publish your changes and copy the live HTTPS address. On an iPhone, open that address in a private Safari tab. Create a test account, save an item and open the Saved screen. Reload that exact page. If the site shows a hosting error when you reload, fix direct navigation before you point a shortcut at it.

Create your Despia app and enter the live URL in **Dynamic App Store Source**. Keep the app’s starting page separate from the Saved route. A regular tap should still open the normal product.

## 2. Add an iPhone shortcut in the web project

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

## 3. Connect the icon to the function in Despia

Open **Add-ons → Hard Coded → Quick Actions** in Despia and choose **Add New**. Pick a suitable icon, use **Saved items** for the label, leave Quick Link empty and put this exact line in the JavaScript field.

```javascript
window.openSaved()
```

For this shortcut, the native runtime calls your global function directly. You don’t need an NPM import. Save and build a new iOS version. [Quick Actions](https://setup.despia.com/native-features/quick-actions) are compiled into the app, so publishing the website alone cannot add the icon menu.

## 4. Get the signed build into TestFlight

Use an Apple Developer membership with access to the correct team. Follow [Despia’s automatic iOS publishing guide](https://setup.despia.com/deployment/apple-ios/automatic) for the app identifier, capabilities, store record and credentials. For an existing app, match the bundle identifier already attached to that record.

Configure the publishing key through the [credential settings](https://setup.despia.com/deployment/apple-ios/publishing-credentials). Keep the private key out of Lovable prompts, source files and browser code. Trigger the build and check the version and build number in App Store Connect after processing.

Assign the build to your test group. If the developer can install it but an invited customer can’t, [check the TestFlight group and build](https://blog.despia.com/testflight-no-builds-available-for-external-testers).

## 5. Run the shortcut test on an iPhone

| Start here | What you should see |
| --- | --- |
| Fresh installation, signed out | Normal sign-in before any private records appear |
| Signed in with a saved item | Long-press the icon and choose Saved items to open that item’s list |
| Second test account with no items | An empty list without the first customer’s records |
| App already displaying Saved | Tapping the shortcut leaves the screen usable |

If the menu item is missing, check the build number. If the shortcut appears but nothing opens, compare the editor snippet with the function name, including capitalization. Try it after closing the app completely. If it works only after a normal launch, check when the shared entry module registers the function.

## 6. Submit the iOS version for review

In App Store Connect, open the iOS version and attach the build you tested. Complete the product information, screenshots, privacy details, age rating and review contact information. Provide a working review account when needed and explain how to reach the app’s main task. Review [Apple’s guidelines](https://developer.apple.com/app-store/review/guidelines/) for your product, including minimum functionality.

If App Store Connect asks you to [add an app version](https://blog.despia.com/app-store-connect-says-add-an-app-version-for-the-selected-platform), confirm the iOS version is actually in the submission. A successful TestFlight install is a milestone before submission. Apple still evaluates the product as a whole.
