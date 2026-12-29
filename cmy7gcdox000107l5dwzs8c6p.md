---
title: "Move a Capacitor Web App to Despia for iOS and Android"
seoTitle: "Move a Capacitor Web App to Despia for iOS and Android"
seoDescription: "Use the web app behind a Capacitor project to build with Despia. Compare actions, test account access and prepare App Store and Google Play releases."
datePublished: 2026-12-28T15:48:44.221Z
cuid: cmy7gcdox000107l5dwzs8c6p
slug: capacitor-web-app-to-despia-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d5d22cfb-22a9-4523-82dd-9279f0a79afd.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d5d22cfb-22a9-4523-82dd-9279f0a79afd.png
tags: javascript, mobile-development, capacitor

---

If your Capacitor app and your website already use the same frontend, you can try [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=capacitor-web-app-to-despia-ios-android&utm_content=home_1) with the website you have today. Connect its HTTPS address, build for iOS and Android and test the native actions your customers rely on before deciding whether to switch.

Start with a separate test installation. Keep the current store release available while you compare the two apps.

## What can you reuse from Capacitor?

Open the web project that supplies your [Capacitor build](https://capacitorjs.com/docs/basics/workflow). The screens, routes and calls to your backend are a good place to start. If your app only runs from bundled files, deploy the frontend to a web host first. Open its published URL on a phone and sign in without your development computer.

Watch for screens that wait for a native plugin before rendering anything. For example, if the app reads a token from a Capacitor storage plugin at startup, a brand new installation might need a sign-in screen instead. Account records can still exist on your server even when the device has no local session.

Create an app in [Despia Studio](https://v3.despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=capacitor-web-app-to-despia-ios-android&utm_content=studio_1). Set **Dynamic App Store Source** to the hosted entry page. Choose an icon and a distinguishable test name. For side-by-side testing use separate identifiers so both apps can live on the same device.

## Compare a plugin with a Despia action

Take one task all the way through. Here’s how to share a public event while keeping the existing Capacitor implementation available. This example assumes you already have Capacitor Core and the Share plugin installed. Add the Despia SDK to that web package with NPM.

```bash
npm install despia-native
```

On the event page use an ordinary link so a browser visitor can still open the event.

```html
<a id="event-link" href="/events/open-day">Open event</a>
```

Load this module once after the link exists. Replace the event path with a public page on your own domain.

```javascript
import { Capacitor } from '@capacitor/core'
import { Share } from '@capacitor/share'
import despia from 'despia-native'

const link = document.querySelector('#event-link')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (link && (isDespia || Capacitor.isNativePlatform())) {
  link.textContent = 'Share event'
  link.addEventListener('click', async event => {
    event.preventDefault()
    const title = 'Open day'
    const url = new URL('/events/open-day', 'https://example.com').href
    if (isDespia) {
      despia('shareapp://message?=' + encodeURIComponent(title) + '&url=' + encodeURIComponent(url))
    } else {
      await Share.share({ title, url })
    }
  })
}
```

Replace `https://example.com` with the public origin too. Using the public address here keeps a local Capacitor origin out of the shared message. The [Despia share dialog](https://setup.despia.com/native-features/share-dialog) and [Capacitor’s platform check](https://capacitorjs.com/docs/basics/utilities) let the same page choose the appropriate action. Deploy the web change and use your usual Capacitor build process for its bundled copy.

## Install an Android comparison build

Use **Project → Android → Bundle ID** to check the test package. For a quick comparison, open **Publish App → Google Android** and [download an APK](https://setup.despia.com/deployment/google-android/automatic). Open each app, share the event to another phone and tap the received link while signed out. If the destination fails, inspect the actual URL received before changing the share button.

For Play distribution, register the intended package and create the app in Play Console. Generate the signed AAB in Despia. Set up Play App Signing, upload the bundle to Internal testing, add testers and roll out the release. Install through the opt-in link and repeat the share test.

## Prepare the iPhone build

[Register the iOS identifiers](https://setup.despia.com/deployment/apple-ios/automatic) including required extensions and create the App Store Connect record for the main ID. In Despia choose **Publish → iOS → Build Settings → Add Development Team**. Provide the [App Manager API key details](https://setup.despia.com/deployment/apple-ios/publishing-credentials) including the .p8 file, Issuer ID and Key ID. Run **Publish App** and assign the processed build to eligible internal testers through TestFlight. Try canceling the share sheet and returning to the same event.

For a comparison that exercises the phone’s hardware, [build the NFC reader in Despia](https://blog.despia.com/capacitor-app-rejected-native-nfc-equipment-lookup). Scan the same test tag in both installations. Compare the record each opens, then cancel a second scan and check that neither app repeats the first action.

## Can you keep your original store listings?

A separate test app cannot become an update to a different package. Before moving an existing listing, confirm the original identifiers, signing access, entitlements and upload credentials with your team and Despia. Test an actual upgrade on a device with saved data. Check sign-in, purchased access, notification delivery and local files. Keep the original implementation if any essential plugin still lacks a working replacement.

For the intended release identity, complete the listings, privacy disclosures and reviewer access. Select the build in App Store Connect and [submit it for review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). In Play Console finish Data safety and App access, meet any [closed test requirement](https://support.google.com/googleplay/android-developer/answer/14151465) and [send the production release for review](https://support.google.com/googleplay/android-developer/answer/9859348).

If Lovable supplies the web interface, [compare the Lovable and Capacitor setup with Despia](https://blog.despia.com/lovable-capacitor-vs-despia-for-native-apps) before deciding what to keep in your project.