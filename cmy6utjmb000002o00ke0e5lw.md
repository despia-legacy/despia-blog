---
title: "Add Native Age Checks to an HTML Mobile App With Despia"
seoTitle: "Add Native Age Checks to an HTML Mobile App With Despia"
seoDescription: "Turn an HTML mobile app into an iOS and Android build with Despia. Use the CDN SDK to request two age thresholds and display each answer in a list."
datePublished: 2026-12-28T05:46:13.494Z
cuid: cmy6utjmb000002o00ke0e5lw
slug: html-web-app-despia-age-assurance-cdn
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/58d35d72-4e6f-4028-b073-640a4f14e08c.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/58d35d72-4e6f-4028-b073-640a4f14e08c.png
tags: javascript, html

---

If you have a folder of HTML, CSS and JavaScript, you can add native age checks without moving your site to a framework. Host the files at an HTTPS address, use [Despia](https://despia.com/) to build the iOS and Android apps and load the SDK directly from your HTML page.

If you only have the HTML page online, [publish the JavaScript app for iPhone and Android](https://blog.despia.com/turn-a-web-app-into-a-mobile-app) with Despia before testing on a phone.

## Get the mobile build ready for your HTML page

Start with the same domain you already use. In Despia, enter the full URL of your home page in **Dynamic App Store Source**. You can add a link to `age.html` from your settings page and leave the rest of the site alone.

Turn on **App → Addons → Age Assurance**. Use the [native setup guide](https://setup.despia.com/native-features/age-assurance) to enable Apple’s capability and refresh the provisioning profile, or configure Google Play’s Age signals terms and bands. In this example the page asks about 13 and 18. Enter those boundaries in Play Console if they match your actual use. Increase the version code and rebuild before testing.

## Choose one script format

The [Despia installation examples](https://setup.despia.com/native-features/age-assurance) offer both ES modules and a classic UMD script. The complete page below uses the ES module. If your site uses classic scripts, replace the module opening tag and import line with these three lines and leave the remaining JavaScript in place.

```html
<script src="https://cdn.jsdelivr.net/npm/despia-native/index.min.js"></script>
<script>
  const despia = window.despia
```

Use only one loader on the page. For a production deployment, review the package version you ship and your script policy. If your site blocks inline scripts, move the code into an allowed external file.

## Save this page as age.html

Serve it over HTTPS. For the example we’ll request 13 and 18. Choose only the thresholds your actual product uses.

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Check a shared age range</title>
<h1>Age range</h1>
<button id="ask" disabled>Check on device</button>
<p role="status" id="status">Device check unavailable</p>
<ul id="answers"></ul>
<script type="module">
  import despia from 'https://cdn.jsdelivr.net/npm/despia-native/+esm'
  const button = document.querySelector('#ask')
  const statusLine = document.querySelector('#status')
  const answers = document.querySelector('#answers')
  let id = null

  window.onAgeAssuranceResult = v => {
    if (!id || v?.requestId !== id) return
    id = null
    button.disabled = false
    if (v.ok !== true || v.status !== 'shared') {
      statusLine.textContent = v.status === 'declined'
        ? 'Sharing declined' : 'No shared range'
      return
    }
    statusLine.textContent = 'Range received'
    for (const age of ['13', '18']) {
      const value = v.gates?.[age]
      const row = document.createElement('li')
      const label = value === true ? 'Yes' :
        value === false ? 'No' : 'Unknown'
      row.textContent = 'Meets ' + age + '? ' + label
      answers.append(row)
    }
  }

  if (despia.ageAssuranceAvailable === true) {
    button.disabled = false
    statusLine.textContent = 'Ready'
    button.onclick = () => {
      id = crypto.randomUUID()
      answers.replaceChildren()
      statusLine.textContent = 'Waiting'
      button.disabled = true
      despia('ageassurance://check?id=' + id + '&gates=13,18')
    }
  }
</script>
</html>
```

## Read the list as two independent questions

An illustrative reply, abbreviated to the relevant fields, looks like this. The actual request ID matches the one generated on click.

```json
{"requestId":"example","ok":true,"status":"shared","gates":{"13":true,"18":false}}
```

Expect **Meets 13? Yes** and **Meets 18? No**. Replace false with null in a local fixture and the second line becomes **Meets 18? Unknown**. Starting another request clears both lines immediately. Otherwise an earlier result could remain visible after someone declines.

## Publish without breaking the website

Upload `age.html` beside your existing files. Test a direct visit and a visit from your home page. Check that the same URL works on your regular hosting plan without a development server. Then open it through TestFlight or Google Play internal testing. If the device check is unavailable and the HTML page works but the native button stays disabled in the app, confirm the binary includes the addon and inspect `despia.ageAssuranceReason` within the module.

[Create the Despia build for your HTML site](https://despia.com/) and use the list above to verify both answers before submitting to the stores.
