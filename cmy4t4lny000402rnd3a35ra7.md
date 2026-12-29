---
title: "How to Preview a Private PDF in a Next.js Mobile App"
seoTitle: "How to Preview a Private PDF in a Next.js Mobile App"
seoDescription: "Fix a private PDF preview in a Next.js mobile app. Use Despia’s native viewer, a temporary download URL and a check for unexpected HTML login pages."
datePublished: 2026-12-26T19:23:17.802Z
cuid: cmy4t4lny000402rnd3a35ra7
slug: nextjs-mobile-app-native-pdf-preview
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/898c3e3c-d68d-4308-a4fa-56273c6d91cf.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/898c3e3c-d68d-4308-a4fa-56273c6d91cf.png
tags: javascript, web-development, nextjs

---

Can your customer open a PDF on your Next.js website but see a login screen or an error inside the mobile viewer? The viewer downloads the file separately. A session cookie that lets your Next.js page read a document may be missing from that download.

With [Despia’s File Viewer](https://setup.despia.com/native-features/file-viewer), you can open the PDF in Quick Look on iOS or the in-app viewer on Android. For a private document, keep authorization on your server and give the viewer a temporary HTTPS address for that file.

To try previewing a real document, [publish the hosted Next.js app on iOS and Android](https://blog.despia.com/nextjs-mobile-app-server-rendering) with Despia.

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

## Connect a list of private reports without shipping the links in the page

Your Server Component should pass only the signed-in customer’s report titles and identifiers. Here’s sample data for a test page.

```json
[
  { "id": "report-42", "title": "April statement" },
  { "id": "report-43", "title": "May statement" }
]
```

When the customer taps the second row, the client asks your server for `/api/reports/report-43/preview`. Have that endpoint check the session, verify access to this exact document and send a non-cacheable JSON response. The sample URL below is fictional.

```json
{ "url": "https://files.example.com/report-43.pdf?expires=123&signature=example" }
```

`reports[1].id` identifies the record. `result.url` is the short-lived address returned after access is checked. Don’t put that address into the initial list or print it in an error message.

Save this as `app/reports/Reports.jsx`. It replaces the short example above. Change the endpoint, signed download host and ordinary browser viewer route to match your app.

```jsx
'use client'
import { useEffect, useState } from 'react'

export default function Reports({ reports }) {
  const [native, setNative] = useState(false)
  const [loading, setLoading] = useState(null)
  const [message, setMessage] = useState('')
  useEffect(() => { setNative(/despia/i.test(navigator.userAgent)) }, [])

  async function preview(report) {
    if (!native || loading !== null) return
    setLoading(report.id)
    setMessage('Requesting access…')
    try {
      const id = encodeURIComponent(report.id)
      const response = await fetch('/api/reports/' + id + '/preview', { cache: 'no-store' })
      if (!response.ok) throw new Error('Unavailable')
      const result = await response.json()
      const file = new URL(result.url)
      if (file.origin !== 'https://files.example.com') throw new Error('Unexpected file host')
      const { default: despia } = await import('despia-native')
      despia('fileviewer://?src=' + encodeURIComponent(result.url))
      setMessage('Preview requested. If it doesn’t open, request a new link.')
    } catch {
      setMessage('Could not prepare the preview. Check your account and try again.')
    } finally {
      setLoading(null)
    }
  }

  return <section>
    <h1>My statements</h1>
    {!reports.length && <p>No statements available.</p>}
    <ul>{reports.map(report => <li key={report.id}>
      {native ? <button type="button" disabled={loading !== null}
        onClick={() => preview(report)}>
        {loading === report.id ? 'Preparing…' : report.title}
      </button> : <a href={'/reports/' + encodeURIComponent(report.id)}>{report.title}</a>}
    </li>)}</ul>
    <p role="status">{message}</p>
  </section>
}
```

Render `<Reports reports={reports} />` from your server page. Use the first JSON array for a layout preview and real authorized data for the device test. The sample requires an existing signing endpoint. The client cannot issue its own trusted download URL.

A retry makes another request for a fresh address. The catch block handles preparing the link and calling the SDK. It cannot see the native downloader’s HTTP response. When testing an expired link, check the file service’s status without recording the signed query string.

## How to find a failed download

Use a disposable test document. Open a fresh link without your normal browser session and inspect the final response in the Network panel. Expect the PDF and an appropriate content type. If you reach a login page, check which URL the button received. If a newly issued link works but yesterday’s fails, request one when the customer taps.

Keep private download links out of analytics and support screenshots. [Try the viewer in a Despia build](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=nextjs-mobile-app-native-pdf-preview&utm_content=home_1) on both platforms and confirm the document, page count and return to your original screen. The JavaScript call alone can’t tell you the file opened.