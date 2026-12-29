---
title: "How to Turn a Bolt.new Web App Into a Mobile App"
seoTitle: "How to Turn a Bolt.new Web App Into a Mobile App"
seoDescription: "Publish your Bolt.new web app to the App Store and Google Play with Despia. Connect the live URL, test sign-in and let users share a public project link."
datePublished: 2026-12-28T15:47:18.646Z
cuid: cmy7gajnx000202qh59dpcjx1
slug: bolt-new-web-app-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c96a9ccc-0c87-4c1b-acac-056ae491d49e.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c96a9ccc-0c87-4c1b-acac-056ae491d49e.png
tags: javascript, react, mobile-development

---

If you’ve built a web app with Bolt.new, you can use [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=bolt-new-web-app-ios-android&utm_content=home_1) to ship that project on iOS and Android. Your customers download an app with your icon. You keep working on the screens and backend in Bolt.

## Take the published app out of the Bolt preview

Choose [Publish in Bolt](https://support.bolt.new/bolt-cloud/hosting/publish). Copy the published URL and open it in a private browser on your phone. [Create a project in Despia Studio](https://v3.despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=bolt-new-web-app-ios-android&utm_content=studio_1) and enter that address under **Dynamic App Store Source**.

There are three different links in a typical project. For a portfolio builder, here’s where each belongs.

| Link | Who should open it? |
| --- | --- |
| Bolt project or [preview](https://support.bolt.new/building/preview-controls) | Your development team |
| `https://example.com/dashboard` | The signed-in creator launching your app |
| `https://example.com/p/river-studio` | A visitor viewing the creator’s published portfolio |

Use the dashboard for the app icon. If login opens a provider page and sends you back to a preview domain, check the allowed callbacks in your auth provider and the production site URL in the project. Keep the redirect list limited to addresses you control.

## Build your Bolt app for iPhone

Give the app its name and icon in Studio. [Register the iOS bundle identifiers](https://setup.despia.com/deployment/apple-ios/automatic) under your Apple Developer team. In App Store Connect create the iOS app using the main identifier.

1. Generate a team API key with the App Manager role. In **Publish → iOS → Build Settings → Add Development Team** in Despia, [enter the Key ID and Issuer ID and upload the private key](https://setup.despia.com/deployment/apple-ios/publishing-credentials). Keep it out of Bolt chat.
2. Choose **Publish App**. When the build finishes processing, assign it to an internal TestFlight group. Invite an eligible tester and install from the iPhone.
3. Create a sample portfolio in the app, publish it and open its public page on another phone. Verify that the second phone can view the portfolio without gaining edit access.

## Get a Google Play installation

Copy the Android package from **Project → Android → Bundle ID**. Register it in Play Console and create the app. Under **Publish App → Google Android**, you can download an APK for a direct device test. For Google Play [choose the signed Android App Bundle](https://setup.despia.com/deployment/google-android/automatic).

Create an internal testing release, upload the AAB, configure signing and roll out to your tester list. Follow the opt-in link. Try editing a title on Android and check the public page on iPhone. If it still shows an old title, confirm both clients are using the published project and database before changing the app build.

## Send your app for review

Provide a safe test creator account, a sample portfolio and steps for publishing it. Complete the privacy disclosures and store listings. If users publish material for other people to see, review the [user-generated content requirements](https://developer.apple.com/app-store/review/guidelines/#user-generated-content) for the product you built.

Select the iPhone build in App Store Connect, choose **Add for Review**, then [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). On Google Play finish App access and Data safety, meet any [closed testing requirements](https://support.google.com/googleplay/android-developer/answer/14151465) and [create a production release](https://support.google.com/googleplay/android-developer/answer/9859348). Send changes awaiting review in Publishing overview.

## Optional — give creators a native Share button

If you want this at launch, test it before submitting. Ask Bolt to add the NPM package to the web project.

> Read <https://setup.despia.com/native-features/share-dialog>. Install despia-native. On the portfolio dashboard, use our existing published slug to share the public portfolio from the Despia app. Hide the button for unpublished work. Keep a normal public link in the browser and exclude editor tokens.

For a client-rendered React dashboard, this component expects a public record like the following.

```json
{"title":"River Studio","slug":"river-studio","published":true}
```

```jsx
import despia from 'despia-native'

export default function PortfolioLink({ project }) {
  if (!project?.published || !/^[a-z0-9-]+$/.test(project.slug ?? '')) return null
  const link = new URL('/p/' + project.slug, window.location.origin)
  const isDespia = navigator.userAgent.toLowerCase().includes('despia')

  return <div>
    <a href={link.href}>View public portfolio</a>
    {isDespia && <button type="button" onClick={() => {
      const message = encodeURIComponent(project.title)
      const url = encodeURIComponent(link.href)
      despia('shareapp://message?=' + message + '&url=' + url)
    }}>Share portfolio</button>}
  </div>
}
```

Replace the sample path with your public route. Here `project.slug` gives the recipient `/p/river-studio` even when the sender is inside the dashboard. The server still needs to enforce publication status. Cancel the sheet and confirm the draft remains intact. Then try the link while signed out.

## What if the shared page includes restricted content?

Keep a public preview separate from the restricted action. If you need an age signal, [connect the native age request to your Bolt.new screen](https://blog.despia.com/bolt-new-web-app-age-check-iframe). Open the same link on a second device and decline the request. Make sure the page handles that choice without borrowing the creator’s result.

[Build your Bolt web app with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=bolt-new-web-app-ios-android&utm_content=home_2).
