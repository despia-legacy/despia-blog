---
title: "How to Print a PDF From an iOS or Android WebView App"
seoTitle: "How to Print a PDF From an iOS or Android WebView App"
seoDescription: "Learn how to print a PDF from a WebView app with Despia. Set the job name, check the file response and distinguish hosted files from local iOS printing."
datePublished: 2026-12-26T19:23:16.019Z
cuid: cmy4t4kah000302rnfhqz9rdf
slug: print-pdf-ios-android-webview
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f61e1860-22e2-41ec-a0a7-4192624f2bb4.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f61e1860-22e2-41ec-a0a7-4192624f2bb4.png
tags: ios, web-development, android

---

If your web app already generates invoices or reports, you can give customers a Print button that opens the phone’s print dialog. The first question is where the document lives. A PDF sitting in browser memory and one hosted on your server need different handling.

If the file already opens from your invoice page, test its download address outside the signed-in browser before wiring up Print. A redirect to a login screen looks like a working link in your own account and still gives the native printer HTML. For a private invoice, generate a short-lived link only after checking access. Follow the [Despia printing reference](https://setup.despia.com/native-features/print-documents) for the file type and URL requirements.

For an iOS and Android release, [Despia supports printing a hosted file](https://setup.despia.com/native-features/print-documents) using `printitem://`. This lets you print the finished PDF without including your website’s menus or buttons.

For a first print test, [install your WebView app through TestFlight or Google Play](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one) using Despia.

## Check the file before connecting the button

Use a downloadable HTTPS address. For a report containing private information, authorize the customer first and use a temporary link. Check the final response for `application/pdf`. A successful response containing your app’s HTML won’t give the print system the report.

A PDF is useful when the page breaks matter. If your current export is a long screenshot, try a two-page test PDF with visible page numbers. In the print preview, check the last line of page one and the first line of page two.

## Name the print job

Add `despia-native` to your web project with NPM. Import it in the module with your Print button.

```javascript
import despia from 'despia-native'
```

Replace the example address with the hosted file. The job name and document address are two different values, so encode each one separately in the button handler.

```javascript
const job = encodeURIComponent('Report A & B')
const file = encodeURIComponent('https://files.example.com/report.pdf')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('printitem://?jobName=' + job + '&printItem=' + file)
```

Our simulated SDK command test recovered the complete label `Report A & B` and a separate `printItem` address. Without encoding, the ampersand split the label. Keep names short and avoid personal data that could appear in a shared printer queue.

## Build a two-document print test with no framework

Use two harmless PDFs with clearly different page counts. Put the controls below in a test page. Replace the example addresses with HTTPS files you own. Direct public URLs are appropriate here only because these are public test documents.

```html
<h1>Print a sample report</h1>
<div id="reports"></div>
<p id="job" role="status">Choose a document.</p>
<script type="application/json" id="report-data">
[
  { "name": "Report A & B", "pages": 2, "url": "https://files.example.com/ab.pdf" },
  { "name": "Weekly summary", "pages": 1, "url": "https://files.example.com/week.pdf" }
]
</script>
```

In the same module as your SDK import, use this code instead of the single report snippet. The link lets browser users open the PDF and use their browser’s own print controls. In the mobile app each row also has a native Print button.

```javascript
const native = /despia/i.test(navigator.userAgent)
const reports = JSON.parse(document.querySelector('#report-data').textContent)
const container = document.querySelector('#reports')
const status = document.querySelector('#job')

for (const report of reports) {
  const row = document.createElement('section')
  const title = document.createElement('h2')
  title.textContent = report.name
  const link = document.createElement('a')
  link.href = report.url
  link.textContent = 'Open PDF'
  row.append(title, link)
  if (native) {
    const button = document.createElement('button')
    button.type = 'button'
    button.textContent = 'Print ' + report.name
    button.onclick = () => {
      const job = encodeURIComponent(report.name)
      const file = encodeURIComponent(report.url)
      status.textContent = 'Check the preview. Expected pages: ' + report.pages
      despia('printitem://?jobName=' + job + '&printItem=' + file)
    }
    row.append(button)
  }
  container.append(row)
}
```

`reports[0].pages` is a fixture value you supplied. It doesn’t come from the printer. The example deliberately uses a two-page document first. If tapping Weekly summary still shows two pages, check the selected URL and actual file contents before changing the job name.

For a private report, replace the fixed URL with a fresh address from your server after it authorizes that particular request. Keep the address valid long enough for the native downloader. The customer’s login in the WebView alone may not be enough for a separate file request.

## Interpret an iOS local print event separately

For the local iOS commands described below, an example event on cancellation is `{"action":"printpdf","status":"cancelled","event":"cancelled"}`. Register this before the local request on the supported build. Use one print job at a time.

```javascript
window.onPrintEvent = result => {
  if (result.action !== 'printpdf' && result.action !== 'printpage') return
  const message = document.querySelector('#job')
  if (result.status === 'printed') message.textContent = 'Job accepted by iOS'
  if (result.status === 'cancelled') message.textContent = 'Cancelled. You can try again.'
  if (result.status === 'error') message.textContent = 'Could not prepare the print job.'
}
```

This listener is for local AirPrint actions. Don’t make the shared hosted button wait for this callback. For local PDF printing, keep the Blob URL alive until the event arrives and use an unencrypted printable PDF no larger than 8 MiB.

## What if I have a Blob URL?

Despia documents local PDF printing with `printpdf://` and page printing with `printpage://` for a fresh V3 iOS staging build. Keep those separate from the hosted path above. For the cross-platform example, generate a downloadable file before enabling Print.

[Create your test builds in Despia](https://despia.com/). Try cancelling once and printing once. Opening the sheet alone is insufficient evidence that a printer produced a copy. Keep the report available so the customer can try again.
