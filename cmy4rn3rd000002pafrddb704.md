---
title: "How to Turn a Grok Build App Into an iOS and Android App"
seoTitle: "How to Turn a Grok Build App Into an iOS and Android App"
seoDescription: "Turn a Grok Build web app into an iOS and Android app with Despia. Install a first build, add native sharing and prepare your app for both stores."
datePublished: 2026-12-26T18:41:41.820Z
cuid: cmy4rn3rd000002pafrddb704
slug: grok-build-mobile-app-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/1ce693ea-2e29-4f4f-9955-f0c0a8cd4565.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/1ce693ea-2e29-4f4f-9955-f0c0a8cd4565.png
tags: ios, android, mobile-development, grok

---

Want to put your Grok Build app on the App Store and Google Play? Take the web app you already published, connect it to [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=grok-build-mobile-app-ios-android&utm_content=home_1) and build both mobile apps from the same URL. We’ll install the app first and then add an iOS and Android share sheet so customers can send someone a booking link.

## From the Grok Build preview to your mobile app

In [Grok Build Apps](https://docs.grok.com/build/agents-window/cloud-agent/apps), publish the preview and copy the HTTPS address you chose for your app. If you host the project yourself, copy the live address from your host.

[Open Despia Studio](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=grok-build-mobile-app-ios-android&utm_content=studio_1), create a project and paste that address into **Dynamic App Store Source**. For example, if customers book at `https://example.com/book`, use that page. The Grok conversation URL would send them to your workspace.

Give the app a name and icon. Set the Android package name and iOS bundle ID. These identify your app in the stores.

## Install your Grok Build app on iPhone or Android

For an iPhone, follow [Despia’s iOS instructions](https://setup.despia.com/deployment/apple-ios/automatic) to set up the Apple identifier and App Store Connect record. Connect your team under **Publish → iOS → Build Settings → Add Development Team** and publish the iOS build. When it finishes processing in App Store Connect, add it to an internal TestFlight group. Invite an eligible tester to install it through TestFlight.

For Android, open **Publish App → Google Android**, choose **APK** and build. Download the APK to your phone and install it. [Despia’s Android walkthrough](https://setup.despia.com/deployment/google-android/automatic) covers signing and the Google Play build.

Tap the new icon. You should be able to choose a booking time without signing into Grok. Keep any customer sign-in your service requires.

## Submit your Grok Build app to both stores

Use a test booking calendar and include access instructions for reviewers. If you include the optional share button below, test a link on a second phone before you submit.

* **Google Play**. Return to Despia and choose the signed Android App Bundle (AAB) for Google Play. Create your listing in Play Console, fill out app access and Data safety and test the bundle through Play. Check [production eligibility](https://support.google.com/googleplay/android-developer/answer/14151465), then [create your production release](https://support.google.com/googleplay/android-developer/answer/9859348). Review the pending changes in Publishing overview and send them for review.
* **App Store**. Open your app in App Store Connect. Select the build you tested, upload screenshots of the booking process and complete privacy and review details. Click **Add for Review**, then [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/) in the submission.

[Create your mobile app from your Grok Build URL](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=grok-build-mobile-app-ios-android&utm_content=home_2).

## Can I add native features from Grok Build?

Yes. For a project using NPM, ask the agent to install `despia-native` in the web package. Connect [Despia’s documentation through MCP](https://blog.despia.com/despia-mcp-server-stop-burning-credits-on-bad-code) to look up the feature and its build requirements.

## Share an appointment option from the native share sheet

Suppose a customer wants to send a 30-minute appointment option to a friend before booking. Keep your existing public booking page. Despia opens the [native share sheet](https://setup.despia.com/native-features/share-dialog) with a message and a link to that option. The customer chooses where to send it.

> Use Despia Docs if connected and read <https://setup.despia.com/native-features/share-dialog>. Find my public booking route and its allowed duration IDs. Add Share to the existing picker. Send only the published booking origin, path and selected duration. Never include a preview token, session ID, name or private booking reference. Show how the receiving page handles an invalid duration.

Ask Grok Build to add these elements to a test page. The JSON belongs to your web application. The native command doesn’t supply your booking options.

```html
<fieldset id="durations"><legend>Appointment length</legend></fieldset>
<p id="selection" role="status">Choose a duration</p>
<button id="share" type="button" disabled>Share this option</button>
<a id="public-link" hidden>Open booking page</a>
<script type="application/json" id="choices">
[
  { "id": "short", "minutes": 15 },
  { "id": "standard", "minutes": 30 },
  { "id": "extended", "minutes": 60 }
]
</script>
```

Load the following in a bundled browser module after the page elements exist. In a React project, keep the same data and use the existing radio group’s change handler for the native call.

```javascript
import despia from 'despia-native'
const choices = JSON.parse(document.querySelector('#choices').textContent)
const group = document.querySelector('#durations')
const selection = document.querySelector('#selection')
const native = /despia/i.test(navigator.userAgent)
const share = document.querySelector('#share')
const link = document.querySelector('#public-link')
const requested = new URLSearchParams(location.search).get('duration')
for (const choice of choices) {
  const label = document.createElement('label')
  const input = document.createElement('input')
  input.type = 'radio'
  input.name = 'duration'
  input.value = choice.id
  label.style.display = 'block'
  label.style.padding = '14px'
  label.append(input, choice.minutes + ' minutes')
  group.append(label)
  input.onchange = () => {
    if (!input.checked) return
    selection.textContent = 'Selected ' + choice.minutes + ' minutes'
    const url = new URL('https://example.com/book')
    url.searchParams.set('duration', choice.id)
    link.href = url.href
    link.hidden = false
    share.disabled = !native
    share.onclick = () => {
      if (!native) return
      const message = choice.minutes + ' minute appointment'
      despia('shareapp://message?=' + encodeURIComponent(message) +
        '&url=' + encodeURIComponent(url.href))
    }
  }
  if (requested === choice.id) {
    input.checked = true
    input.dispatchEvent(new Event('change'))
  }
}
```

Replace `https://example.com/book` with the public route that renders this picker. On the web, the customer can copy the displayed link. The native Share button becomes available after selection inside Despia.

`choices[1].minutes` is 30. Its ID is `standard`, so the link is `https://example.com/book?duration=standard`. Opening it selects the matching radio button. Nothing books an appointment or opens the share sheet automatically. A missing or unknown ID leaves the choice open.

## Test both ends of the invitation

Publish the change and install the build. Choose 30 minutes, tap Share and dismiss the sheet. The selected option should remain available. Now send a test link to another phone that has never signed in to Grok Build. If it opens the workspace login, check the destination origin. If the page opens with no selection, compare the received duration with the current list of IDs.

Before accepting a real booking, check availability and price on the server. A shared link can be changed by its recipient. Opening the share sheet gives you no proof that a message was delivered.

## What if a booking has an age restriction?

If the product needs an age signal, [add a native age request to the Grok Build app](https://blog.despia.com/grok-build-cursor-web-app-age-callback) before the restricted step. Test the invitation on a second phone where the recipient declines to share. Keep the public booking details readable where appropriate and handle the missing result explicitly.

When your web deployment itself fails, [fix the Grok Build publishing step](https://blog.despia.com/grok-build-publish-failed-before-mobile-launch) before generating another mobile build. Confirm the intended URL opens on a second phone.