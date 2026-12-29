---
title: "Lovable Restaurant Apps With One Menu for Web and Mobile"
seoTitle: "Lovable Restaurant Apps With One Menu for Web and Mobile"
seoDescription: "Build a Lovable restaurant app with one menu for web, iOS and Android. Compare Expo and Despia using a real modifier change and a checkout test."
datePublished: 2026-12-28T16:00:00.000Z
cuid: cmy7gqzsz000008l5bjbwgxu9
slug: lovable-restaurant-app-one-menu-web-mobile
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c24d5292-1295-46a1-8892-30bae974b175.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/c24d5292-1295-46a1-8892-30bae974b175.png
tags: react, mobile-development, lovable

---

If you already built your restaurant’s ordering website in Lovable, do you need to build the menu again for iPhone and Android? With [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=lovable-restaurant-app-one-menu-web-mobile&utm_content=home_1) you can use the same ordering page for all three.

The easiest way to decide whether that matters is to look at your last menu change.

To put that menu on customers’ phones, [publish your Lovable app to the App Store and Google Play](https://blog.despia.com/turn-a-lovable-web-app-into-a-mobile-app) with Despia.

## Changing a price and changing a menu are different jobs

If a coffee goes from $3 to $4, a shared database can handle that. [Lovable’s mobile apps](https://docs.lovable.dev/features/mobile-apps) use Expo and React Native for both phones and can share the website’s backend. It would be unfair to count a price change as two app releases.

Now imagine that every lunch special needs **exactly two different sides**. You need a selection counter, a disabled Add button and a message explaining what’s missing. That’s interface work. With a separate React Native screen, check both implementations. With Despia you can change the existing web component.

## Give the menu one source of truth

Start in the Lovable web project. Create `lunch.json` alongside your React component. This is a test menu you can use without connecting to a restaurant database. Replace it with the response from your menu service when you integrate the component.

```json
{
  "id": "lunch-14",
  "name": "Lunch special",
  "required": 2,
  "sides": [
    { "id": "rice", "label": "Rice", "available": true },
    { "id": "salad", "label": "Garden salad", "available": true },
    { "id": "beans", "label": "Black beans", "available": true }
  ]
}
```

`offer.required` gives you the number to display in the counter. `offer.sides[1].label` is “Garden salad” in this file, but the restaurant can change the sort order. Store `salad` in the cart so it still points to the same choice after a reorder.

## Render a menu the customer can actually use

Save this as `LunchPicker.jsx`. A checkbox is a good fit here because customers can select more than one side. At two selections, the remaining option becomes disabled. The selected checkboxes stay active so the customer can change their mind.

```jsx
import { useState } from 'react'
import offer from './lunch.json'

export default function LunchPicker() {
  const [sides, setSides] = useState(offer.sides)
  const [selected, setSelected] = useState([])
  const [cart, setCart] = useState(null)
  const [notice, setNotice] = useState('')
  const valid = selected.length === offer.required &&
    new Set(selected).size === offer.required &&
    selected.every(id => sides.some(s => s.id === id && s.available))

  return (
    <section style={{ maxWidth: 420, padding: 16 }}>
      <h2>{offer.name}</h2>
      <fieldset>
        <legend>Choose {offer.required} different sides</legend>
        {sides.map(side => {
          const checked = selected.includes(side.id)
          return (
            <label key={side.id} style={{ display: 'block', padding: 14 }}>
              <input type="checkbox" checked={checked}
                disabled={!side.available ||
                  (!checked && selected.length >= offer.required)}
                onChange={() => {
                  setSelected(checked
                    ? selected.filter(id => id !== side.id)
                    : [...selected, side.id])
                  setCart(null)
                  setNotice('')
                }} />
              {side.label}{side.available ? '' : ' — Sold out'}
            </label>
          )
        })}
      </fieldset>
      <p role="status">
        {selected.length} of {offer.required} selected. {notice}
      </p>
      <button type="button" disabled={!valid || Boolean(cart)}
        onClick={() => {
          setCart({ itemId: offer.id, sideIds: selected })
          setNotice('Added to the demo cart.')
        }}>Add to cart</button>
      {cart && <pre>{JSON.stringify(cart, null, 2)}</pre>}
      <hr />
      <button type="button" disabled={!selected.includes('salad')}
        onClick={() => {
          setSides(sides.map(s => s.id === 'salad'
            ? { ...s, available: false } : s))
          setSelected(selected.filter(id => id !== 'salad'))
          setCart(null)
          setNotice('Garden salad sold out. Choose another side.')
        }}>Simulate salad selling out</button>
    </section>
  )
}
```

Import `LunchPicker` into your menu page and render `<LunchPicker />` where you want the offer to appear. If the page is in the same folder, the import is `import LunchPicker from './LunchPicker'`. This demo keeps one cart item in memory. A reload resets it. No order is transmitted.

## Check the cart before wiring up checkout

Select Rice and Garden salad. **2 of 2 selected** should appear. Black beans should be disabled. Tap **Add to cart**. The preview below the button should show this object.

```json
{
  "itemId": "lunch-14",
  "sideIds": ["rice", "salad"]
}
```

Press **Simulate salad selling out**. The cart preview disappears, Rice stays checked and the counter returns to **1 of 2**. Choose Black beans and add the item again. The second ID should now be `beans`.

The demo button stands in for an availability change. In production, your order service needs to look up the item, verify the number of distinct IDs, check that each one is still available for that offer and calculate the price. Do that when the order is accepted even if your page already checked it.

One possible application response for an availability conflict is HTTP 409 with this body. This is a contract you can implement with your backend.

```json
{
  "code": "SIDE_UNAVAILABLE",
  "unavailableIds": ["salad"]
}
```

In the branch handling that response, read `const problem = await response.json()`. After validating the code and array, keep the other selections with `setSelected(ids => ids.filter(id => !problem.unavailableIds.includes(id)))`. Refresh the menu, invalidate the affected cart item and explain the required change. Keep the order unsubmitted until the customer confirms the replacement. Remove the simulation controls from the customer screen.

## Run the sold-out test

Connect the published menu URL to Despia and install a test build. Put rice and salad in the cart on a phone. Mark salad unavailable from the restaurant dashboard. Submit the old cart.

The restaurant should receive no order until the customer picks another side. Keep rice selected and identify which side needs replacing. Repeat in a browser.

Once the kitchen marks an order ready, [send a native push notification from your Lovable app](https://blog.despia.com/lovable-push-notifications-with-onesignal-native). Have the customer [open the order through a deep link](https://blog.despia.com/lovable-deep-links) and verify the total still matches the receipt.

If you want a distinct phone ordering experience, Lovable’s native screens may justify the extra interface work. If the point is to keep the QR menu and app identical, [Despia’s hosted update workflow](https://setup.despia.com/editor/publishing-an-update) lets you maintain that rule in one place. Native build settings still have their own release cycle.