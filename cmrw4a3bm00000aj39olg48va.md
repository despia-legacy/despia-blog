---
title: "Base44 App Store Rejection: Guideline 4.2 and 4.8"
seoTitle: "Base44 App Store Rejection: Guideline 4.2 and 4.8"
seoDescription: "A Base44 App Store rejection usually comes down to Guideline 4.8 and 4.2, not a hidden button. Here is what triggers each one and the full fix."
datePublished: 2026-07-22T13:27:20.162Z
cuid: cmrw4a3bm00000aj39olg48va
slug: base44-app-store-rejection-guideline-4-2-and-4-8
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/198feda5-25d8-44af-8fb7-325cb404559f.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/198feda5-25d8-44af-8fb7-325cb404559f.png
tags: ios-app-development, appstore, base44

---

If your Base44 app was rejected by Apple, should you rebuild it with Despia? Start with the guideline in the message. **4.2 concerns what people can do in your app. 4.8 concerns the login options you offer.** You can address both in a [Despia build](https://despia.com/) using your existing Base44 website, but they need different changes.

When the revised login flow is ready, [take your Base44 project through TestFlight and App Review](https://blog.despia.com/convert-base44-to-a-mobile-app-the-full-guide) with Despia.

## What did Apple ask you to change?

| What the notice describes | First thing to test |
| --- | --- |
| The experience is too similar to a website | Complete the main task on the installed iPhone app, starting signed out |
| The login service lacks an equivalent option | List the providers that actually create or authenticate the primary account |
| The reviewer could not reach a feature | Reproduce the path with the account supplied to App Review |

Check the [current App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/). If the message instead mentions unusual behavior or hidden functionality, use [the Base44 5.6 review guide](https://blog.despia.com/base44-app-rejected-under-guideline-5-6-the-fix).

## How do I improve the mobile experience under 4.2?

Suppose your Base44 app helps staff find equipment. On the website they type an asset number, open a record and report damage. If the equipment already carries NFC tags, the phone can remove a real step. Let staff scan a tag and open the matching record. Keep manual entry available when a tag is missing.

Publish the existing Base44 site, check it on a phone and use the HTTPS URL in Despia under **Dynamic App Store Source**. Follow the [NFC configuration](https://setup.despia.com/connectivity/nfc) for the capabilities and usage text required by the build. Install the new build on a supported phone before testing the scan.

Here is a small check for your client page. Install the NPM package with `npm install despia-native`. Place these controls beside your existing asset search.

```html
<button type="button" id="scanAsset" hidden>Scan equipment tag</button>
<output id="scanMessage" aria-live="polite"></output>
```

Run this in the client module after the controls mount. If you already own the global NFC listener, extend it there.

```javascript
import despia from 'despia-native'

const scan = document.querySelector('#scanAsset')
const message = document.querySelector('#scanMessage')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
scan.hidden = !isDespia
if (isDespia) {
  window.onNFCEvent = event => {
    if (event.type === 'read') {
      scan.disabled = false
      message.textContent = typeof event.data === 'string'
        ? event.data
        : 'Use the printed asset number.'
    }
    if (event.type === 'dismissed') scan.disabled = false
    if (event.type === 'error') {
      message.textContent = 'Could not read tag. Enter the number manually.'
      scan.disabled = false
    }
  }
  scan.onclick = () => {
    scan.disabled = true
    despia('nfc://read')
  }
}
```

For a sample text tag, a partial event might look like this.

```json
{"type":"read","data":"ASSET-1042"}
```

This check displays the value of `event.data`. To complete the feature, accept only your asset format, look up the record through the existing authenticated Base44 search and show a result only if the user has access. Don’t navigate to arbitrary URLs or treat possession of a tag as proof of authorization. [The complete Base44 NFC guide](https://blog.despia.com/base44-nfc-mobile-app) covers the scan workflow.

Test a valid asset, a tag from another workspace and a cancelled scan. If your product has nothing to do with physical objects, choose a feature that serves its own workflow. An unrelated scanner won’t address the underlying product concern.

## What does 4.8 require me to check?

For third-party or social login used to create or authenticate a primary account, review the privacy requirements for an equivalent option and the exceptions in [Guideline 4.8](https://developer.apple.com/app-store/review/guidelines/#login-services). Sign in with Apple can be a suitable option. A service connected after login for a separate task may play a different role.

Check which system establishes your session. A Base44-managed account and a custom backend are separate integrations. For custom accounts, see [how to connect Apple credentials to Base44](https://blog.despia.com/base44-apple-login-native-sign-in). Test an existing customer using Hide My Email and check that the correct records return. Don’t rely on email matching to merge identities.

## What should I give the reviewer?

1. [Upload the corrected iOS build](https://setup.despia.com/deployment/apple-ios/automatic) when the native capabilities change. Check that the version submitted for review uses the tested binary.
2. Provide a working account and synthetic records. Explain any required hardware and the manual path. Follow Apple’s instructions for access or demonstration materials if the reviewer needs special equipment.
3. State the exact change and how to reach it. For the example, open Equipment, choose Scan equipment tag or enter ASSET-1042 and open the maintenance record.

Reproduce those steps from a clean installation before replying. Switching the packaging tool by itself cannot guarantee approval.
