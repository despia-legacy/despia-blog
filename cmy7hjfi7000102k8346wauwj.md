---
title: "Add OneSignal Push Alerts to a Codex Mobile App"
seoTitle: "Add OneSignal Push Alerts to a Codex Mobile App"
seoDescription: "Add native push notifications to your Codex web app with Despia and OneSignal. Choose when to ask on iOS and Android and verify delivery on a phone."
datePublished: 2026-12-28T16:22:12.773Z
cuid: cmy7hjfi7000102k8346wauwj
slug: codex-mobile-app-onesignal-push-permissions
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/76ab8e80-b97f-4b58-b6d8-d6bfc05f7ab6.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/76ab8e80-b97f-4b58-b6d8-d6bfc05f7ab6.png
tags: javascript, mobile-development, codex

---

If you built a booking app with Codex, you probably want to ask about push notifications when someone books a class. Why ask the moment they open the app, before they know what you’ll send?

With [Despia](https://despia.com/) and OneSignal, you can put an optional **Enable notifications** button on the confirmation screen. The reservation should still go through if the customer declines. Here’s how to choose the moment, read the phone’s answer and check that a real test alert arrives.

## Set up delivery before asking Codex for a button

Use the [Codex publishing walkthrough](https://blog.despia.com/codex-web-app-ios-android) to create the iOS and Android app records. Then work through [OneSignal setup in Despia](https://setup.despia.com/native-features/onesignal/introduction).

1. In OneSignal create an app and set up Native iOS and Native Android. For Apple, configure the push key, enable Push Notifications on your main identifier and register the notification service extension described in the guide.
2. Connect your Android Firebase project to OneSignal using its FCM credentials. Keep private keys out of the frontend and Codex chat.
3. In Despia open **App → Settings → Integrations → OneSignal**. Enable the integration and enter the OneSignal App ID. The REST API key belongs on a trusted backend.
4. Switch **Automatic Prompt** off in Studio. Rebuild both apps and install them. Leaving it on can trigger the system request before your confirmation screen appears.

The [permission reference](https://setup.despia.com/native-features/onesignal/reference) requires a V3 build made after the December 26, 2026 update for `nativePushStatus`. Older builds only return a boolean. Keep their existing flow until you can target the newer builds separately.

## Add the controls below the booking confirmation

From the web project install the SDK with NPM.

```bash
npm install despia-native
```

The booking itself has already succeeded. Neither of these buttons submits the form.

```html
<section id="alerts" hidden>
  <h2>Class notifications</h2>
  <p id="permission" role="status"></p>
  <button type="button" id="ask" hidden>Enable notifications</button>
  <button type="button" id="settings" hidden>Open settings</button>
  <button type="button" id="check">Check permission</button>
</section>
```

Load this browser module once after the confirmation renders. Checking permission is read-only. The only registration request is inside the Enable button.

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const panel = document.querySelector('#alerts')
if (isDespia && panel) {
  const label = panel.querySelector('#permission')
  const ask = panel.querySelector('#ask')
  const settings = panel.querySelector('#settings')
  const check = panel.querySelector('#check')
  panel.hidden = false

  check.onclick = async () => {
    ask.hidden = settings.hidden = true
    check.disabled = true
    label.textContent = 'Checking permission…'
    try {
      const { nativePushStatus } = await despia(
        'checkNativePushPermissions://', ['nativePushStatus']
      )
      const messages = {
        authorized: 'Notifications allowed.',
        provisional: 'Notifications delivered quietly.',
        ephemeral: 'Permission is temporary.',
        denied: 'Notifications blocked. You can change this in Settings.',
        notDetermined: 'Allow notifications for class changes?',
        disabled: 'Notifications are off. Enable them or check settings.'
      }
      panel.hidden = nativePushStatus === 'unavailable'
      label.textContent = messages[nativePushStatus] ?? 'Permission unknown.'
      ask.hidden = !['notDetermined', 'disabled'].includes(nativePushStatus)
      settings.hidden = !['denied', 'disabled'].includes(nativePushStatus)
    } catch {
      label.textContent = 'Permission check failed. Try again.'
    } finally {
      check.disabled = false
    }
  }

  ask.onclick = () => {
    ask.hidden = true
    label.textContent = 'Check permission after answering the prompt.'
    despia('registerpush://')
  }
  settings.onclick = () => {
    despia('settingsapp://')
  }
  check.click()
}
```

## Why does Android show two choices?

Here’s a sample SDK return value for an Android phone.

```json
{ "nativePushStatus": "disabled" }
```

The destructuring in the example reads the same field you would access as `response.nativePushStatus`. Android’s disabled value can mean the runtime permission is missing or notifications are turned off. It doesn’t prove the customer declined. On iOS, denied directs the person to Settings. After returning, tap **Check permission** to refresh the screen.

## Have Codex test permission separately from delivery

> Read https://setup.despia.com/native-features/onesignal/reference. Test the confirmation screen with a fake SDK. Record calls for notDetermined, denied, disabled, authorized and unavailable. Assert that opening the screen never calls registerpush://, one Enable tap issues one request, and no notification action submits a second booking. Leave the real push audience untouched.

You can [connect Despia Docs MCP](https://setup.despia.com/mcp-server) if you want Codex to look up the reference during the test.

Finally, install through TestFlight or Google Play internal testing. Allow notifications, recheck permission and find the test device’s subscribed record in OneSignal. Send a harmless test message to that device alone with the app in the background. Verify the message arrives.

**Permission is only one part of delivery.** This example doesn’t schedule a class reminder. For account-specific alerts, [associate the signed-in customer with OneSignal](https://setup.despia.com/best-practices/backend/one-signal/user-session) and have your backend send the event to the intended recipient. Check the account switch on a shared phone before enabling real reminders.
