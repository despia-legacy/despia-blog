---
title: "Share a PDF Attachment From a Vite Mobile App"
seoTitle: "Share a PDF Attachment From a Vite Mobile App"
seoDescription: "Share a PDF from a Vite web app on iPhone and Android with Despia. Send a real attachment, keep browser downloads and test private invoice links."
datePublished: 2026-12-28T16:22:20.844Z
cuid: cmy7hjlqj000002l3753nc8jb
slug: vite-mobile-app-native-share-pdf
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c27f0f9b-77c9-4b15-b178-b8f0f94b9664.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c27f0f9b-77c9-4b15-b178-b8f0f94b9664.png
tags: javascript, mobile-development, vite

---

If the Share button in your Vite app sends a link to a login screen, how do you send the invoice itself? With [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=vite-mobile-app-native-share-pdf&utm_content=home_1) you can pass a direct PDF address to the installed app and let the customer pick a destination from the native share sheet.

There are two useful ways to build this. A product catalog can ship as a public file alongside your Vite frontend. An invoice needs an access check every time someone asks to share it. Start with the catalog so you can test the phone and the server separately.

## Get a real PDF onto your production domain

Add a harmless test PDF at `public/catalog.pdf`. With Vite’s default public directory, the file appears at the root of the output directory. If your deployment lives under `/shop/`, you want the published address to end in `/shop/catalog.pdf`. Leave private invoices out of the public directory.

[Connect the Vite deployment to Despia and create your store builds](https://blog.despia.com/vite-web-app-ios-android). Install fresh Despia V3 builds on iPhone and Android. The [File Sharing reference](https://setup.despia.com/native-features/file-sharing) specifies that the command requires an updated native bridge. There’s no separate File Sharing switch.

## Keep the download link for browser visitors

Install the NPM package in the project containing your Vite entry point.

```bash
npm install despia-native
```

Put these controls in `index.html`. Use your existing module entry if you already have one.

```html
<a id="open">Open catalog</a>
<button type="button" id="share" hidden>Share PDF</button>
<p id="notice" role="status"></p>
<script type="module" src="/src/main.js"></script>
```

In `src/main.js`, use your public production origin. This example assumes a root or absolute path base such as `/` or `/shop/`. Replace the example hostname before testing.

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const path = import.meta.env.BASE_URL + 'catalog.pdf'
const pdf = new URL(path, 'https://shop.example.com')
const share = document.querySelector('#share')
document.querySelector('#open').href = pdf.href

if (isDespia) {
  share.hidden = false
  share.onclick = () => {
    despia('sharefile://?src=' + encodeURIComponent(pdf.href))
  }
}
```

Vite sets `import.meta.env.BASE_URL` from your [base configuration](https://vite.dev/guide/build.html#public-base-path). Inspect the final address on the deployed site. If you use a relative base or serve assets from another domain, supply the complete HTTPS file URL explicitly instead.

Open the catalog from the browser first. In the installed app tap **Share PDF** and choose a compatible mail app. Check the draft for an attachment you can open. Cancel the draft. Opening the sheet doesn’t tell your web app that the message was sent.

## Replace the public file with a private invoice

Your signed-in website might open an invoice because it has the right cookie. The native download runs without that cookie or the page’s authorization headers. Have your backend verify the session and ownership of the requested invoice before issuing a short-lived signed download URL.

Here’s an illustrative response from an endpoint you implement yourself. The signature is fictional.

```json
{
  "url": "https://files.example.com/invoices/417.pdf?expires=123&signature=example"
}
```

On your invoice page, change the button label to **Share invoice**, remove the public catalog link and replace the catalog module with the following. Adapt the endpoint, allowed file host and request protections to your backend. This example uses a same-origin session and a fixed test invoice.

```javascript
import despia from 'despia-native'

const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const share = document.querySelector('#share')
const notice = document.querySelector('#notice')

if (isDespia) {
  share.hidden = false
  share.onclick = async () => {
    share.disabled = true
    notice.textContent = 'Preparing invoice…'
    try {
      const response = await fetch('/api/invoices/417/share', {
        method: 'POST', cache: 'no-store'
      })
      if (!response.ok) throw new Error('Invoice unavailable')
      const file = await response.json()
      const url = new URL(file.url)
      if (url.origin !== 'https://files.example.com' ||
          url.username || url.password || url.hash) {
        throw new Error('Unexpected file address')
      }
      despia('sharefile://?src=' + encodeURIComponent(url.href))
      notice.textContent = 'Choose a destination if the share sheet opens.'
    } catch {
      notice.textContent = 'Could not prepare this invoice. Try again.'
    } finally {
      share.disabled = false
    }
  }
}
```

`file.url` holds the entire signed address. Encoding it once keeps the second query parameter inside the file URL. Keep the signing key on your server and avoid recording signed links in analytics. The catch block covers preparation errors. It cannot report a later cancellation or download failure inside the phone.

## What if the catalog works but the invoice fails?

Check the response on your file host using a disposable test document. It must return HTTP 200 directly, with `Content-Type: application/pdf`, a file starting with `%PDF-` and a size of at most 20 MiB. Redirects, local addresses and browser blob URLs aren’t supported.

Try an expired link, then request a new one. Test with an account that doesn’t own invoice 417. That request should fail before a signed URL is issued. Finally, share a valid test invoice and verify the recipient can open the attachment without access to your account. Once sent, the attachment can outlive the signed link.
