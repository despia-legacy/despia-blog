---
title: "Building Your First Native Mobile App with Lovable.dev"
seoTitle: "Building Your First Native Mobile App with Lovable.dev"
seoDescription: "Build your first Lovable mobile app with Despia. Install it through TestFlight and Google Play, add a local reminder and prepare both store submissions."
datePublished: 2025-09-04T01:37:30.967Z
cuid: cmf4qktav000202jlef18boa7
slug: building-your-first-native-mobile-app-with-lovabledev
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/43989bd4-24db-4a51-bb90-b29de9190f1f.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/43989bd4-24db-4a51-bb90-b29de9190f1f.png
tags: lovable, vibe-coding, lovable-ai, despia

---

Built a task list in Lovable? You can publish the same project as an iPhone and Android app with [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=building-your-first-native-mobile-app-with-lovabledev&utm_content=home_1). We’ll install it first, then add a reminder that brings someone back to their tasks.

## Connect your existing task list

Publish the site in Lovable. Copy the published URL for the list, such as `https://example.com/tasks`. [Create a Despia project](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=building-your-first-native-mobile-app-with-lovabledev&utm_content=studio_1) and paste the address into **Dynamic App Store Source**. Verify the route works after signing in from a fresh tab. [See the Lovable setup](https://setup.despia.com/platform-support/lovable).

Set the app name, icon and mobile identifiers. If reminders are part of your launch, follow the example below before the final test and submission.

## Build the iPhone and Android apps

**iPhone**. Follow [Despia’s Apple setup](https://setup.despia.com/deployment/apple-ios/automatic) to register the identifiers and create your App Store Connect record. Open **Publish → iOS → Build Settings → Add Development Team**. [Connect the App Manager API key](https://setup.despia.com/deployment/apple-ios/publishing-credentials) and publish. Assign the processed build to an internal TestFlight group and invite an eligible tester.

**Android**. Use the package name under **Project → Android → Bundle ID** to register the app in Play Console. Create the listing. Under **Publish App → Google Android**, choose APK for direct testing or [generate a signed AAB for Google Play](https://setup.despia.com/deployment/google-android/automatic). Upload it to Internal testing, set up signing and roll out the release. Send your testers the opt-in link.

## Get your task list into the stores

1. Create a task and mark it complete. Open it again on the website. If notifications are enabled, also try declining permission. The task list should still work.
2. Complete the listings, screenshots and privacy disclosures. Give reviewers a sample task and access to a test account.
3. Attach your iOS build, click **Add for Review** and [Submit for Review](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app/). On Play finish Data safety and [required tests](https://support.google.com/googleplay/android-developer/answer/14151465), then [prepare a production release](https://support.google.com/googleplay/android-developer/answer/9859348) and send the changes for review.

## Optional — bring customers back with a local reminder

Replace the sample tasks URL with your published route. Check [local notification setup](https://setup.despia.com/native-features/offline-push) and test notification permission on the installed device.

## Ask Lovable to add the button

> Read https://setup.despia.com/native-features/offline-push and https://setup.despia.com/platform-support/lovable first. Install despia-native from NPM in my web project. Find the existing task list and add one optional reminder button for the installed app. Use a 60 second delay for testing. Do not schedule anything during render. Keep private task names out of notification text. Show me the published route that opens from the notification.

You can also [connect Despia’s documentation MCP](https://setup.despia.com/lovable/connect-mcp) so Lovable can look up the integration directly. If you work from your own checkout, run `npm install despia-native` in the Lovable project.

## Schedule a local reminder from React

Add this component in the client part of your project. It assumes permission is already granted. The user chooses when to create the reminder. No push server is involved in scheduling it.

```javascript
import { createElement, useEffect, useState } from 'react'
import despia from 'despia-native'

export default function TaskReminder() {
  const [mobile, setMobile] = useState(false)
  const [sent, setSent] = useState(false)

  useEffect(() => {
    setMobile(navigator.userAgent.toLowerCase().includes('despia'))
  }, [])

  if (!mobile) return null
  return createElement('button', {
    type: 'button',
    disabled: sent,
    onClick: () => {
      const seconds = 60
      const body = encodeURIComponent('Open your task list')
      const title = encodeURIComponent('Task reminder')
      const url = encodeURIComponent('https://example.com/tasks')
      despia('sendlocalpushmsg://push.send?s=' + seconds +
        '=msg!' + body + '&!#' + title + '&!#' + url)
      setSent(true)
    }
  }, sent ? 'Reminder requested' : 'Remind me in one minute')
}
```

Render `<TaskReminder />` next to the list heading. The order of the fields matters. The command starts with the delay in seconds, then uses `=msg!` before the message and `&!#` between the remaining fields. Encode each value separately so a query in the destination can’t become part of the command.

**Reminder requested** means the button sent the command. It does not confirm delivery. The disabled button prevents an immediate second tap while that component remains mounted. It doesn’t cancel a notification or persist across visits.

## Check each part on a phone

| Test | What to look for |
| --- | --- |
| Open the site in a browser | The task list still works without the native button |
| Allow notifications and tap once | One request appears in the UI |
| Put the app in the background | Look for Task reminder after the delay, allowing for device delivery settings |
| Tap while signed out | Your login flow runs before private tasks become visible |
| Disable notifications and retry | The app still works. Don’t treat the request as proof of delivery. |

If the notification arrives but opens a blank screen, visit the destination directly and check the hosting fallback and authentication redirect. A locally scheduled notification can arrive without a connection. The linked page may still need the network.

If you already have a Lovable project, [connect it to Despia without rewriting the original prompt](https://blog.despia.com/despia-lovable-setup-no-master-prompt-needed). Begin with one action you can test on your phone.