---
title: "How to Turn a Codex Web App Into an iOS and Android App"
seoTitle: "How to Turn a Codex Web App Into an iOS and Android App"
seoDescription: "Turn a Codex web app into an iOS and Android app with Despia. Install your first build, add native shortcuts and publish to the App Store and Google Play."
datePublished: 2026-12-26T18:14:27.718Z
cuid: cmy4qo2vj000102rigett0bbl
slug: codex-web-app-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ed043de1-5275-4051-81d3-7139272bac9b.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/ed043de1-5275-4051-81d3-7139272bac9b.png
tags: git, mobile-development, vercel, codex

---

If you’ve built a web app with Codex and want to publish it on the Apple App Store and Google Play, you can keep the website, backend and user accounts you already have. [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=codex-web-app-ios-android&utm_content=home_1) takes the published URL of your web app and builds an iOS app and an Android app around it.

You can try the first build before asking Codex to write any more code. Then we’ll use Codex to add two things your customers can try on their phones. They’ll be able to long-press the app icon to open their profile and feel a tap when a change is saved.

## 1. Connect your Codex web app to Despia

[Open Despia Studio](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=codex-web-app-ios-android&utm_content=studio_1) and create a project. On the project dashboard, look for **Dynamic App Store Source**. Paste the HTTPS address you want a customer to see when they tap your app icon.

For example, suppose your marketing site lives at `https://example.com` and your customers use `https://app.example.com`. Enter **`https://app.example.com`**. If your dashboard lives at `https://example.com/app`, enter that address instead. Keep the normal sign-in checks in place.

If the app only runs on your computer, ask Codex to help you put it online first. You can skip this prompt if customers already use your site.

> Read https://setup.despia.com/introduction and https://setup.despia.com/deployment/apple-ios/automatic. Help me publish my existing web app at a stable HTTPS address for Despia. Use the hosting setup my project already has. If I need to choose a host, explain what the app needs to run. Keep the backend and sign-in working. Show me the exact URL to paste into Dynamic App Store Source and what a signed-out customer should see there. Keep secrets out of the answer.

Open the address on your phone. You should see your app or its sign-in page. If you see a hosting dashboard, copy the customer-facing URL from your host.

## 2. Give the mobile app its name and icon

In Despia, add the name you want under the icon and upload your app artwork. Choose an iOS **Bundle ID** and an Android **package name**. For example, a company that owns `example.com` might use `com.example.bookings`. Choose your own unique identifiers and keep them with your store account details.

**Launching on iPhone first?** Go straight to steps 4 and 5. You can skip the Android build. [Compare Despia licenses](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=codex-web-app-ios-android&utm_content=home_2) before you choose. Solo covers one platform for $249 once. Hybrid covers both stores for $498 once. Apple and Google developer accounts are separate.

## 3. Install the Android app on your phone

If you want to try the app on your own Android phone before creating a Google Play release, choose **APK**.

1. In Despia, open **Publish App → Google Android**. Confirm the package name and build configuration.
2. Choose **APK** for the build type and start the build. Download the finished APK from Despia to your test phone.
3. Install your own build and tap its icon. Sign in with a test account, save something and reopen the app. You should see the same record when you sign in on your website.

For Google Play, generate a signed **Android App Bundle (AAB)** instead. Upload the bundle to an internal testing release in Play Console and invite testers. They install from Google Play. [Despia’s Android guide](https://setup.despia.com/deployment/google-android/automatic) walks you through signing and the two build formats.

## 4. Install the iPhone app through TestFlight

For this route you’ll need access to the Apple Developer team that will publish the app. Use the same bundle ID in Despia and in the Apple app record.

1. Follow [Despia’s iOS setup](https://setup.despia.com/deployment/apple-ios/automatic) to register the identifier and prepare the App Store Connect record.
2. In Despia, go to **Publish → iOS → Build Settings → Add Development Team**. Connect the team using the [publishing credential instructions](https://setup.despia.com/deployment/apple-ios/publishing-credentials). Keep the private key out of Codex and your repository.
3. Choose **Publish App** for iOS. After Apple processes the upload, open the app in **App Store Connect → TestFlight**.
4. Add the build to an internal testing group and invite an eligible tester. Open the invitation on the iPhone and install the app through TestFlight.

At this point you can open the product from its own icon. The test release is separate from submitting it for public App Store review.

### Can your tester get past both sign-ins?

An [internal TestFlight tester](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/) needs access to the app in App Store Connect. A customer account in your own database won’t grant that access. Once the build is installed, your web app still handles its own sign-in.

| What the tester sees | What to check |
| --- | --- |
| TestFlight opens without an installable build | Confirm the tester and the processed build belong to the same internal group. |
| The installed app opens a marketing page | Check the URL you saved in Dynamic App Store Source. |
| Sign-in works, but the profile shortcut opens another account’s data | Stop the release. Check how the server authorizes profile requests and how your app clears cached data on sign-out. |

Give Codex this test before enabling the shortcut later in the guide.

> Read https://setup.despia.com/introduction. Trace the profile route when a signed-out user opens it directly. Use two test accounts. Save a different display name for each, sign out of the first and sign into the second. Check that a fresh visit to the profile only returns the second account’s information. Report what you tested in the browser and what I still need to check on my iPhone.

## 5. Submit your iPhone app to the App Store

In **App Store Connect → Apps**, open your app and choose the iOS entry you created. Under **Build**, select the build you tested in TestFlight. Upload screenshots of the app in use, complete the listing and privacy information, and provide a working review account if sign-in is required.

Choose **Add for Review**. This puts the app into a draft submission. Open that submission and click **Submit for Review** to send it to Apple. [Apple’s submission guide](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/) shows both steps.

## 6. Publish your Android app on Google Play

1. Create your app in Play Console. In Despia, build a signed **Android App Bundle (AAB)** with the package name you chose earlier. Keep your signing credentials safe.
2. Upload the bundle to an internal test release. Have a tester install it from Google Play and sign in. Complete your store listing, app access instructions, Data safety form and other required declarations.
3. Check [Google’s production access requirements](https://support.google.com/googleplay/android-developer/answer/14151465). If your account requires a closed test, complete it and apply for production access. An internal test alone won’t satisfy that requirement.
4. When eligible, open **Test and release → Production**. [Prepare the production release](https://support.google.com/googleplay/android-developer/answer/9859348) using the tested bundle from your library. Choose your countries or regions, add release notes and resolve any blocking errors. Check **Publishing overview** and send any pending changes for review.

[Start your first build in Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=codex-web-app-ios-android&utm_content=home_3). If you’d like to include the features below in your first submission, add and test them before sending the app for review.

## Optional before submission — add Home Screen shortcuts and haptics with Codex

Let’s use a screen your app already has. In this example it’s the customer profile. If people come back to check reservations, saved items or orders, use that page for the shortcut.

You can paste the prompt below directly into Codex. To let Codex look up other features as you build, optionally connect [Despia’s documentation MCP](https://setup.despia.com/mcp-server) once from your terminal.

```bash
codex mcp add despia-docs --url https://setup.despia.com/mcp
```

Start a new Codex session after connecting. Here’s the implementation prompt.

> Read https://setup.despia.com/native-features/quick-actions and https://setup.despia.com/native-features/haptic-feedback. Add a My profile shortcut to my existing web app for Despia. Register window.openProfile in the shared client entry point and use the actual profile route. Preserve sign-in and unsaved edits. Install despia-native from NPM and call the success haptic only after my server confirms a save. Keep the website working. Test a failed save and tell me exactly what to enter in Despia’s Quick Actions settings.

### Open the profile from the app icon

For a site with a profile at `/account/profile`, put this in the shared browser entry point. Replace the path with your own route. If the app renders on the server, load this code on the client.

```javascript
window.openProfile = () => {
  if (location.pathname !== '/account/profile') {
    location.assign('/account/profile')
  }
}
```

Publish the website. From another page in your own staging app, run `window.openProfile()` in the browser console. If a direct visit gives you a 404, fix the host’s route handling first.

Open **Add-ons → Hard Coded → Quick Actions** in Despia. Choose **Add New**, enter **My profile**, choose an icon and set the JavaScript action to `window.openProfile()`. Leave Quick Link empty. Save and rebuild. The shortcut itself needs the new binary. The global function doesn’t need an SDK import.

On the installed build, close the app and long-press its icon. Choose **My profile**. Repeat while the profile is open with an unsaved edit. The URL check prevents a second navigation on the same path. If your app has an unsaved-changes guard elsewhere, use the router’s guarded navigation instead of a full page load.

### Add a native tap to a successful save

The shortcut calls your JavaScript function directly. For the haptic, use the [Despia SDK](https://setup.despia.com/introduction#quickstart). If Codex hasn’t already installed it, run this in your web app’s folder.

```bash
npm install despia-native
```

Import it once in the browser module that saves the profile.

```javascript
import despia from 'despia-native'
```

If your form already works, the only device call you need in its success path is `despia('successhaptic://')` inside the Despia check shown below. The complete example shows where it belongs.

Ask Codex to find the project’s existing save endpoint and provide a sanitized example of its success and validation responses. Suppose your profile endpoint returns this JSON after committing the new display name.

```json
{ "saved": true, "profile": { "displayName": "Ari" } }
```

Here’s a different application response for an invalid name. The HTTP status for this example is 422.

```json
{ "saved": false, "errors": { "displayName": "Choose a shorter name." } }
```

In the success case, `result.profile.displayName` is the value the server persisted. In the error case, `result.errors?.displayName` is the field-level explanation. Neither one comes from the phone. Despia only handles the tactile feedback after a successful save.

For a plain HTML screen add this form, or use the equivalent controls in your project.

```html
<form id="profile">
  <label>Display name <input name="displayName" required></label>
  <button type="submit">Save name</button>
  <p id="save-status" role="status"></p>
</form>
```

Add the handler to the bundled browser module with your SDK import. Change the endpoint and authentication details to match your existing signed-in API. Retain your project’s normal request protections.

```javascript
const form = document.querySelector('#profile')
const status = document.querySelector('#save-status')
const button = form.querySelector('button')
const field = form.elements.namedItem('displayName')
form.onsubmit = async event => {
  event.preventDefault()
  const displayName = field.value.trim()
  if (!displayName || button.disabled) return
  button.disabled = field.disabled = true
  status.textContent = 'Saving…'
  try {
    const response = await fetch('/api/profile', {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ displayName })
    })
    const result = await response.json()
    if (!response.ok || result.saved !== true ||
        typeof result.profile?.displayName !== 'string') {
      status.textContent = result.errors?.displayName ?? 'Save not confirmed.'
      return
    }
    field.value = result.profile.displayName
    status.textContent = 'Saved as ' + field.value
  } catch {
    status.textContent = 'Could not confirm the save. Check your profile before retrying.'
    return
  } finally {
    button.disabled = field.disabled = false
  }
  if (/despia/i.test(navigator.userAgent)) despia('successhaptic://')
}
```

Have Codex reproduce both responses with your test framework and check that the validation message leaves the attempted name in the input. Also test a server that returns an HTML error page. Parsing will fail, the user gets a retry message and the native command won’t run. Your backend remains responsible for verifying the account and validating the name.

Keep the visible confirmation for everyone. Deploy the updated web project, then try one successful save and one failed save. Only the successful one should request feedback. On React, you can also [check for duplicate requests before testing on a phone](https://blog.despia.com/react-mobile-app-haptics-cursor-codex).

## What can Codex test before you ship?

Give Codex two different ways to open the same screen. First, [add a shortcut to the app icon](https://blog.despia.com/codex-mobile-app-icon-shortcuts) and try it with the app fully closed. Then [test an NFC scan](https://blog.despia.com/codex-mobile-app-nfc-tests) while the app is running. Both paths should reach the intended record. Try a signed-out account too. Neither entry point should skip your access checks.

For a booking screen, [connect OneSignal and ask for push permission after confirmation](https://blog.despia.com/codex-mobile-app-onesignal-push-permissions). Have Codex check that declining notifications leaves the booking in place. Then send a test alert to your own phone.

For paying customers, [add RevenueCat Customer Center to the Codex app](https://blog.despia.com/codex-revenuecat-restore-purchases-customer-center). Try restoring after a reinstall and check what the plan label says when the restore finishes with no active entitlement.

For a feature that changes what a person can open, [build an age gate with Codex](https://blog.despia.com/codex-mobile-app-age-gate-regression-tests). Test what the screen does when the device returns no usable range.