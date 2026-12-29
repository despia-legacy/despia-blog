---
title: "Share a PDF Attachment From a Next.js Mobile App"
seoTitle: "Share a PDF Attachment From a Next.js Mobile App"
seoDescription: "Share a PDF attachment from a Next.js mobile app with Despia. Keep authorization on the server, preserve URL signatures and suggest a useful filename."
datePublished: 2026-12-28T08:30:00.000Z
cuid: cmy70pwxs000108jqeaf8gd8j
slug: nextjs-mobile-app-share-pdf-attachment
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b1102e8c-4252-4214-beb6-2bb4ab8b48f9.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/b1102e8c-4252-4214-beb6-2bb4ab8b48f9.png
tags: javascript, mobile-development, nextjs

---

Your invoice button opens a list of PDF readers on Android when you expected email and messaging apps. A URL that opens a PDF and a share request that attaches a PDF are different operations.

Install a fresh [Despia V3 build](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=nextjs-mobile-app-share-pdf-attachment&utm_content=home_1) on both platforms. The [file sharing command](https://setup.despia.com/native-features/file-sharing) needs the updated bridge. There’s no separate File Sharing switch.

Use the [Next.js publishing guide for iOS and Android](https://blog.despia.com/nextjs-mobile-app-server-rendering) to test the attachment in an installed Despia build while keeping your PDF endpoint online.

## Keep access checks on the server

In Next.js, leave invoice ownership and file signing on the server. Have your existing authorized endpoint return a short-lived HTTPS download address for the selected invoice. It should return an error for a different customer. A signed link acts as access to the file, so keep it out of logs and analytics.

## What should the invoice API return?

Keep the list response small. Here is example page data for two fictional invoices. These are application fields you choose, not a response from the share sheet.

```json
[
  { "id": "42", "label": "April invoice" },
  { "id": "43", "label": "May invoice" }
]
```

When the customer chooses the May row, request `/api/invoices/43/share`. A successful response from your own endpoint might look like this. The sample address is deliberately fictional.

```json
{ "url": "https://files.example.com/43.pdf?expires=123&signature=example" }
```

`invoice.id` determines which endpoint you call. `result.url` reads the whole download address. Keep everything after the question mark. The native downloader needs to access the PDF independently, so test the short-lived link without relying on a browser session. Return the PDF bytes rather than a login page or a document viewer.

## Render the list in a Next.js Client Component

Run `npm install despia-native` in the Next.js package. Save this [Client Component](https://nextjs.org/docs/app/getting-started/server-and-client-components) as `app/invoices/InvoiceList.jsx`. Adapt both route paths and the trusted file origin to your project. The ordinary download route should authorize the request and serve that invoice.

```jsx
'use client'
import { useEffect, useState } from 'react'

export default function InvoiceList({ invoices }) {
  const [native, setNative] = useState(false)
  const [busy, setBusy] = useState(null)
  const [message, setMessage] = useState('')
  useEffect(() => { setNative(/despia/i.test(navigator.userAgent)) }, [])

  async function share(invoice) {
    if (!native || busy !== null) return
    setBusy(invoice.id)
    setMessage('Preparing ' + invoice.label)
    try {
      const id = encodeURIComponent(invoice.id)
      const response = await fetch('/api/invoices/' + id + '/share', {
        cache: 'no-store'
      })
      if (!response.ok) throw new Error('Invoice unavailable')
      const result = await response.json()
      const file = new URL(result.url)
      if (file.origin !== 'https://files.example.com') throw new Error('Unexpected host')
      const { default: despia } = await import('despia-native')
      despia('sharefile://?src=' + encodeURIComponent(result.url)
        + '&filename=' + encodeURIComponent('Invoice.pdf'))
      setMessage('Share requested. Keep this page open while the PDF downloads.')
    } catch {
      setMessage('Could not prepare this file. Retry Share or use Download.')
    } finally {
      setBusy(null)
    }
  }

  if (!invoices.length) return <p>No invoices available.</p>
  return <section>
    <h1>Invoices</h1>
    <ul>{invoices.map(invoice => <li key={invoice.id}>
      <h2>{invoice.label}</h2>
      <a href={'/api/invoices/' + encodeURIComponent(invoice.id) + '/download'}>
        Download PDF
      </a>
      {native && <button type="button" disabled={busy !== null}
        onClick={() => share(invoice)}>
        {busy === invoice.id ? 'Preparing…' : 'Share PDF'}
      </button>}
    </li>)}</ul>
    <p role="status">{message}</p>
  </section>
}
```

Put the first JSON array in `app/invoices/sample.json`. On a new test route use this `app/invoices/page.jsx`. Replace the sample with the signed-in account’s records when connecting real endpoints.

```jsx
import InvoiceList from './InvoiceList'
import invoices from './sample.json'

export default function Page() {
  return <InvoiceList invoices={invoices} />
}
```

The sample renders the list without a database. The links still require your backend. The loading state covers fetching the address and dispatching the command. It doesn’t track the native download or confirm that a customer completed the share.

## Diagnose a sheet that never appears

First check that the installed version supports the filename parameter. Older builds may reject it. To isolate filename problems on a build that supports file sharing, try the documented minimal form inside the handler.

```javascript
despia('sharefile://?src=' + encodeURIComponent(result.url))
```

If the minimal form works, check the filename. Use one plain name ending in `.pdf` with no directory path. If neither works, check the link expiry, response headers and file size. Keep the PDF URL and filename encoded separately. A raw ampersand in the signed query can turn part of the signature into another command parameter.

## Check the receiving side

Share a sample to a mail draft. Confirm the draft contains an actual PDF with the expected pages. The filename is a suggestion to the receiving app. Cancel the draft and request the invoice again after the first link expires. The server should issue a fresh address. The user shouldn’t have to reload the whole invoice screen.