---
title: "Publish a Laravel Web App on iOS and Android"
seoTitle: "Publish a Laravel Web App on iOS and Android"
seoDescription: "Turn a Laravel web app into iOS and Android apps with Despia. Keep PHP, Blade and authentication on your server and test a signed-in form before launch."
datePublished: 2026-12-28T15:47:19.042Z
cuid: cmy7gajyq000107jm0iwmdptq
slug: laravel-web-app-ios-android
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/50761f6a-4ba6-4464-bca9-3943e2d891c6.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/50761f6a-4ba6-4464-bca9-3943e2d891c6.png
tags: laravel, php, mobile-development

---

Can you publish a Laravel app on the App Store and Google Play without rewriting your Blade views? Yes. [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=laravel-web-app-ios-android&utm_content=home_1) loads your hosted Laravel application. PHP still runs on your server, and the phone opens the pages Laravel returns.

## Connect a Laravel route to the app icon

[Create your app in Despia Studio](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=laravel-web-app-ios-android&utm_content=studio_1) and set **Dynamic App Store Source** to the published URL of the customer route. For a service portal, try `https://example.com/tickets`. Use the full HTTPS address. A filesystem path to your Laravel project won’t work on a phone.

If your site is already live, leave its deployment in place. For a new deployment, [configure your web server](https://laravel.com/php/docs/deployment) to serve Laravel’s public directory. Keep the application’s environment file outside public access. Build the frontend assets using the project’s [Vite setup](https://laravel.com/php/docs/vite). The compiled assets alone cannot execute a PHP controller.

## Will existing customer accounts work?

If a customer can sign in but saving fails, check that the form submits to the same HTTPS origin and includes a current CSRF token.

Your existing user records stay in Laravel. Expect a customer to sign in on the phone even if their desktop browser has an active session. To test the complete flow, create a sample ticket and try this sequence.

1. Open the tickets route while signed out. Complete login and open the sample ticket.
2. Add a comment from the phone and reload it on desktop. Check the author and timestamp.
3. Sign in as a different customer and request the same ticket URL. Your authorization policy should prevent access.

If a Blade form loads but the POST returns a 419 response, check the session cookie domain, HTTPS setup and the form’s CSRF token. A login redirect to another domain can leave the form and the session on different hosts. Keep CSRF protection enabled.

## Install on Android and submit to Google Play

Set your display name and artwork. In Despia copy **Project → Android → Bundle ID**, register the package in Play Console and create your listing. Under **Publish App → Google Android** select APK for a direct trial, or [generate the signed AAB](https://setup.despia.com/deployment/google-android/automatic) for Google Play.

Upload the bundle to an internal test release, finish Play signing and send your testers the opt-in link after rollout. Repeat the comment test from the Play installation. Complete your listing, Data safety and App access information. After [required testing](https://support.google.com/googleplay/android-developer/answer/14151465) and production access, [prepare your release](https://support.google.com/googleplay/android-developer/answer/9859348) and send it for review.

## Sign and submit the iPhone build

[Register the iOS identifiers](https://setup.despia.com/deployment/apple-ios/automatic) and create the App Store Connect record with the primary bundle ID. Add your team in Despia under **Publish → iOS → Build Settings**. [Connect an App Manager API key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) with its .p8 file, Key ID and Issuer ID. You don’t need to add these Apple credentials to Laravel.

Select **Publish App** for iOS. When the upload is processed, assign it to an internal TestFlight group and invite an eligible tester. Try uploading an attachment from the iPhone. Provide a test login with a ticket that can be edited safely. Attach the build, finish privacy and listing details and choose **Add for Review** followed by [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/).

## Optional — share a public help article from a private ticket

A support ticket often links to a help article. A customer should be able to send someone the article without forwarding the ticket. Here’s how to do that with a normal Blade link and the [native share dialog](https://setup.despia.com/native-features/share-dialog).

Assume `help.show` is your public named route and `$article` is a published help article. In your Blade view, keep the regular link usable on the website.

```html
<a id="help-article" href="{{ route('help.show', $article) }}">
  {{ $article->title }}
</a>
<button type="button" id="share-help" hidden>Share article</button>
```

Install with NPM using `npm install despia-native`. Add the following to the Vite entry loaded by that page, commonly `resources/js/app.js`.

```javascript
import despia from 'despia-native'

const link = document.querySelector('#help-article')
const button = document.querySelector('#share-help')
const isDespia = navigator.userAgent.toLowerCase().includes('despia')

if (link && button && isDespia) {
  button.hidden = false
  button.addEventListener('click', () => {
    const title = encodeURIComponent(link.textContent.trim())
    const destination = encodeURIComponent(link.href)
    despia('shareapp://message?=' + title + '&url=' + destination)
  })
}
```

Rebuild your assets and deploy. Send the link to a signed-out browser. If it opens the ticket, inspect the generated anchor before shipping. The example uses the article’s own route and never reads the current ticket address.

## Open a service record from a physical tag

For a support team working on equipment, [add NFC to the Laravel app](https://blog.despia.com/laravel-nfc-mobile-app). Let a technician scan the tag to find the machine, then have Laravel authorize the request before returning private tickets. Test with an account assigned to another customer.

[Connect your live Laravel app to Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=laravel-web-app-ios-android&utm_content=home_2).
