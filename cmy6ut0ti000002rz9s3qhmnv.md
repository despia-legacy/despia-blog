---
title: "Add Native Age Checks to Your Replit App With Despia"
seoTitle: "Add Native Age Checks to Your Replit App With Despia"
seoDescription: "Publish your Replit app, connect its HTTPS deployment to Despia and add a native age check. Verify which web release and mobile build your phone runs."
datePublished: 2026-12-28T05:45:49.118Z
cuid: cmy6ut0ti000002rz9s3qhmnv
slug: replit-mobile-app-age-assurance-old-build
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/436a4799-8de1-4a51-a831-100cab4042d3.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/436a4799-8de1-4a51-a831-100cab4042d3.png
tags: javascript, ios, android

---

If you’ve already built a web app on Replit, you can add Apple and Google age signals to the mobile version using the same project. [Despia](https://despia.com/) supplies the native library. Your Replit deployment supplies the page, the button and the code that displays the result.

To try the age prompt on a phone, [publish your Replit app for iPhone and Android with Despia](https://blog.despia.com/replit-web-app-to-ios-android).

## From a Replit deployment to an installed mobile app

1. [Publish your Replit web project](https://docs.replit.com/learn/projects-and-artifacts/replit-deployments). Use the public deployment address or your custom domain. Open the HTTPS address in a private browser tab to check that it reaches your app.
2. Create a project in Despia and paste that URL into **Dynamic App Store Source**. Set the identifiers for the iOS and Android apps.
3. Turn on **App → Addons → Age Assurance**. Enable Apple Declared Age Range and regenerate the provisioning profile. In Play Console accept the Age signals terms and set your thresholds. See the [full configuration](https://setup.despia.com/native-features/age-assurance).
4. Increase the version code and build. While the binary is being prepared, add the following page to the public files served by your Replit app.

## Add a working age check to your Replit deployment

For a static deployment, save this as `age.html` inside the directory you publish. For a Vite project, use `public/age.html`. Link to `/age.html` from the app so that the page loads in the same top-level window.

```html
<button id="ask" disabled>Check age range</button>
<output id="answer">Check unavailable</output>
<script type="module">
  import despia from 'https://cdn.jsdelivr.net/npm/despia-native/+esm'
  const ask = document.querySelector('#ask')
  const out = document.querySelector('#answer')
  let id = null
  window.onAgeAssuranceResult = v => {
    if (!id || v?.requestId !== id) return
    id = null
    ask.disabled = false
    const gate = v.ok === true && v.status === 'shared'
      ? v.gates?.['18'] : null
    out.textContent = gate === true ? 'Meets 18' :
      gate === false ? 'Below 18' : 'No definite answer'
  }
  if (despia.ageAssuranceAvailable === true) {
    out.textContent = 'Ready'
    ask.disabled = false
    ask.onclick = () => {
      id = crypto.randomUUID()
      ask.disabled = true
      out.textContent = 'Waiting'
      despia('ageassurance://check?id=' + id + '&gates=18')
    }
  }
</script>
```

Publish the update from Replit. A normal browser should show **Check unavailable**. On a configured phone press **Check age range**. With a matching reply containing `{"ok":true,"status":"shared","gates":{"18":true}}` you should see **Meets 18**. A missing answer leaves the question open. Your backend still controls access.

## What if the installed app still shows the previous version?

You can check the web release separately from the binary. Keep this optional diagnostic in a private test route only.

## Put a release marker in the page your phone actually loads

Choose a temporary diagnostics route in your Replit web project. In a plain HTML project add this to a served `release.html` file. With a bundled frontend, put the markup in an existing page and move the script contents into its browser entry module. Change the marker for each deployment. Keep credentials, account IDs and environment variables out of it.

```html
<h1>Installed app diagnostics</h1>
<button id="refresh">Read build information</button>
<pre id="report" aria-live="polite"></pre>
<script type="module">
  import despia from 'https://cdn.jsdelivr.net/npm/despia-native/+esm'
  const report = document.querySelector('#report')
  document.querySelector('#refresh').onclick = () => {
    const supported = despia.ageAssuranceAvailable
    report.textContent = JSON.stringify({
      webRelease: 'age-page-03',
      host: location.hostname,
      topLevel: window.top === window,
      available: typeof supported === 'boolean' ? supported : null,
      provider: despia.ageAssuranceProvider ?? null,
      reason: despia.ageAssuranceReason ?? null
    }, null, 2)
  }
</script>
```

This reads capability fields. It deliberately excludes `ageAssuranceVerdict`. Your support team can distinguish the releases without asking a user to send their age band.

## Compare three copies of the page

Open the development preview and click **Read build information**. Then publish the update and visit your public deployment URL directly. Finally open the route from inside your installed Despia app. In a development build you might see the following illustrative report.

```json
{
  "webRelease": "age-page-03",
  "host": "example.replit.app",
  "topLevel": true,
  "available": false,
  "provider": "none",
  "reason": "not_configured"
}
```

Read the fields in order.

| Evidence | Next check |
| --- | --- |
| Preview says 03 and public site says 02 | Verify the deployed project and published revision. |
| Public site says 03 and installed page says 02 | Compare the configured start URL and host. Investigate cached web assets before rebuilding. |
| Matching release with `topLevel` false | Move the diagnostic outside the embedded frame. |
| `available` is null | The property was absent or unexpected. Check the runtime and SDK loading. |
| `available` is false with `not_configured` | Inspect the addon, provider setup and installed version. |
| `os_unsupported` or `no_play_services` | Try a supported test device. Repeated web publishes won’t change the device environment. |

## Ship the verified deployment

Once both tests pass, turn off access to the diagnostic route. Keep the age page on the same published domain. Check the installed TestFlight and Play internal releases against that domain before submitting them. A later copy change can ship from Replit. A newly linked native dependency still requires another [Despia build](https://despia.com/).
