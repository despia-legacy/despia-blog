---
title: "Why Does My Lovable App Only Open as a Website on iPhone?"
seoTitle: "Why Does My Lovable App Only Open as a Website on iPhone?"
seoDescription: "Check whether Lovable built a website, a React Native screen or a WebView. Trace the code and choose how to ship your existing app on iPhone."
datePublished: 2026-12-28T04:10:41.067Z
cuid: cmy6reofr000308l652fo3ljt
slug: why-does-my-lovable-app-only-open-as-a-website-on-iphone
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/58331c03-f7e2-42f2-8437-3dea834e6a35.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/58331c03-f7e2-42f2-8437-3dea834e6a35.png

---

If you asked Lovable to make your app mobile-friendly and got a link that opens in Safari, you may have exactly what you requested. Lovable distinguishes a responsive website from a mobile app. You can build an iPhone app with Lovable, or you can keep the web interface you've already built and ship it with Despia.

Which path makes sense depends on what you already have. Let's find out whether your customer is looking at a website, an embedded web screen or a React Native screen before you spend time rebuilding it.

## What did Lovable actually build?

[Lovable's mobile documentation](https://docs.lovable.dev/features/mobile-apps) explains the difference between asking for something that works well on phones and requesting a native iOS or Android app. Its mobile offering uses Expo and React Native. A website can also serve as the backend for the mobile app, including sign-in and stored data.

That last detail matters. Seeing your website's domain in a network request doesn't establish that the interface is a WebView. A native screen can fetch an order from your domain and display it with native controls.

Start with the item you sent the customer. A published HTTPS link tests a website when opened in Safari. A Home Screen shortcut alone doesn't prove you have an App Store build. For an iOS beta, ask for the version and build installed through TestFlight. Then pick one screen, such as Order history, and follow the code that opens it.

## How do I check for a WebView in a React Native project?

If you have the source locally and ripgrep installed, run these read-only searches from the project root. You can also search for the same terms in your editor.

```bash
rg -n 'react-native-webview|<WebView' -g '*.tsx' -g '*.jsx' -g '*.js' -g '*.ts'
rg -n 'OrderHistory|OrderDetails|/orders' -g '*.tsx' -g '*.jsx' -g '*.js' -g '*.ts'
```

Read the import and the component returned by the route. For example, these two short JSX fragments give you different evidence.

```jsx
// A component imported from react-native-webview
<WebView source={{ uri: 'https://example.com/orders' }} />
```

```jsx
// FlatList and Text imported from react-native
<FlatList
  data={orders}
  keyExtractor={order => String(order.id)}
  renderItem={({ item }) => <Text>{item.reference}</Text>}
/>
```

The first loads the orders page. The second renders a list from data. Given `[{"id":42,"reference":"Order 42"}]`, the row reads **Order 42**. These are code patterns to recognize in an existing project. Installing another dependency won't tell you which one your app uses.

If the search finds a WebView only inside a help page, don't describe the entire app as a wrapper. If it finds nothing, check imported components and aliases. Follow the tap from the navigation menu to the component actually displayed.

## What if Apple rejected the app under 4.2?

[Apple's minimum functionality guideline](https://developer.apple.com/app-store/review/guidelines/#minimum-functionality) concerns the usefulness of the experience. A React Native list can still stop at a dead end. Open an order from a fresh install, view its details, take the action advertised on your store page and return to the list. Check whether the updated state survives closing and reopening the app.

If the button opens a second login in Safari, trace the destination and session boundary. If the app shows an empty list, check the signed-in account and published backend. Rebuilding the list won't populate a demo account with orders.

## Should I keep the Lovable mobile app or use Despia?

If your React Native screens already work and your team wants to maintain them, fix the affected route in that project. If the complete ordering experience already exists on the web and the mobile version keeps falling behind, [connect the existing Lovable web app to Despia](https://setup.despia.com/platform-support/lovable). That's a way to keep one interface for the order flow while adding device integrations where they help.

For example, use [deep linking](https://setup.despia.com/native-features/deeplinking) to bring a returning customer to the correct order. Test cold launch, expired sign-in and a link to an order the user doesn't own. Keep authorization on the server. Compare the two versions using those same tasks before choosing [your mobile delivery path](https://despia.com/).