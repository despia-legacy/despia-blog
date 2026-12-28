---
title: "How to Turn a Grok Build App Into an iOS and Android App"
seoTitle: "How to Turn a Grok Build App Into an iOS and Android App"
seoDescription: "Turn a Grok Build app into an iOS and Android app with Despia. Check who can open the published URL and test the first screen before submitting to stores."
datePublished: 2026-12-26T18:41:41.820Z
cuid: cmy4rn3rd000002pafrddb704
slug: grok-build-mobile-app-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/92c4c48a-26de-4da1-8871-7f222faa1f5a.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/92c4c48a-26de-4da1-8871-7f222faa1f5a.png
tags: ios, android, mobile-development, grok

---

If you’ve built a web app with Grok Build, how do you get it onto an iPhone or an Android phone without asking every customer to join your workspace?

You can use the published web address in [Despia](https://despia.com/) to create the mobile apps. Before you build either version, open that address on a phone where you’ve never signed in to Grok Build. The first screen tells you whether a customer can actually reach your product.

## Which Grok Build URL should I use?

If you’re using [Grok Build Apps](https://docs.grok.com/build/agents-window/cloud-agent/apps), a cloud agent can prepare an app from an existing GitHub repository or start a new project. When the preview is ready, use the publish option and choose the app’s URL. Keep that published HTTPS address for your mobile project.

If you used the editor locally and host the app yourself, use the production address from your hosting provider. The Apps dashboard settings below apply to projects hosted through Grok Build Apps.

## Why does my phone ask me to sign in to Grok Build?

Your laptop may already have permission to open the app. A new customer starts without that session. Open the app’s dashboard and check **Access** against the audience you intend to serve.

| Grok Build visibility | Who can get through the hosting layer? |
| --- | --- |
| People you invite | You and the specific people or groups you allow, signed in to Grok Build |
| Team | Signed-in members of your Grok Build team |
| Public | Anyone with the link can reach the app without Grok Build sign-in |

Public sharing is disabled by default for Teams and Enterprise. A team admin controls whether it’s available.

For a staff tool, keep the intended restrictions. Test the complete sign-in and return to the app on both phones with an authorized team member before choosing your distribution route.

For a consumer product, check whether your app has its own customer login and enforces access to private data on the server. If workspace access is the only thing protecting the data, keep the app private while you build that protection. A mobile build preserves the website’s access requirements.

## Why a successful URL check can miss the problem

We created three local web pages and opened each in a fresh Chromium session. One redirected to a simulated workspace login. Another showed a customer login at the starting address. The third opened a public welcome screen.

| Browser result | Final HTTP status | First visible heading |
| --- | --- | --- |
| Redirect to /workspace | 200 | Workspace sign-in |
| Direct response | 200 | Customer sign-in |
| Direct response | 200 | Welcome |

All three finished with a successful response. Only the heading told us which login the person saw. This was a local demonstration of browser behavior. The paths and headings are examples, and we didn’t run a live Grok Build deployment.

Ask your cloud agent to review the project before changing its visibility.

> Read <https://setup.despia.com/editor/publishing-an-update> for the hosted app workflow. Identify the first page a signed-out visitor should see. Explain which access checks belong to the host and which belong to our application. Point to the server checks that protect customer records. Leave sharing settings unchanged and flag anything you cannot verify from the repository.

## How do I create the mobile builds in Despia?

1. [Create your Despia project](https://despia.com/) using the published URL that passed your first-screen check. Add your app name, icons and platform identifiers.
2. Follow the [iOS publishing guide](https://setup.despia.com/deployment/apple-ios/automatic) to configure your Apple developer account and prepare a build for TestFlight.
3. Follow the [Android publishing guide](https://setup.despia.com/deployment/google-android/automatic) to generate the signed Android App Bundle for Google Play testing.
4. Install each test build on a device without your development session. Complete sign-in with a test account, open a private record, sign out and confirm the previous record is no longer visible. Repeat with a different test account.

If a browser works but the installed app stops during sign-in, record the last screen reached and the destination domain after the redirect. Leave private links and account details out of screenshots. Test authentication inside the installed app before submitting it for review.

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

[Build the mobile app from your published Grok Build URL](https://despia.com/) and test the link from both iPhone and Android. Use [Despia’s update guide](https://setup.despia.com/editor/publishing-an-update) to check whether an older installation needs a new binary.
