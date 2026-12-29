---
title: "Slow Lovable App? Test TanStack Start Navigation on Mobile"
seoTitle: "Slow Lovable App? Test TanStack Start Navigation on Mobile"
seoDescription: "Check why your Lovable mobile app reloads between screens. Compare document requests, routing and slow API calls in TanStack Start before changing SSR."
datePublished: 2026-08-08T06:50:58.186Z
cuid: cmsk0ludi00000ai31jbg2k9o
slug: lovable-mobile-app-slow-turn-off-ssr-in-tanstack-start
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0980b0bb-f435-4204-b853-555eb346e964.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/0980b0bb-f435-4204-b853-555eb346e964.png
tags: reactjs, webapp, pwa, tanstack, lovable

---

If your Lovable app flashes white every time you change screens, you may be loading a new document on every tap. Before turning off server-side rendering, check what actually reloads. When you use [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=lovable-mobile-app-slow-turn-off-ssr-in-tanstack-start&utm_content=home_1) to ship the same URL as a mobile app, the fix may be as small as changing one internal link.

To compare navigation on actual devices, [set up the Lovable project in Despia for TestFlight and Google Play](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app).

## What does a slow screen change look like?

Open the published site in a browser and pick two private screens, such as Orders and Order details. Go from the list to an order and back twice. Repeat the route inside the installed app. Keep the same account, network and test order.

| Symptom | First place to look |
| --- | --- |
| The entire document loads again | A normal anchor, a location assignment, a form submission or a redirect |
| The navigation stays visible but the page is empty | A pending route, data loader or lazy-loaded chunk |
| The order appears quickly on the second visit | The first request, caching and initial bundle size |
| Only the installed app is affected | The launch host, authentication redirects and cached app resources |

## Did the browser replace the document?

In browser developer tools, open Network, turn on Preserve log and select the document filter. Clear the visible list after the first page opens. Tap the internal link once. Check whether a new **top-level** document appeared, excluding embedded frames. Inspect the initiator and any redirects.

You can also run this twice in the browser console, before and after navigating. Keep the first value in your notes.

```javascript
console.table({
  documentStarted: performance.timeOrigin,
  navigation: performance.getEntriesByType('navigation')[0]?.type,
  path: location.pathname
})
```

For example, the path may change from `/orders` to `/orders/42` while the document start stays the same. In that case, inspect slow API calls or component loading before changing your rendering strategy. A different time origin suggests a different document. A back navigation can also restore an earlier document from the browser cache, so use a forward tap for this comparison.

## Fix an internal TanStack Router link

Check your project dependencies. Use this example only if the project uses TanStack Router and already defines the route `/orders/$orderId`. A Vite project using React Router needs its own router’s link component.

```jsx
import { Link } from '@tanstack/react-router'

<Link to="/orders/$orderId" params={{ orderId: String(order.id) }}>
  View order
</Link>
```

Put the import at the top of the list component and the link inside the row where `order` is available. For a parameterized route, use the exact parameter name from the route definition. Leave downloads, external domains and authentication redirects alone. See [TanStack Router navigation](https://tanstack.com/router/latest/docs/framework/react/guide/navigation).

## What should I ask Lovable to inspect?

> Read https://setup.despia.com/roadblocks/runtime/empty-pages and check my actual router dependencies. Trace the Orders link from its tap to the next rendered screen. Identify the first document request or slow loader. Propose one change to that route. Keep server-side authentication, public metadata and provider redirects intact. Explain how to verify the result on a direct visit and a second in-app tap.

## When should I change SSR?

Server rendering and navigation are separate decisions. A server-rendered first page can still use client-side routing. If a specific component depends on browser globals, move the browser work into the client lifecycle first. For a confirmed rendering issue, compare [TanStack Start’s selective SSR options](https://tanstack.com/start/latest/docs/framework/react/guide/selective-ssr) for that route before changing the entire site.

Deploy the smallest change to a test environment. Open the order by URL, refresh it, sign out, sign in and use Back. Check that private records still require authorization. Then repeat the two taps inside the installed Despia app. Compare the number of document requests and the time until the order is usable. If you change native configuration as well, follow the [Despia update guide](https://setup.despia.com/best-practices/updates/overview) to choose the right release path.
