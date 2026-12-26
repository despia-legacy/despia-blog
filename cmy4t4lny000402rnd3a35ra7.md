---
title: "How to Preview a Private PDF in a Next.js Mobile App"
seoTitle: "How to Preview a Private PDF in a Next.js Mobile App"
seoDescription: "Fix a private PDF preview in a Next.js mobile app. Use Despia’s native viewer, a temporary download URL and a check for unexpected HTML login pages."
datePublished: 2026-12-26T19:23:17.802Z
cuid: cmy4t4lny000402rnd3a35ra7
slug: nextjs-mobile-app-native-pdf-preview
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f3b73030-5631-4876-adfb-fc15af215156.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/f3b73030-5631-4876-adfb-fc15af215156.png
tags: javascript, web-development, nextjs

---

Can your customer open a PDF on your Next.js website but see a login screen or an error inside the mobile viewer? The viewer downloads the file separately. A session cookie that lets your Next.js page read a document may be missing from that download.

With [Despia’s File Viewer](https://setup.despia.com/native-features/file-viewer), you can open the PDF in Quick Look on iOS or the in-app viewer on Android. For a private document, keep authorization on your server and give the viewer a temporary HTTPS address for that file.

## What should the Next.js route return?

Have your existing server route check the signed-in user’s access to the requested record. Only then should it issue a short-lived download URL scoped to that document. Keep storage credentials on the server. The response to your application might contain a field called `url`.

That first response is JSON. The second request, to the address inside `url`, must return the PDF itself. A sharing page with a Download button is another HTML document.

## Open the file from your existing button

Run `npm install despia-native` in your NPM project and import it in the Client Component that owns the button.

```javascript
import despia from 'despia-native'
```

After your server has returned the authorized URL, use it in the existing click handler. Replace the sample with the returned address.

```javascript
const url = 'https://files.example.com/report.pdf?edition=2&lang=en'
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('fileviewer://?src=' + encodeURIComponent(url))
```

Pass the original URL to `encodeURIComponent` once. In our simulated bridge test the decoded `src` retained both query parameters. Passing the same URL unencoded caused `lang` to become a separate command parameter.

## How to find a failed download

Use a disposable test document. Open a fresh link without your normal browser session and inspect the final response in the Network panel. Expect the PDF and an appropriate content type. If you reach a login page, check which URL the button received. If a newly issued link works but yesterday’s fails, request one when the customer taps.

Keep private download links out of analytics and support screenshots. [Try the viewer in a Despia build](https://despia.com/) on both platforms and confirm the document, page count and return to your original screen. The JavaScript call alone can’t tell you the file opened.
