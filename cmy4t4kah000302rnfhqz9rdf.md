---
title: "How to Print a PDF From an iOS or Android WebView App"
seoTitle: "How to Print a PDF From an iOS or Android WebView App"
seoDescription: "Learn how to print a PDF from a WebView app with Despia. Set the job name, check the file response and distinguish hosted files from local iOS printing."
datePublished: 2026-12-26T19:23:16.019Z
cuid: cmy4t4kah000302rnfhqz9rdf
slug: print-pdf-ios-android-webview
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/e43a3d2b-304b-4cf8-9f1f-d68cb975b50c.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/e43a3d2b-304b-4cf8-9f1f-d68cb975b50c.png
tags: ios, web-development, android

---

If your web app already generates invoices or reports, you can give customers a Print button that opens the phone’s print dialog. The first question is where the document lives. A PDF sitting in browser memory and one hosted on your server need different handling.

For an iOS and Android release, [Despia supports printing a hosted file](https://setup.despia.com/native-features/print-documents) using `printitem://`. This lets you print the finished PDF without including your website’s menus or buttons.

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

## What if I have a Blob URL?

Despia documents local PDF printing with `printpdf://` and page printing with `printpage://` for a fresh V3 iOS staging build. Keep those separate from the hosted path above. For the cross-platform example, generate a downloadable file before enabling Print.

[Create your test builds in Despia](https://despia.com/). Try cancelling once and printing once. Opening the sheet alone is insufficient evidence that a printer produced a copy. Keep the report available so the customer can try again.
