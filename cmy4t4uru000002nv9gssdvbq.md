---
title: "Fix Dark Mode and Status Bar Colors in a React Mobile App"
seoTitle: "Fix Dark Mode and Status Bar Colors in a React Mobile App"
seoDescription: "Fix dark mode in a React mobile app with Despia. Match the status bar to your page, remove double padding and check both color schemes before release."
datePublished: 2026-12-26T19:23:29.600Z
cuid: cmy4t4uru000002nv9gssdvbq
slug: react-mobile-app-dark-mode-status-bar
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/7ba9053c-5956-4eef-9c96-8ce7f7222e7c.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/7ba9053c-5956-4eef-9c96-8ce7f7222e7c.png
tags: css, react, mobile-development

---

Does your React app switch to dark mode while the clock and battery disappear against the new background? The clock sits outside your React component tree. If only the card in the middle of the screen changes color, the area under the status bar can keep the previous theme.

You can handle automatic appearance with CSS and the [Despia status bar settings](https://setup.despia.com/native-features/light-and-dark-mode). No additional React state or SDK call is needed for a theme that follows the phone.

Switch system appearance while testing the builds in the [React guide to publishing on iOS and Android](https://blog.despia.com/turn-a-react-web-app-into-a-mobile-app).

## Decide who adds the top padding

For a layout that draws behind the status bar, open **App > Settings > Status Bar** in [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=react-mobile-app-dark-mode-status-bar&utm_content=home_1). Enable **Fullscreen Mode** and disable **Auto-Inject Safe Area** for the example below. Set light mode status bar text to black and dark mode text to white. Install a fresh build with those settings.

The CSS now owns the inset. Check your existing header for another use of `env(safe-area-inset-top)` or a hardcoded spacer before adding it.

## Put the theme in the global stylesheet

Place this in the stylesheet imported by your React entry point. Keep it outside any component-specific selector.

```text
:root {
  color-scheme: light;
  --page: #ffffff;
  --ink: #151515;
  background: var(--page);
  color: var(--ink);
}
@media (prefers-color-scheme: dark) {
  :root {
    color-scheme: dark;
    --page: #151515;
    --ink: #ffffff;
  }
}
body {
  margin: 0;
  padding-top: var(--safe-area-top, 0px);
}
```

If the first screen has a fixed header, it may need to own that padding instead of the body. Choose one place. Check the bottom controls separately with the [WebView safe area test](https://blog.despia.com/webview-safe-area-bottom-bar-cursor-codex).

## Show the computed colors on the phone

Create `ThemeCheck.jsx` and temporarily render `<ThemeCheck />` inside the affected route. If your fixed header paints the area behind the clock, give that header the attribute `data-status-header`. The panel reads the same CSS values as the page and lets you check them after rotating the phone. It doesn’t change the native colors or request any permissions.

```jsx
import { useEffect, useState } from 'react'

export default function ThemeCheck() {
  const [values, setValues] = useState({})
  const [revision, setRevision] = useState(0)
  useEffect(() => {
    const dark = window.matchMedia('(prefers-color-scheme: dark)')
    function measure() {
      const root = getComputedStyle(document.documentElement)
      const body = getComputedStyle(document.body)
      const header = document.querySelector('[data-status-header]')
      const style = header ? getComputedStyle(header) : null
      setValues({
        preference: dark.matches ? 'dark' : 'light',
        page: root.backgroundColor,
        header: style?.backgroundColor ?? 'No marked header',
        bodyPadding: body.paddingTop,
        headerPadding: style?.paddingTop ?? 'No marked header',
        inset: root.getPropertyValue('--safe-area-top').trim() || 'Unset on root'
      })
    }
    measure()
    dark.addEventListener('change', measure)
    window.addEventListener('resize', measure)
    return () => {
      dark.removeEventListener('change', measure)
      window.removeEventListener('resize', measure)
    }
  }, [revision])
  return <section>
    <button type="button" onClick={() => setRevision(n => n + 1)}>Check colors</button>
    <dl>{Object.entries(values).map(([key, value]) => (
      <div key={key}><dt>{key}</dt><dd>{value}</dd></div>
    ))}</dl>
  </section>
}
```

Here is an example of a mismatch. These are illustrative CSS readings from the web page. The actual safe area varies by device and window.

```json
{
  "preference": "dark",
  "page": "rgb(21, 21, 21)",
  "header": "rgb(255, 255, 255)",
  "bodyPadding": "47px",
  "headerPadding": "47px",
  "inset": "47px"
}
```

`values.page` changed correctly but `values.header` is still white. If that header sits under white status text, set its background to `var(--page)` and test again. The two padding readings also deserve a look. Inspect whether the header participates in normal layout or is fixed before deciding which inset to remove. Equal values alone don’t prove the padding is doubled.

A transparent header may reveal a parent or an image behind it. Inspect that surface too. The panel can’t read the color iOS or Android chose for the clock. Compare the physical screen with the measurements once the transition settles.

## Separate a CSS failure from a native one

We emulated light and dark preferences in Chromium with a simulated 24px top inset. The root background changed from white to dark gray. The body’s top padding stayed at 24px in both modes. That test catches a disappearing inset during the theme switch.

On a phone, change the system appearance while the app is visible. Check the clock above a plain screen and again above a full-width image. If your app has its own manual theme switch, follow Despia’s guidance on updating status bar text after the visual transition finishes. The automatic CSS example assumes the system controls the theme.