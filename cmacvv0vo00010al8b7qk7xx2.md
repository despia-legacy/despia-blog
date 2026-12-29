---
title: "Despia, React Native, or Flutter?"
seoTitle: "Despia, React Native, or Flutter?"
seoDescription: "Confused about which technology to use for your mobile app? This straightforward guide breaks down the options without the technical jargon."
datePublished: 2025-05-06T19:09:03.156Z
cuid: cmacvv0vo00010al8b7qk7xx2
slug: despia-react-native-or-flutter
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9cf72775-5d1a-4df0-a8cc-a9fa03993fac.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/9cf72775-5d1a-4df0-a8cc-a9fa03993fac.png
tags: react-native, flutter

---

Should you turn your existing web app into a mobile app with [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=despia-react-native-or-flutter&utm_content=home_1), rebuild the interface in React Native or start with Flutter? Take the screen that earns your revenue and work out what you can keep. The most expensive difference is often the amount of working product your team has to recreate and maintain.

## How much of the existing product can you reuse?

Imagine a booking application with a calendar, a payment screen and a customer account. The backend can serve all three approaches. The interface is where the work differs.

| Decision | Despia | React Native | Flutter |
| --- | --- | --- | --- |
| Existing web pages | Keep the web interface in the mobile runtime | A native UI typically replaces DOM elements with mobile components | A Flutter UI typically recreates screens with widgets |
| Existing code | Reuse browser code, web styles and server routes | Share compatible JavaScript or TypeScript logic where browser APIs aren’t required | Reuse backend APIs and implement client logic in Dart where needed |
| Device integration | Check the documented Despia feature and required build settings | Check the framework API, package or native module | Check a plugin or platform integration |
| Design changes | A hosted screen can share its implementation with the website | Decide how the mobile components and website stay aligned | Decide whether Flutter also owns the web interface |

These are common starting points. React Native and Flutter projects can embed web content too. Compare [React Native’s component model](https://reactnative.dev/docs/intro-react-native-components) and [Flutter’s architecture](https://docs.flutter.dev/resources/architectural-overview) with the [Despia runtime](https://setup.despia.com/introduction) before estimating a rewrite.

## Where does Despia save the most work?

Consider changing a booking. You already have a route that checks availability, displays a price and updates the booking on the server. If it works well on a phone, you can publish that URL in Despia and add a native shortcut back to the customer’s reservations. The web team keeps the existing booking rules and the same tests for the form.

For a small proof of concept, register this on the first browser page the app loads. Use an existing protected route. This version assumes a full page navigation is safe and that the server handles direct visits.

```javascript
window.openReservations = () => {
  if (window.location.pathname !== '/reservations') {
    window.location.assign('/reservations')
  }
}
```

In Despia, choose **Add-ons → Hard Coded → Quick Actions → Add New**. Set the label to **My reservations**, leave Quick Link blank and enter `window.openReservations()` in the JavaScript field. Save and install a new build. [Quick Actions](https://setup.despia.com/native-features/quick-actions) call your function directly, so this example needs no NPM package.

Try the shortcut with an expired session. The customer must sign in before any private reservation appears. Try it again during an unsaved edit. If the form loses work, connect the shortcut to your existing router’s confirmation flow before you ship.

## When would I choose React Native?

Consider React Native if you want a mobile interface built from native components and your team already maintains React and TypeScript. Estimate the calendar separately. Logic that calculates dates may transfer cleanly, while a browser calendar that measures DOM elements or depends on CSS needs a different implementation. Prototype keyboard behavior and accessibility with the mobile calendar you actually intend to use.

## When would I choose Flutter?

Consider Flutter if you want to own a custom widget interface across platforms and the team is comfortable working in Dart. Start with the most specialized interaction, such as dragging a booking between time slots. Confirm that the necessary plugins and accessibility behavior fit the product. Include the cost of maintaining your current website if it stays separate.

## How do you compare performance without guessing?

1. Use the same midrange phone, test account, network and representative dataset for each candidate.
2. Time a cold start until the calendar accepts a tap. Separately measure the delay between selecting a slot and seeing a confirmed reservation.
3. Disconnect the network during a save. Check for a useful error, retained form values and duplicate bookings after retry.
4. Record the engineering time to change one booking rule, update both mobile platforms and verify the website still behaves correctly.

A framework name cannot predict the speed of your calendar. If the wait comes from an availability query, changing the interface alone may leave it untouched.

## Choose the smallest project that answers the decision

For an existing web product, start by [building the deployed site in Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=despia-react-native-or-flutter&utm_content=home_2) and testing your hardest workflow. If that meets your requirements, you have a path to [iOS](https://setup.despia.com/deployment/apple-ios/automatic) and [Android](https://setup.despia.com/deployment/google-android/automatic) without replacing the booking UI. If a required device integration or interaction falls short, you have a specific requirement to evaluate in React Native or Flutter.

To test the existing web route first, [build an iOS and Android app from your web project](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps) and compare one real user journey.