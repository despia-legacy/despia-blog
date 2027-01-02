---
title: "How to Fix Android WebView Keyboard Overlap in React"
seoTitle: "How to Fix Android WebView Keyboard Overlap in React"
seoDescription: "Fix Android WebView keyboard overlap in React with Despia. Keep your checkout button visible, avoid double spacing and test on Google Play before release."
datePublished: 2027-01-02T12:24:40.108Z
cuid: cmyee97ee000202pb41zcafvg
slug: android-webview-keyboard-overlap-react
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/40d55df8-766e-4580-97bb-7ae537862b97.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/40d55df8-766e-4580-97bb-7ae537862b97.png
tags: css, android, reactjs, webview

---

If the Android keyboard covers **Continue** in your React checkout, you might have tried moving the button up by the height of the keyboard. Did that leave a big empty space under it?

You can fix both problems in your existing React Web App. When you build it for Android with [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=android-webview-keyboard-overlap-react&utm_content=home_1), you get to choose who makes room for the keyboard. **For a regular form, let Android resize the page. For a fixed screen, ask Despia for the space the keyboard covers and use it once.**

We’ll put the shipping fields and the button in the same React component. The goal is to keep the button visible while someone types in the last field.

## Which keyboard mode should I use?

Start with a current build. In [Despia Studio](https://v3.despia.com/auth?utm_source=despia_blog&utm_medium=referral&utm_campaign=android-webview-keyboard-overlap-react&utm_content=studio_1), create a project with your deployed React HTTPS URL in **Dynamic App Store Source**. If you already have a project, keep it. Generate and install a fresh Android build with the [January 1 keyboard changes](https://setup.despia.com/changelog). Deploying CSS alone won’t update the WebView’s native keyboard handling.

| What you want | What to use in Despia V3 | What React needs to do |
| --- | --- | --- |
| Let a long form get shorter when you type | Resize, the Android default | Let the fields scroll. Keep the button at the end of the available space. |
| Keep the page behind the keyboard and lift the controls | Overlay on Android 11 or later | Use the keyboard inset once for the controls that need to move. |
| Support older Android versions | Resize | Keep the form usable with a zero inset. |

If your checkout already fits in resize mode, you can skip the JavaScript below. Look for a second adjustment in your styles first. A hardcoded footer offset or a handler that subtracts the keyboard height from the window height could be moving the same button twice.

## How do I keep the keyboard over a fixed React screen?

For a React DOM app that uses a fixed layout throughout, put this in your **browser entry file**, for example `src/main.jsx`, before rendering React. Run it on every full page load, before a field can receive focus. This setting needs no SDK import. The guard assumes your installed build includes both [user agent markers](https://setup.despia.com/native-features/user-agent). A custom user agent can omit them.

```javascript
const isNativeAndroid = /android/i.test(navigator.userAgent) &&
  /despia/i.test(navigator.userAgent)

if (isNativeAndroid && navigator.virtualKeyboard) {
  navigator.virtualKeyboard.overlaysContent = true
}
```

There’s one easy way to undo that change in an older project. Search the startup code and route handlers for `preventdefault://autoscroll?enabled=false`. On Android that command selects **resize**. Remove the conflicting call from the overlay path. The [Despia keyboard reference](https://setup.despia.com/native-features/prevent-autoscroll) explains why the same command behaves differently on iOS.

If only checkout uses overlay, set the property before opening that screen and restore its previous value when leaving. React Router can switch screens without reloading the document. An input with `autoFocus` can already have focus by the time a component effect runs.

## Put the button where the customer can reach it

Here’s a complete checkout step you can try on a test route. Save it as `Delivery.jsx` and render `<Delivery />` on that route. It keeps the address in React state so you can check the result without placing an order. Keep your existing server validation and order submission separate.

```jsx
import { useState } from 'react'
import './delivery.css'

export default function Delivery() {
  const [address, setAddress] = useState('')
  const [unit, setUnit] = useState('')
  const [review, setReview] = useState(false)

  return (
    <form className="delivery" onSubmit={event => {
      event.preventDefault()
      setReview(!review)
    }}>
      <div className="delivery-fields">
        <h1>{review ? 'Review delivery' : 'Delivery address'}</h1>
        {review ? (
          <p role="status">{address}{unit && ', ' + unit}</p>
        ) : (
          <>
            <label>Street address
              <input required autoComplete="address-line1"
                value={address}
                onChange={event => setAddress(event.target.value)} />
            </label>
            <label>Apartment or unit
              <input autoComplete="address-line2"
                value={unit}
                onChange={event => setUnit(event.target.value)} />
            </label>
          </>
        )}
      </div>
      <button type="submit">{review ? 'Edit address' : 'Continue'}</button>
    </form>
  )
}
```

Put these rules in `delivery.css`. Mount the form outside any transformed page transition container so the fixed position is relative to the viewport. The example handles [safe areas](https://setup.despia.com/native-features/safe-areas) on the form. If a parent already handles them, apply those insets just once.

```css
.delivery {
  position: fixed;
  margin: 0;
  inset: 0 0 var(--keyboard-inset-height, 0px) 0;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  grid-template-rows: minmax(0, 1fr) auto;
  gap: 12px;
  padding-top: calc(16px + var(--safe-area-top, env(safe-area-inset-top, 0px)));
  padding-bottom: calc(16px + var(--safe-area-bottom, env(safe-area-inset-bottom, 0px)));
  padding-left: calc(16px + var(--safe-area-left, env(safe-area-inset-left, 0px)));
  padding-right: calc(16px + var(--safe-area-right, env(safe-area-inset-right, 0px)));
  background: white;
  color: #161617;
}
.delivery-fields {
  overflow-y: auto;
  scroll-padding-block: 16px;
}
.delivery label { display: block; margin-block: 16px; }
.delivery input, .delivery button {
  box-sizing: border-box;
  width: 100%;
  min-height: 48px;
  font-size: 16px;
}
.delivery input { display: block; margin-top: 6px; }
.delivery button {
  border: 0;
  border-radius: 12px;
  color: white;
  background: #4321ac;
}
```

The third value of `inset` sets the bottom edge. Only the first grid row scrolls. The button has its own row, so the address fields scroll while the button stays in view. If your app has a persistent header or tab bar, use the boundaries of your checkout area instead of covering the entire screen.

Type **12 Lake Road** and **4B**, then tap **Continue**. You should see **12 Lake Road, 4B**. Tap **Edit address** and both values should still be there. React’s [controlled input guide](https://react.dev/reference/react-dom/components/input) explains how each keystroke updates the value.

## Why is there still a gap above the Android keyboard?

Check the installed app while the keyboard is open and settled. Run this in the WebView console on your test build.

```javascript
const form = document.querySelector('.delivery')
console.table({
  overlay: navigator.virtualKeyboard?.overlaysContent,
  keyboard: navigator.virtualKeyboard?.boundingRect?.height,
  viewport: window.innerHeight,
  offset: getComputedStyle(form).bottom,
  formBottom: form.getBoundingClientRect().bottom
})
```

We ran this component in Chromium with simulated keyboard dimensions. Starting from 800 CSS pixels, we used a 300-pixel overlay in one run and reduced the viewport to 500 in the other. The button sits 16 pixels above the form’s bottom edge when the bottom safe area is zero.

| Mode | Available viewport height | CSS bottom offset | Form bottom |
| --- | --- | --- | --- |
| Resize | 500 | 0px | 500 |
| Overlay | 800 | 300px | 500 |

Our first run without a doctype placed the form’s bottom edge at **484**. Setting its margin to zero restored the missing 16 pixels. Use `<!doctype html>` on your page and check computed margins before adding a keyboard workaround.

If your viewport is already 500 and your form ends at 200, look for a second 300-pixel adjustment. If the viewport is 800 and the form still ends at 800, check whether the inset reaches the element. The current Android build supplies **CSS pixels**. Multiplying the value by `devicePixelRatio` will overcorrect on a high-density screen.

## Can I ask my coding agent to fix my existing checkout?

Paste this into the agent working on your React project. If you’ve connected the optional [Despia documentation MCP server](https://setup.despia.com/mcp-server), the agent can also check the current Android behavior there.

```text
Read https://setup.despia.com/native-features/prevent-autoscroll and
https://setup.despia.com/native-features/safe-areas first.
Use the Despia docs MCP if connected. Find our React checkout form, footer and Android keyboard handlers.
Show where we make room for the keyboard today. Keep resize if it works.
If our fixed screen needs overlay, select it before focus and use
--keyboard-inset-height once. Preserve safe areas and address validation.
Keep the browser and iPhone behavior intact. Test the last field, a
failed validation, returning from review and dismissing the keyboard.
Tell me which checks still need the installed Android app.
```

## Test the checkout before sending it to Google Play

Deploy the React change to the URL in Studio. Use the [Android build guide](https://setup.despia.com/deployment/google-android/automatic) to connect your developer account and install the release through **Internal testing** in Play Console. Check the version code so you know which build you’re testing.

Try the last field with the keyboard open, rotate the phone, then dismiss the keyboard. The button should return to the bottom each time. Submit with the required street field empty and make sure you can reach the validation message. If you support Android 10, run the resize case there too.

Once the checkout works, [follow the React guide to publish on Google Play and the App Store](https://blog.despia.com/turn-a-react-web-app-into-a-mobile-app). If you’re still working in the browser, [build your React Web App for Android with Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=android-webview-keyboard-overlap-react&utm_content=home_2) and start with the checkout your customers already use.