---
title: "Move a PWABuilder App to Despia for Apple Age Checks"
seoTitle: "Move a PWABuilder App to Despia for Apple Age Checks"
seoDescription: "Move your PWABuilder app to Despia, add Apple Declared Age Range with JavaScript, test on an iPhone and submit an update to your App Store listing."
datePublished: 2026-12-28T05:46:23.540Z
cuid: cmy6utrcq000102njdqsi5xid
slug: pwabuilder-ios-declared-age-range-audit
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0941f545-39e7-46ff-897e-a55bd7ffe230.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0941f545-39e7-46ff-897e-a55bd7ffe230.png
tags: ios, pwa

---

If you used PWABuilder to put your web app on the App Store and now need Apple’s Declared Age Range API, you can keep your existing website, backend and user accounts. Point a new [Despia iOS app](https://despia.com/) at the same production URL, enable **Age Assurance**, then call the native API from the JavaScript you already ship.

Your PWA manifest and service worker don’t expose Apple’s native age range API to JavaScript. If your current wrapper doesn’t provide a bridge for that request, adding a script to the website alone won’t do it. Despia provides that bridge in the new iOS build. You can keep deploying the web project from the same repository.

We’ll build a **Check age range** button that displays whether a shared range meets an example threshold of 18. We’ll also handle a declined request and a range that doesn’t answer the question. You can choose a different threshold for your feature.

## 1. Use your existing PWA as the source in Despia

Open the deployed PWA on your phone. Copy the HTTPS address a returning visitor should open, for example `https://app.example.com/home`. Use the actual page, rather than the manifest URL, a ZIP file or a PWABuilder download. If the manifest has a relative `start_url`, open it against the production site and copy the resulting address.

1. [Create your project in Despia](https://despia.com/). In **Dynamic App Store Source**, enter that HTTPS URL.
2. Set the app name, launch artwork and icon. For an update, use the **existing iOS bundle ID** from your App Store Connect record and the Apple team that owns it. For a new listing, register your new identifier and create the corresponding app record.
3. In Despia Editor, open **App → Addons → Age Assurance** and enable it. Leave the existing PWABuilder release available while you test the replacement.

Your website can keep serving browser visitors during the migration. The next step adds a button to the web project. Only a supported installed build will enable it.

## 2. Enable Declared Age Range for the same iOS app

Open Apple’s [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/identifiers/list). Select the App ID matching the bundle ID you entered in Despia. Enable **Declared Age Range** under **Capabilities** and save. If the option is missing, check **Capability Requests** on the same identifier.

Regenerate the [provisioning profile](https://developer.apple.com/account/resources/profiles/list) used to sign the build after enabling the capability. Make sure the next build uses that updated profile. A profile created before the capability was enabled can leave you with a signed app that still reports the feature as unavailable.

The [Despia Age Assurance reference](https://setup.despia.com/native-features/age-assurance) lists iOS 26.2 as the minimum for this integration. Plan a fallback for earlier devices. Test with a supported physical iPhone.

## 3. Add the Despia SDK to your PWA

If your web app uses NPM, run this in the folder that contains its `package.json`.

```bash
npm install despia-native
```

Add these elements to a settings page you control. Put them in the top-level document. A widget running inside an iframe cannot initiate this request.

```html
<button id="range" type="button" disabled>Check age range</button>
<p id="answer" role="status">Device check unavailable here</p>
```

Load the following module after that markup. For example, in a Vite project save it as `src/range.js` and add `<script type="module" src="/src/range.js"></script>` to the page. If your PWA already handles native age replies centrally, move the result handling into that existing handler. The window has one callback slot.

```javascript
import despia from 'despia-native'

const check = document.querySelector('#range')
const answer = document.querySelector('#answer')
let pending = null

window.onAgeAssuranceResult = verdict => {
  if (!pending || verdict?.requestId !== pending) return
  pending = null
  check.disabled = false

  if (verdict.status === 'declined') {
    answer.textContent = 'You chose not to share your range.'
    return
  }

  const gate = verdict.ok === true && verdict.status === 'shared'
    ? verdict.gates?.['18'] : null

  answer.textContent = gate === true ? 'The range meets 18.' :
    gate === false ? 'The range is below 18.' :
    'No definite answer available.'
}

if (despia.ageAssuranceAvailable === true &&
    despia.ageAssuranceProvider === 'apple') {
  check.disabled = false
  answer.textContent = 'Ready to check on this iPhone.'
  check.onclick = () => {
    pending = crypto.randomUUID()
    check.disabled = true
    answer.textContent = 'Waiting for your iPhone…'
    despia('ageassurance://check?id=' + pending + '&gates=18')
  }
}
```

**Using plain HTML?** Put the JavaScript inside a `<script type="module">` block after the button. Replace just the first import with the CDN equivalent below. Use one import per module.

```javascript
import despia from 'https://cdn.jsdelivr.net/npm/despia-native/+esm'
```

Deploy the updated web files to the same HTTPS origin. If your service worker caches the page or bundle, test your normal update process. Confirm that a returning visitor receives the button before you test the native behavior.

## 4. Read the result without guessing anyone’s age

The app registers `window.onAgeAssuranceResult` before opening the system flow. That lets the person take time to respond. The SDK echoes the ID you sent. Here is a shortened, illustrative callback with a sample ID.

```json
{
  "requestId": "demo-1",
  "ok": true,
  "provider": "apple",
  "status": "shared",
  "ageLower": 13,
  "ageUpper": 15,
  "gates": { "18": false }
}
```

For a matching request, this example displays **The range is below 18.** The value you want is `verdict.gates['18']`. If you change the threshold, change the requested age, the property you read and the copy on screen together.

| Result | What the screen should do |
| --- | --- |
| Shared range with `true` | Show that the range meets the threshold. |
| Shared range with `false` | Show that the range falls below it. |
| Shared range with `null` or a missing key | Keep the answer unresolved. |
| Person declines sharing | Respect the choice and leave the rest of the page usable. |
| Device unavailable or request fails | Keep the fallback visible. Never classify the person from an error. |

This is a display example. Client-side results can be modified. For protected features, design server-side enforcement separately. The API alone cannot establish legal compliance. If people share a device, clear the displayed result and call `despia('ageassurance://forget')` inside Despia on logout. Invalidate outstanding request IDs before switching users.

## 5. Build with Despia and test the update in TestFlight

In **Publish → iOS → Build Settings**, choose **Add Development Team** if you haven’t connected it yet. Follow the [Despia iOS publishing guide](https://setup.despia.com/deployment/apple-ios/automatic) to provide the App Store Connect **App Manager** API key, Key ID and Issuer ID. Keep the private key out of your PWA and repository.

Select a fresh build number and the version for your intended release. Choose **Publish App** for iOS. Enabling Age Assurance links a native dependency, so a web deploy cannot update the old PWABuilder binary. After Apple processes the new build, make it available to your internal TestFlight group.

Run these checks on a dedicated test device before submitting.

1. **Upgrade path.** For an existing listing, start with the previous app and a test account. Install the TestFlight update over it. Verify sign-in, saved state, links and any push routing. Reusing the URL doesn’t guarantee local storage or session continuity.
2. **Native request.** Visit settings on a supported iPhone. Expect **Ready to check on this iPhone.** Tap once and wait. Verify that the actual response replaces the waiting message. If sharing is declined, the app must not label the user underage.
3. **Website.** Open the identical URL in Safari. The native action should stay unavailable. Your ordinary web experience should still work.
4. **Missing capability.** If the installed app looks like Safari, inspect `despia.ageAssuranceReason`. For `not_configured`, check the addon, profile and build number. For `os_unsupported`, repeat on a supported iPhone.

## 6. Release the Despia build through your existing listing

In App Store Connect, open the matching app, create or select the version for this update and [choose the tested build](https://developer.apple.com/help/app-store-connect/manage-builds/choose-a-build-to-submit/). Update the listing and privacy responses for what you actually ship. Give App Review a working test login if needed and the exact steps to reach **Check age range**. Submit the version for review.

After approval and release, users who install the update receive the Despia build. Browser visitors can continue using your PWA. If you also ship Android, the [Google Play Age Signals walkthrough](https://blog.despia.com/android-webview-play-age-verification-required) covers the separate Android setup and verification flow.

[Start with your existing PWA URL in Despia](https://despia.com/). Your first milestone is one working native request from the same settings page you already maintain.
