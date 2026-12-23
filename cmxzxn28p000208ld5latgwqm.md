---
title: "Why Your Lovable App Still Shows the Old Screen After Publish"
seoTitle: "Lovable OTA Updates on iOS and Android with Despia"
seoDescription: "Fix stale Lovable screens in a Despia mobile app. Check the published URL, service worker and local server before a rebuild."
datePublished: 2026-12-23T09:30:00.000Z
cuid: cmxzxn28p000208ld5latgwqm
slug: lovable-ota-updates
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dc845368-b284-4aef-8914-977dfeec9fea.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dc845368-b284-4aef-8914-977dfeec9fea.png
tags: ios, android, webview, ota, lovable

---

**A layout fix on a Lovable site can reach an installed Despia app without a store release.** The phone still needs to load the updated web assets. If a laptop shows the new Save button but an iPhone shows the old form, first compare the production URL and frontend version on both devices.

That distinction is why Despia is a strong fit for teams that ship frequent web fixes. You can correct or roll back a web deployment while keeping the installed binary in place. The first troubleshooting question is which layer owns the screen.

## Is the screen actually part of your web deployment?

Check how the app was built. If the form lives in a separate React Native project, publishing your website leaves that bundled screen untouched. The [Lovable and Despia comparison](https://setup.despia.com/platform-support/lovable) explains the two release paths.

If Despia loads the form from your published web app, put a small build label on a test screen, such as `form-42`. Use a value shipped with the frontend. A version number fetched from an API can give a false positive because old JavaScript can still request new data.

## What does the production URL serve?

Open the exact address configured in Despia in a private browser window. Follow the same login steps and visit the affected route. Compare the hostname after redirects with the address in Studio. A Lovable preview and a custom production domain can show different revisions.

| What you observe | Where to look next |
| --- | --- |
| Private browser and phone both show the old label | Production deployment, domain or hosting cache |
| Browser shows the new label but one phone stays behind | The device’s cached web assets and update path |
| Label changed but the form looks old | Account flags, route selection and conditional rendering |
| Online launch works but offline launch shows the previous revision | Whether the offline build finished updating |

## Could a service worker be serving the old bundle?

Despia’s [OTA troubleshooting guide](https://setup.despia.com/roadblocks/runtime/no-ota-updates) flags PWA plugins as a common cause. Check the project for `vite-plugin-pwa` or Workbox and inspect which requests the registered worker handles. A worker can answer a navigation from an older cached page even after the host has deployed a new one.

Ask Lovable to help isolate the cause before editing anything.

> Find where this project registers service workers. Show how navigation requests and versioned JavaScript files are cached. Identify what activates a new worker and what an existing installation does on its next launch. Leave the project unchanged.

Save any work in progress, fully close the app, wait a few seconds and relaunch online. Keep an affected installation for the retest. A fresh installation alone can hide the exact upgrade problem your customers face.

## What changes if you use Despia Local Server?

With `@despia/local`, the installed app serves downloaded web assets from localhost after the initial download. It can start from its existing copy while an update arrives in the background. Confirm Local Server is enabled in Despia. Check that the [asset manifest](https://setup.despia.com/local-server/reference) at `/despia/local.json` contains the expected files and that `deployed_at` changed with the new deployment. Test an online refresh before going offline again.

## When do you need another store release?

A layout correction can use the existing web deployment. A new native SDK, entitlement or permission declaration missing from the installed build requires a new binary. Requesting access already declared in the build is a separate step. Ship that build first and keep a working path for people on older versions. For a material change in what the app does, review the store rules before release.

## How can an iOS app remember a preference after a web update?

Consider a reading app that adds a large-text mode. After the web deployment, a returning reader should keep their choice. On a build that supports [Despia Storage Vault](https://setup.despia.com/native-features/storage-vault), you can keep a small preference outside the web bundle. Despia uses iCloud Key Value Store on iOS and Android Key/Value Backup on Android. Account settings and backup availability affect recovery. Design for a missing value.

Run `npm install despia-native@1.0.28`. Put these functions in a client module. Call the writer when the reader changes the setting and the reader when opening the screen.

```javascript
import despia from 'despia-native'

function inApp() {
  return typeof window !== 'undefined' && /despia/i.test(navigator.userAgent)
}

export function saveTextMode(large) {
  const mode = large ? 'large' : 'normal'
  if (!inApp()) return localStorage.setItem('readerTextMode', mode)
  return despia('setvault://?key=readerTextMode&value=' + mode + '&locked=false')
}

export async function readTextMode() {
  if (typeof window === 'undefined') return 'normal'
  try {
    const mode = inApp()
      ? (await despia('readvault://?key=readerTextMode', ['readerTextMode'])).readerTextMode
      : localStorage.getItem('readerTextMode')
    return mode === 'large' ? 'large' : 'normal'
  } catch {
    return 'normal'
  }
}
```

Render a readable default immediately. Apply the stored setting when it arrives unless the reader has already changed it. Use a unique key that does not collide with an existing browser global. The watched key must match the query key exactly. A missing value or timeout should leave the default usable. Catch write failures in the settings screen. Dispatching a write does not confirm cloud synchronization.

Try a fresh install, change the font size, close and reopen, then deploy a color change and check the same device again. Test another device separately. Browser storage and the native vault are separate. The sample uses one shared preference key across accounts in this installation. Keep private account data and paid access decisions out of this example.

For a value that requires biometric confirmation, the [Vault reference](https://setup.despia.com/native-features/storage-vault) documents `locked=true` on write. Check cancellation and unavailable biometrics on your target builds before making a locked read part of startup.

## Verify the update on the original phone

Follow [Despia’s update guide](https://setup.despia.com/best-practices/updates/overview) for the delivery mode you use. Confirm the new label and the actual fix on the same installation that showed the bug.

## Does a new hardware feature need another build?

Suppose your release changes the label layout and adds Bluetooth printing. The layout can come from your published site. A binary missing the Bluetooth capability still needs a native release. Verify the two changes separately using the [printer integration checklist](https://blog.despia.com/lovable-bluetooth-label-printer-ios-android) and compare the [Lovable Native and Despia release paths](https://blog.despia.com/lovable-native-vs-despia).

[Build your Lovable mobile app with Despia](https://despia.com/) and verify a small layout fix on the installed app.

*Technical references checked on December 22, 2026. The JavaScript examples were checked with simulated responses. Test the native behavior in your own configured build before release.*