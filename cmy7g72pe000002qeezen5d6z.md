---
title: "Turn a Svelte or SvelteKit Web App Into a Mobile App"
seoTitle: "Turn a Svelte or SvelteKit Web App Into a Mobile App"
seoDescription: "Publish your Svelte or SvelteKit web app on iOS and Android with Despia. Keep server routes online, test form actions and add native feedback after a save."
datePublished: 2026-12-28T15:44:36.686Z
cuid: cmy7g72pe000002qeezen5d6z
slug: sveltekit-web-app-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2a655154-26a9-4c07-85d4-9d038a58985c.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/2a655154-26a9-4c07-85d4-9d038a58985c.png
tags: javascript, mobile-development, svelte, sveltekit

---

If you’ve built a web app in SvelteKit, do you have to export every page to HTML to get it onto the App Store and Google Play? You can keep your server routes, form actions and authentication. [Despia](https://despia.com/) builds the iPhone and Android apps using the Svelte site you already host.

## Connect the Svelte app you already deployed

[Create a project in Despia Studio](https://v3.despia.com/) and paste your published URL into **Dynamic App Store Source**. For a field service app you might choose `https://example.com/jobs`. Tap the icon and the technician gets their own assignments after signing in. A URL for a specific job would take everyone to the same record.

If your site already works on the phone, skip the deployment steps below. Add your app name, icon, iOS bundle ID and Android package name in Studio. You can make a first build before editing a Svelte component.

## Which Svelte build goes on the server?

| What your app uses | What to deploy |
| --- | --- |
| Svelte with Vite and a separate API | Publish the frontend to your host and keep the API reachable from the deployed origin |
| SvelteKit with prerendered pages | Use the output from your configured [static adapter](https://svelte.dev/docs/kit/adapter-static) and check direct links |
| SvelteKit with server actions, private data or request-time rendering | Deploy with [an adapter for your host](https://svelte.dev/docs/kit/adapters) that can execute the server code |

Suppose the job page posts to a `+page.server.js` action. Uploading a directory of static pages won’t run that action. Keep your current server deployment. If you run your own Node server using [adapter-node](https://svelte.dev/docs/kit/adapter-node) with its default output directory, the build and start commands are below.

```bash
npm run build
node build
```

Use your host’s HTTPS address in Despia. For a deployment behind a reverse proxy, check the origin configuration in the adapter guide if the form renders but the POST fails. Keep the request protection enabled.

## Install your Android app and take it to Google Play

1. Copy **Project → Android → Bundle ID** from Despia. Register that package in Play Console and create the listing.
2. In **Publish App → Google Android** choose APK for direct installation on your own phone. For Play [generate the signed Android App Bundle](https://setup.despia.com/deployment/google-android/automatic) and download the AAB.
3. Create a release on the internal testing track, complete the signing prompts and upload the bundle. Add testers, roll out and send them the opt-in link.
4. Assign a job to the test user on desktop. Open the installed app, complete the job and refresh the desktop queue. The job should leave the list. Try a second technician who lacks permission and check the server rejects the change.
5. Add screenshots, a review account with an open job, privacy details and Data safety answers. Check [closed testing requirements](https://support.google.com/googleplay/android-developer/answer/14151465). Once eligible, [prepare a production release](https://support.google.com/googleplay/android-developer/answer/9859348) with the tested bundle and send pending changes for review.

## Submit the same SvelteKit project to Apple

[Register your iOS identifiers](https://setup.despia.com/deployment/apple-ios/automatic) with the Apple Developer team and select the main bundle ID when creating the App Store Connect record. Generate a team API key with the App Manager role. In Despia open **Publish → iOS → Build Settings → Add Development Team**. [Supply the .p8 file, Key ID and Issuer ID](https://setup.despia.com/deployment/apple-ios/publishing-credentials). Keep the private key outside your project.

Choose **Publish App** for iOS. After processing, assign the build to a TestFlight internal group. Invite an eligible tester. Try opening a detail page, sending the form and returning to the list. Confirm the original job remains complete after you reopen the app.

Attach that build to the listing. Include screenshots, privacy information and a safe test assignment. Click **Add for Review**, then [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). If you want the feedback below at launch, test it before submitting.

## Optional — feel a tap when SvelteKit confirms the job

Run `npm install despia-native` in the frontend package. This example uses [SvelteKit’s use:enhance](https://svelte.dev/docs/kit/form-actions#Progressive-enhancement-use:enhance) with an existing named action called `complete`. Keep the permission and database checks inside your server action. After a successful write, have it return `{ completed: true }`. If your existing action redirects instead, the success branch below won’t run.

For Svelte 5.29 and newer, [fromAction](https://svelte.dev/docs/svelte/svelte-attachments#fromAction) lets you use the form action as an attachment. In the page that already displays the job, adapt the form like this. Keep the existing inputs your action requires.

```svelte
<script>
  import { enhance } from '$app/forms'
  import { fromAction } from 'svelte/attachments'
  let { data, form } = $props()
</script>

<form method="POST" action="?/complete" {@attach fromAction(enhance, () => () => {
  return async ({ result, update }) => {
    await update()
    if (result.type !== 'success' || result.data?.completed !== true) return
    if (!navigator.userAgent.toLowerCase().includes('despia')) return
    const { default: despia } = await import('despia-native')
    despia('successhaptic://')
  }
})}>
  <input type="hidden" name="jobId" value={data.job.id} />
  <button type="submit">Complete job</button>
</form>
<p role="status">{form?.completed ? 'Job complete' : form?.message ?? ''}</p>
```

The hidden ID tells the server which job the user chose. The server must still authorize that job. Return a safe message with a failed action for a rejected change. Test the form with a job that stays visible after completion. If the job disappears from the queue, keep the confirmation on the parent screen.

The site displays the same confirmation in a browser. The installed app also requests [native success feedback](https://setup.despia.com/native-features/haptic-feedback) on supported devices. For a technician working away from Wi-Fi, [check the SvelteKit offline manifest](https://blog.despia.com/sveltekit-mobile-app-offline) before promising offline access.

## Connect the SvelteKit job screen to equipment

A technician can [scan an NFC tag](https://blog.despia.com/sveltekit-nfc-mobile-app) to select the machine, then [connect to a Bluetooth device](https://blog.despia.com/sveltekit-bluetooth-ble-svelte-5) for a reading. Keep the equipment ID visible. If the technician selects a different machine, clear the previous reading before accepting another one.

For an ad-supported Svelte app, the [AdMob walkthrough](https://blog.despia.com/svelte-admob-interstitial-rewarded-ads) covers a different interaction. Check that navigating away and back doesn’t cause one tap to request two ads.

[Build your mobile app from the live Svelte URL](https://despia.com/).
