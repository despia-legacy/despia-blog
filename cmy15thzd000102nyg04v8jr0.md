---
title: "How to Add Google AdMob to a Replit Mobile App on iOS and Android"
seoTitle: "How to Add Google AdMob to a Replit Mobile App"
seoDescription: "Add Google AdMob to a Replit mobile app with Despia. Show native ads from JavaScript and verify AdMob reward callbacks on your Replit backend."
datePublished: 2026-12-24T06:07:30.102Z
cuid: cmy15thzd000102nyg04v8jr0
slug: replit-admob-interstitial-rewarded-ads
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d15fe77f-766b-45b6-8d73-bca391555f0e.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/d15fe77f-766b-45b6-8d73-bca391555f0e.png
tags: admob, javascript, ios, android, replit

---

If you’ve built a web app on Replit and want to monetize it with Google AdMob, installing a package in the Replit Shell is only part of the setup. Google’s Mobile Ads SDK has to run on the user’s iPhone or Android device. In this guide we’ll show you how to add it through Despia while keeping your frontend and backend on Replit.

## Can I keep hosting my app on Replit?

Yes. [Publish your Replit web app](https://docs.replit.com/cloud-services/deployments/about-deployments) and paste its public HTTPS URL into [Despia](https://setup.despia.com/platform-support/replit). If you have a custom domain, use the URL you plan to keep after release.

You’ll be working in two places. Your frontend asks the phone to show an ad. Your backend can receive a separate confirmation from Google when someone earns a reward. Running the frontend command on your Replit server won’t open anything on a phone.

## Create your ads and enable them in Despia

Open [Google AdMob](https://admob.google.com/) and choose **Apps → Add app**. Create separate entries for iOS and Android. In each entry, create an **Interstitial** ad unit and a **Rewarded** ad unit. For rewarded ads, set the amount and item to match your offer.

Copy the App IDs and the corresponding unit IDs into **App → Integrations → AdMob** in the Despia Editor. App IDs contain `~` and unit IDs contain `/`. Set up **Privacy & messaging** in AdMob, add [Privacy choices](https://setup.despia.com/native-features/admob/privacy-choices) where required and build both apps. Changing the IDs later requires another native build.

## Install the Despia SDK in the Replit Shell

Open the folder containing your frontend’s package.json and run the following command. Replit Agent can also install the NPM package for you.

```bash
npm install despia-native
```

Import the package in your frontend file.

```javascript
import despia from 'despia-native'
```

## Which JavaScript calls display the ads?

For an interstitial, put the following at a natural pause after the user has finished an activity.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('admob://interstitial')
```

For a rewarded ad, first register the result callback once in the browser.

```javascript
window.onAdMobRewardedResult = ({ status }) => {
  console.log(status)
}
```

Now put the following in the click event for the button that offers the reward.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
if (isDespia) despia('displayrewardedad://')
```

Run these in the installed app. The result appears in the client console. If you’re looking at the Replit backend logs, you won’t see the phone’s JavaScript log there.

Only `rewarded` indicates that the benefit was earned. On `dismissed`, `unavailable`, `failed` or `busy`, let the person keep using the app. Keep the handler registered because a delayed reward can follow a dismissal.

## How do I save the reward to a user’s account?

If your app keeps balances on Replit, use [Google’s server-side verification](https://support.google.com/admob/answer/9603226). Google sends a signed callback directly to your backend. You can verify that callback even after the user has closed the app.

1. Deploy a public HTTPS callback endpoint and enter its URL in each rewarded unit’s verification settings.
2. When an authenticated user requests an offer, issue a single-use token bound to their account.
3. Pass that token to Despia as `custom_data`. You can include an opaque account identifier as `user_id`. Leave personal information out of both.
4. Follow [Google’s verification guide](https://developers.google.com/admob/android/ssv). Validate the original signed query, expected unit, reward and account token. Credit each verified `transaction_id` only once.

For step three, use this instead of the plain rewarded call. Here `accountId` and `rewardToken` are the values your backend has already returned.

```javascript
const isDespia = navigator.userAgent.toLowerCase().includes('despia')
const params = new URLSearchParams({ user_id: accountId, custom_data: rewardToken })
if (isDespia) despia('displayrewardedad://?' + params)
```

## How do I test the callback?

Use the callback tester in AdMob to check the endpoint. Then register your phones as test devices on [iOS](https://developers.google.com/admob/ios/test-ads) and [Android](https://developers.google.com/admob/android/test-ads). Use your own verification-enabled units for that test. Google’s demo units let you test the interface without testing delivery to your own endpoint.

## Get it on the stores

[See the Despia server verification example](https://setup.despia.com/native-features/admob/rewarded-ads#verify-rewards-on-your-server) or [connect your Replit app to Despia](https://despia.com/).
