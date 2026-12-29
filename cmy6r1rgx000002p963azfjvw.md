---
title: "App Store Review for Apps Sharing Personal Data With AI"
seoTitle: "App Store Review for Apps Sharing Personal Data With AI"
seoDescription: "Build a working consent preview for an iOS AI app, inspect the exact JSON payload and test that canceling sends no personal data to the AI provider."
datePublished: 2026-12-28T04:00:38.444Z
cuid: cmy6r1rgx000002p963azfjvw
slug: what-does-apple-require-before-your-app-shares-data-with-ai
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/09f8213f-8f72-4b3a-a9c1-4632c5efca80.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/09f8213f-8f72-4b3a-a9c1-4632c5efca80.png

---

If you're turning a web app into an iPhone app and a button sends personal data to a third-party AI service, the important moment comes **before the request leaves your app**. Apple requires clear disclosure of where that data goes and explicit permission before sharing it. A link to a privacy policy doesn't give someone a choice at the point of use.

In a [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=what-does-apple-require-before-your-app-shares-data-with-ai&utm_content=home_1) mobile app you can add that decision to the web screen where someone taps Generate. Put the check before the upload, including file previews or background requests that might already send the same data.

Here's how to build and test that choice for a writing assistant. The same test works for a résumé editor, a support inbox or a meeting summary tool. Start with [App Review Guidelines 5.1.1 and 5.1.2(i)](https://developer.apple.com/app-store/review/guidelines/). Other rules can apply depending on your audience, data and features.

When the consent flow is ready, follow the Apple submission steps in the [Despia guide to publishing a web app on both stores](https://blog.despia.com/convert-your-web-app-to-ios-and-android-apps).

## What exactly does your AI button send?

Trace one tap through your backend to the model provider. A screen might say “Rewrite this sentence” while the server includes the entire document, account profile and previous conversation. Ask whoever owns the server to show you the outgoing field names using synthetic data. Check analytics and crash logs too.

For this example, the intended outgoing data is one selected paragraph. The AI service doesn't need the user's address book, account email or other notes. Remove those fields from the server request before writing your disclosure.

## Build a preview that doesn't upload the draft

Save this as `preview.html` and open it locally. The provider is fictional. The sample lets you exercise both choices without an account or a network request. Use made-up text.

```html
<label for="note">Paragraph to rewrite</label>
<textarea id="note">Please move our call to Friday.</textarea>
<button id="review">Review what will be shared</button>
<dialog id="consent" aria-labelledby="heading">
  <h2 id="heading">Share this paragraph with Example AI?</h2>
  <p>Example AI will receive the text below to suggest a rewrite.</p>
  <pre id="preview"></pre>
  <button id="cancel">Keep editing</button>
  <button id="allow">Share this paragraph once</button>
</dialog>
<p id="status" role="status"></p>
<script type="module">
const note = document.querySelector('#note')
const modal = document.querySelector('#consent')
const preview = document.querySelector('#preview')
const status = document.querySelector('#status')
let selected = ''
document.querySelector('#review').onclick = () => {
  selected = note.value.trim()
  if (!selected) {
    status.textContent = 'Enter a paragraph first.'
    return
  }
  preview.textContent = selected
  modal.showModal()
}
document.querySelector('#cancel').onclick = () => modal.close()
modal.onclose = () => {
  selected = ''
  preview.textContent = ''
}
document.querySelector('#allow').onclick = () => {
  const payload = { text: selected }
  status.textContent = 'Demo only. Prepared ' + payload.text.length + ' characters.'
  modal.close()
}
</script>
```

The value displayed in `preview.textContent` and the value assigned to `payload.text` come from the same snapshot. If someone cancels, edits and reopens the dialog, they see the new paragraph. Rendering through `textContent` also keeps a pasted HTML fragment from becoming markup.

## Where does the real API call go?

Replace the demo status line in the affirmative handler with your authenticated application request. Make the handler asynchronous if you use `await`. Disable duplicate taps, handle failures and keep provider credentials on the server. The body your endpoint receives for the initial example should look like this.

```json
{"text":"Please move our call to Friday."}
```

Allowlist fields on the server. Verify the actual provider, use, retention and any onward sharing against your agreements and settings. Name the real recipient in the UI. Keep your privacy policy and App Store privacy disclosures consistent. This example uses permission for a single action. It doesn't implement persistent consent or authorize background uploads.

## What should you show App Review?

Use a synthetic phrase you can recognize in a test environment. Start a fresh session in the [Despia iOS app](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=what-does-apple-require-before-your-app-shares-data-with-ai&utm_content=home_2) built from your web project. Open the editor, type the phrase and cancel. Verify zero AI requests at both the app endpoint and the provider boundary. Check that the draft remains editable. Now approve once and verify one request with the exact displayed text. Simulate a timeout and make sure reopening the screen doesn't silently send it again.

Give the reviewer the navigation path and both choices. If your [hosted app changes after a release](https://setup.despia.com/best-practices/updates/overview), repeat this test when you change providers or expand what goes into the prompt. A server change can make yesterday's disclosure inaccurate without changing a single iOS screen.

If users can share generated content with one another, [walk through reporting and blocking](https://blog.despia.com/ai-app-store-review-report-block-community-feed) with two test accounts. Check what the second person can still see after a block.

When a prompt includes personal information, [check the consent flow for AI apps](https://blog.despia.com/apple-app-store-guidelines-2025-how-to-make-your-ai-app-compliant-and-better) at the point where the information leaves the screen.