---
title: "What is Despia?"
seoTitle: "What is Despia?"
seoDescription: "Learn how Despia runs a web app on iOS and Android, connects JavaScript to mobile features and handles changes to the website and installed app."
datePublished: 2025-07-23T17:59:37.402Z
cuid: cmdg9q6ka000k02lh25m86qt2
slug: what-is-despia
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/12f4f926-c5d2-43ed-bbf5-9684381257c9.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/12f4f926-c5d2-43ed-bbf5-9684381257c9.png
tags: apple, ios, mobile-app-development, native, android

---

[Despia](https://despia.com/) lets you publish an existing web application as an iOS and Android app and use native phone features from JavaScript. Your web project still owns the pages and business logic. Despia supplies the mobile runtime and the tools to create store builds.

For example, a React dashboard can keep its current API and login. On the installed app, the same customer can open a document in the phone’s native viewer. Here is where the website ends and the mobile build begins.

%[https://www.youtube.com/watch?v=OnsNQektzmg] 

## What do I give Despia?

For the hosted setup, start with a production HTTPS URL. Open it on a phone without an editor session. If you reach the customer experience, you have a candidate for **Dynamic App Store Source**. If you reach a preview login or an expired deployment, fix that before creating a build.

Create the project using [the getting started guide](https://setup.despia.com/introduction). Choose identifiers for the store apps. Configure the capabilities you need and produce a test version. An NPM installation alone can’t add a native runtime to an ordinary browser.

## What changes in my code?

Suppose your project has a link to a public PDF. Keep the regular link for browsers. In the installed app, use [Despia’s file viewer](https://setup.despia.com/native-features/file-viewer) to open it.

Install the NPM package in the web project.

```bash
npm install despia-native
```

Use a real PDF on your domain in place of this sample path.

```html
<a id="guide" href="/files/getting-started.pdf">Open the guide</a>
```

In the client module, after your link exists, add the following.

```javascript
import despia from 'despia-native'

const guide = document.querySelector('#guide')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')

if (isDespia) {
  guide.addEventListener('click', event => {
    event.preventDefault()
    despia('fileviewer://?src=' + encodeURIComponent(guide.href))
  })
}
```

The anchor’s `href` property resolves the path to an absolute URL. The browser keeps its standard link behavior. The installed build requests a preview. If the file opens a login page in a private window, don’t assume the native viewer has your website’s session. Use a public sample for this first test and design private file access separately.

## Can I keep using my web framework?

A hosted Next.js or Nuxt app can continue using its server for rendering and API routes. Place device calls in client code where the browser document exists. With a visual builder, check whether it supports package imports or the documented CDN script. For a coding assistant, [connect the optional documentation MCP](https://setup.despia.com/mcp-server) to give it a current reference for each feature.

## Which updates require a store build?

| Example change | Release path to check |
| --- | --- |
| Correct a heading on the hosted website | Deploy the website and check the installed app’s cache |
| Add a device capability that needs an entitlement | Configure signing and install a rebuilt app |
| Add an app icon shortcut | Save the native shortcut and produce a new build |
| Change an API response | Test existing installed versions before rolling out the new contract |

Read [the update guide](https://setup.despia.com/best-practices/updates/overview) for delivery options. Store policies still apply to hosted changes. A website deployment cannot replace a signed entitlement.

## How do I get the app onto a phone?

Start with [TestFlight on iOS](https://setup.despia.com/deployment/apple-ios/automatic) and [a Google Play test track](https://setup.despia.com/deployment/google-android/automatic). Open the PDF, dismiss it, return to your previous screen and test the ordinary website too. Then choose the next capability based on a customer task, such as restoring a subscription or opening the right record from a notification.

If the existing web interface already serves your customers well, that’s where Despia offers the most leverage. If the product depends on a custom native interface or a device API you haven’t confirmed, prototype that requirement before committing to the rest of the release.

For the story behind the product, read [how Despia was created](https://blog.despia.com/how-despia-was-created).