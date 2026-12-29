---
title: "From Cursor Web App to a First iOS and Android Build"
seoTitle: "From Cursor Web App to a First iOS and Android Build"
seoDescription: "Publish a Cursor web app on the App Store and Google Play with Despia. Connect your deployed URL, test both builds and add haptics after a successful save."
datePublished: 2026-12-28T15:44:27.599Z
cuid: cmy7g6voe000002r01ovqbaat
slug: cursor-web-app-first-ios-android-build
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2514ee7b-8ee8-4ebe-abca-458932d6aeec.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2514ee7b-8ee8-4ebe-abca-458932d6aeec.png
tags: javascript, react, mobile-development

---

You’ve built your web app in Cursor. How do you publish it on the App Store and Google Play? You can keep your existing code and hosting. [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=cursor-web-app-first-ios-android-build&utm_content=home_1) builds the iPhone and Android apps from the web address you give it.

## Connect your Cursor project to Despia

[Create your app in Studio](https://v3.despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=cursor-web-app-first-ios-android-build&utm_content=studio_1) and put the published URL into **Dynamic App Store Source**. Use the HTTPS address a customer can open outside Cursor. If your project only runs locally, try this request in Cursor.

> Read <https://setup.despia.com/platform-support/cursor>. Help me deploy this web app to my hosting provider. Show me the customer URL I should use in Despia. Make sure opening it signed out returns me to the right page after login. Keep the existing authentication and database.

Open the URL in a fresh tab on a phone. Choose a display name, app icon, bundle ID for iOS and package name for Android. Enter publishing credentials in Despia, away from the agent chat.

## Submit the iPhone build

1. [Register the required identifiers](https://setup.despia.com/deployment/apple-ios/automatic) and create an iOS app in App Store Connect with the same main bundle ID.
2. Under **Publish → iOS → Build Settings → Add Development Team**, upload the [App Manager .p8 key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) and enter the Key ID and Issuer ID. Save and select **Publish App**.
3. Assign the processed build to an internal TestFlight group. Invite an eligible tester to install it. Change a preference and check the same account in your browser.
4. Complete the store information and privacy details. Supply reviewer access and explain where to find preferences. Select the tested build, click **Add for Review** and [submit to Apple](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

## Take the Android build to Google Play

For a quick test outside Play, select **APK** under **Publish App → Google Android**. To publish, copy the package from **Project → Android → Bundle ID**, register it in Play Console and create your app. [Build a signed AAB in Despia](https://setup.despia.com/deployment/google-android/automatic) and upload it to an internal release. Complete signing, choose testers and send the opt-in link after rollout.

Try saving a setting with the network disconnected. A failed request should leave a retry option. Complete the listing, Data safety and App access. Check [testing requirements](https://support.google.com/googleplay/android-developer/answer/14151465) and, once eligible, [select the tested bundle for production](https://support.google.com/googleplay/android-developer/answer/9859348). Send pending changes for review.

## Optional — ask Cursor to add feedback after a successful save

If you want the interaction below at launch, add it before store review. Try the temporary button only on your test page and keep it out of the customer build.

## Give Cursor the exact Despia call

You can optionally [connect the Despia documentation](https://setup.despia.com/mcp-server) to your [MCP client](https://cursor.com/docs/context/mcp). Use `https://setup.despia.com/mcp` as the remote server URL if your client supports HTTP. The link in this prompt also works without a connection.

> Read <https://setup.despia.com/native-features/haptic-feedback>. Find the existing preference form and the request that saves it. Use the despia-native NPM package in the client. Trigger success feedback once when the server returns the requested setting. Keep the visible confirmation. Test a rejection and a mismatch as well as success.

## Try the command in the installed app

Install the SDK with NPM using `npm install despia-native`. In a client-rendered React project, add this temporary control to an internal test page and deploy it.

```jsx
import despia from 'despia-native'

export default function NativeTest() {
  return (
    <button type="button" onClick={() => {
      if (navigator.userAgent.toLowerCase().includes('despia')) {
        despia('successhaptic://')
      } else {
        window.alert('Open this test inside the installed app.')
      }
    }}>
      Test native feedback
    </button>
  )
}
```

The browser message is intentional. The runtime check chooses a user interface path and should never authorize access to data.

## Move feedback from a test button to a confirmed save

After the isolated button works, ask Cursor to locate a real save operation. A tap means the customer tried to save. The success feedback belongs after the server accepts that change. This example uses an existing signed-in preferences endpoint. Replace the path and field names with the ones from your application.

Assume the endpoint accepts `{"units":"metric"}` and responds with the persisted choice. For example, the successful response could be this application-defined object.

```json
{ "saved": true, "preferences": { "units": "metric" } }
```

Create `Units.jsx` in the same client-rendered project. The component checks both the HTTP response and `result.preferences.units`. That catches a server returning a different value even when the HTTP request succeeded.

```jsx
import { useState } from 'react'
import despia from 'despia-native'

export default function Units() {
  const [units, setUnits] = useState('metric')
  const [busy, setBusy] = useState(false)
  const [notice, setNotice] = useState('')

  async function save() {
    if (busy) return
    setBusy(true)
    setNotice('Saving…')
    try {
      const response = await fetch('/api/preferences/units', {
        method: 'PUT', headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ units })
      })
      if (!response.ok) throw new Error('Request failed')
      const result = await response.json()
      if (result.saved !== true || result.preferences?.units !== units) {
        throw new Error('Save not confirmed')
      }
    } catch {
      setNotice('Could not confirm the change. Check your settings and retry.')
      return
    } finally {
      setBusy(false)
    }
    setNotice('Saved ' + units)
    if (/despia/i.test(navigator.userAgent)) despia('successhaptic://')
  }

  return <section>
    <label>Units
      <select value={units} disabled={busy} onChange={event => {
        setUnits(event.target.value)
        setNotice('')
      }}>
        <option value="metric">Metric</option>
        <option value="imperial">Imperial</option>
      </select>
    </label>
    <button type="button" disabled={busy} onClick={save}>Save units</button>
    <p role="status">{notice}</p>
  </section>
}
```

Have Cursor test three responses in your staging environment. A matching response should display **Saved metric**. A failed request and a mismatched response should show the retry message without sending the native command. Start the real control from the customer’s saved setting and keep any existing authentication and request protections in your API client.

## How do you test two accounts on one phone?

On the plan screen, [load the actual store prices with RevenueCat](https://blog.despia.com/cursor-revenuecat-subscription-prices-ios-android). Switch the order of the packages in your test data and check that the annual button still opens the annual product.

Then [connect the signed-in account to OneSignal](https://blog.despia.com/cursor-onesignal-push-notifications-user-login). Sign out of the first account and sign in as another tester. Verify that a new notification for the first customer stays off the shared phone.

## Can Cursor help customers fill in a form?

[Add a native document scanner to the Cursor project](https://blog.despia.com/cursor-mobile-app-native-document-scanner-ocr). Scan a two-page order and let the customer correct the recognized text before appending it to their notes. Cancel a second scan and check that the original work stays intact.

## How can Cursor catch a duplicate tap?

For a React project, [test the native haptic command with Cursor](https://blog.despia.com/react-mobile-app-haptics-cursor-codex). Save once and count the requests. Repeat with a failed response and expect none. If the test passes but tapping the lower edge of Save does nothing on iPhone, [check the button against the WebView safe area](https://blog.despia.com/webview-safe-area-bottom-bar-cursor-codex) before changing your handler.
