---
title: "Add Native Age Checks to an HTML Web App Without a Build Tool"
seoTitle: "HTML Age Checks With the Despia CDN SDK on iOS and Android"
seoDescription: "Use a plain HTML file, the Despia CDN and a native callback to display multiple age thresholds. Compare the ESM and UMD installation options."
datePublished: 2026-12-28T05:46:13.494Z
cuid: cmy6utjmb000002o00ke0e5lw
slug: html-web-app-despia-age-assurance-cdn
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8c6d7829-71fe-49ed-bd09-1b92e696f237.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/8c6d7829-71fe-49ed-bd09-1b92e696f237.png
tags: javascript, html

---

Can you request a native age range from a web app if all you have is an HTML file? Yes, when the file runs inside a configured [Despia mobile app](https://despia.com/). You can load the SDK from a CDN without converting the site to React or installing a local build tool.

The interesting part is displaying two answers from one request. A shared range may answer two different threshold questions. We’ll show each separately.

## Choose one script format

The [Despia installation examples](https://setup.despia.com/native-features/age-assurance) offer both ES modules and a classic UMD script. The complete page below uses the ES module. If your site uses classic scripts, replace the module opening tag and import line with these three lines and leave the remaining JavaScript in place.

```html
<script src="https://cdn.jsdelivr.net/npm/despia-native/index.min.js"></script>
<script>
  const sdk = window.despia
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
  import sdk from 'https://cdn.jsdelivr.net/npm/despia-native/+esm'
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

  if (sdk.ageAssuranceAvailable === true) {
    button.disabled = false
    statusLine.textContent = 'Ready'
    button.onclick = () => {
      id = crypto.randomUUID()
      answers.replaceChildren()
      statusLine.textContent = 'Waiting'
      button.disabled = true
      sdk('ageassurance://check?id=' + id + '&gates=13,18')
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

To reproduce this on a phone, enable **App → Addons → Age Assurance**, complete the [Apple or Play setup](https://blog.despia.com/webview-age-assurance-apple-declared-age-range-google-play) and install a new build with an increased version code. Match the Play Console boundaries to your questions. A disabled button in a regular browser is expected. If the installed page is also disabled, first check whether the script loaded and whether the page runs outside an iframe.
