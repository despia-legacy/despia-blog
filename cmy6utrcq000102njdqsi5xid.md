---
title: "How to Add Apple Age Checks to a PWABuilder App With Despia"
seoTitle: "How to Add Apple Age Checks to a PWABuilder App With Despia"
seoDescription: "Move your PWABuilder iOS app to Despia. Keep the same PWA, add Apple Declared Age Range in JavaScript and ship an update through your App Store listing."
datePublished: 2026-12-28T05:46:23.540Z
cuid: cmy6utrcq000102njdqsi5xid
slug: pwabuilder-ios-declared-age-range-audit
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dddd9075-2cb7-467c-baf7-cdadb1fd86b7.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/dddd9075-2cb7-467c-baf7-cdadb1fd86b7.png
tags: ios, pwa

---

If you used PWABuilder to get your PWA onto the App Store, you already have most of what you need. Your website is live, your users have accounts and you have an iPhone app. Now you want to call Apple’s Declared Age Range API from JavaScript.

Where do you add it?

Your manifest tells the app which page to open. It doesn’t give that page access to Apple’s native age range API. If your current wrapper doesn’t expose the feature, you can [use Despia to build the next version of your iPhone app](https://despia.com/) from the same PWA.

You keep your hosting, frontend and backend. Despia adds the native integration, and you call it from your existing settings page.

To test the age request on iPhone, [build your existing PWA with Despia](https://blog.despia.com/publish-pwa-app-store-google-play-despia) and install it through TestFlight.

## Take the URL you used in PWABuilder

Open your PWA on your phone and go to the page you want people to see when they launch the app. If your manifest has a `start_url` of `/app`, for example, your full address might be `https://example.com/app`.

1. Create your iOS project in [Despia](https://despia.com/).
2. Paste that address into **Dynamic App Store Source**. Use the page customers actually open, without the manifest filename.
3. Add your app name and icon. If you’re releasing an update, use the bundle ID and Apple team that own your current App Store listing.
4. In the Despia Editor, open **App → Addons → Age Assurance** and turn it on.

There’s no PWABuilder ZIP to import. You’ll make the next change in the web project you already use to publish your PWA.

## Enable Declared Age Range on your Apple App ID

Open [Apple’s Identifiers page](https://developer.apple.com/account/resources/identifiers/list) and select the App ID for that bundle. Under **Capabilities**, enable **Declared Age Range** and save. If you don’t see the option, check **Capability Requests** for the same identifier.

Regenerate the [provisioning profile](https://developer.apple.com/account/resources/profiles/list) for the app and make sure your next build uses it. This is easy to miss when you’re updating an existing listing. Your previous profile may predate the capability.

The [Despia Age Assurance guide](https://setup.despia.com/native-features/age-assurance) lists iOS 26.2 as the minimum for this integration. Keep your ordinary web experience available to visitors and people using an unsupported device.

## Optional setup for Codex or Claude Code

If you’re editing your PWA with a coding agent, [Despia MCP](https://setup.despia.com/mcp-server) lets it search the SDK documentation while it works. For example, it can check how to tell a declined request from a shared age range that falls below your threshold.

Open a terminal in your PWA project and run just the command for your agent. If you prefer to edit the HTML yourself, skip to the SDK example.

**[Codex CLI](https://developers.openai.com/learn/docs-mcp)**

```bash
codex mcp add despia-docs --url https://setup.despia.com/mcp
```

**[Claude Code](https://code.claude.com/docs/en/mcp)**

```bash
claude mcp add --transport http despia-docs https://setup.despia.com/mcp
```

Start a new session and ask the agent to use `despia-docs` to find the Age Assurance callback and link to its source. Look for `window.onAgeAssuranceResult` in the answer. If the lookup fails, use the guide linked in the prompt or paste the relevant section into the chat.

## Add the SDK to your PWA

If you’re using an AI coding assistant, open your existing PWA project and paste this prompt.

> Use despia-docs if connected. Check Despia’s Age Assurance guide at <https://setup.despia.com/native-features/age-assurance>. Find my settings page and check how the project loads JavaScript. Reuse the existing Despia SDK or add it once using NPM for a bundled app or the CDN for plain HTML.
>
> Show a Check age range button only when the Apple provider is available. On tap, use the documented check command with a threshold of 18. Match the callback to the request ID. Show separate messages for meeting the threshold, falling below it, declining to share and an inconclusive result. Keep the public lineup available to everyone. Show a late-show suggestion only for a confirmed true result and clear it before each new check. Keep the browser experience unchanged. Show me the changed files and list the steps I still need to complete in Despia and Apple Developer.

If you publish HTML files, you can load the SDK from a CDN. Paste this example into a settings page you control, outside any iframe. Let’s use the answer to customize a public events calendar. Everyone sees the all-ages lineup. When the shared range meets the example threshold, the page also suggests a late show. Both listings are public.

For this example we’ll ask one question. Does the shared range meet 18? Use the threshold appropriate to your own feature.

```html
<h3>Tonight’s lineup</h3>
<p>6 PM · Open-air concert</p>
<p id="late-show" hidden>10 PM · Late jazz set</p>
<button type="button" id="check-age" hidden>Check age range</button>
<p id="age-answer" role="status"></p>

<script type="module">
  import despia from 'https://cdn.jsdelivr.net/npm/despia-native/+esm'

  const button = document.querySelector('#check-age')
  const answer = document.querySelector('#age-answer')
  const lateShow = document.querySelector('#late-show')
  let pending = null

  window.onAgeAssuranceResult = result => {
    if (!pending || result?.requestId !== pending) return
    pending = null
    button.disabled = false

    if (result.status === 'declined') {
      answer.textContent = 'You chose not to share your range.'
      return
    }

    const meetsAge = result.ok === true && result.status === 'shared'
      ? result.gates?.['18'] : null

    lateShow.hidden = meetsAge !== true
    answer.textContent = meetsAge === true ? 'Meets 18' :
      meetsAge === false ? 'Below 18' : 'No definite answer'
  }

  if (despia.ageAssuranceAvailable === true &&
      despia.ageAssuranceProvider === 'apple') {
    button.hidden = false
    button.onclick = () => {
      lateShow.hidden = true
      pending = crypto.randomUUID()
      button.disabled = true
      answer.textContent = 'Waiting for your iPhone…'
      despia('ageassurance://check?id=' + pending + '&gates=18')
    }
  }
</script>
```

Using a bundled web project? Run `npm install despia-native` in your web package. Move the script into the client module that runs after the button mounts and replace the CDN import with this NPM import.

```javascript
import despia from 'despia-native'
```

Use one loading method. If you already handle `window.onAgeAssuranceResult` in your app, add the logic there so you don’t overwrite another screen’s callback.

## What does Apple send back?

The line that starts the request is `despia('ageassurance://check?id=' + pending + '&gates=18')`. The response comes back through the callback you registered above. Here’s an abbreviated example with an illustrative request ID.

```json
{
  "requestId": "demo-1",
  "ok": true,
  "provider": "apple",
  "status": "shared",
  "gates": { "18": false }
}
```

For a matching request, the page shows **Below 18** and keeps the 6 PM concert visible. Change the sample gate to true in a local test and the 10 PM jazz set appears too. The late show is already in the HTML, so only use this pattern for public suggestions. You get the answer from `result.gates['18']`. The key is the age you asked about.

Why check more than `result.ok`? A person can decline to share and the request can still complete successfully. Your app should respect that choice. A missing or `null` answer also leaves the question open. Neither outcome means the person is under 18.

If you change the threshold, update the request, the key you read and the label together. A common mistake is asking for 16 and still reading `result.gates['18']`.

This example controls what the screen displays. A JavaScript value can be altered on the device. For protected actions, review [Despia’s server verification guidance](https://setup.despia.com/native-features/age-assurance#verifying-the-result-on-your-server) and choose the safeguards your product needs. The example doesn’t determine which legal requirements apply to your app.

## Publish the web change and the iPhone update

Deploy your settings page to the same domain as before. Open it in Safari. The new button should stay hidden there. That’s intentional. It only appears when the installed Despia build reports that Apple’s provider is available.

In Despia go to **Publish → iOS → Build Settings → Add Development Team**. Connect your App Store Connect App Manager key, Key ID and Issuer ID using the [iOS publishing guide](https://setup.despia.com/deployment/apple-ios/automatic). Set the version you intend to submit, increase the build number and choose **Publish App** for iOS.

Once Apple processes the build, install it through TestFlight on a supported physical iPhone. Open the same settings page and tap **Check age range**. Test the response you receive and confirm the rest of the page stays usable if sharing is declined.

**Already have customers using the PWABuilder version?** Test an upgrade on a dedicated device before submitting. Check sign-in, locally saved work, push notifications and links people already use. Keeping your server accounts and URL doesn’t guarantee the previous app’s local session will carry over.

If the button stays hidden, check `despia.ageAssuranceReason`. A `not_configured` response is a reason to verify the addon, signing profile and build number. For `os_unsupported`, switch to a supported device.

Finally, open the existing listing in App Store Connect, [select the tested build](https://developer.apple.com/help/app-store-connect/manage-builds/choose-a-build-to-submit/) and tell App Review exactly where to find the new feature. Update the privacy information as needed and submit the version for review.

After release, customers who install the update get the Despia build. You can keep publishing your PWA from the same repository.

[Connect your existing PWA to Despia](https://despia.com/) to add the native age check to your next iPhone release.
