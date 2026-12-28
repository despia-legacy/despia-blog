---
title: "How to Open the Right File Picker in a WebView App"
seoTitle: "How to Open the Right File Picker in a WebView App"
seoDescription: "Fix the file picker in a WebView mobile app with Despia. Use HTML accept and capture to separate photos, PDFs and camera uploads on iOS and Android."
datePublished: 2026-12-26T19:23:18.508Z
cuid: cmy4t4m8t000008gudcqoazlm
slug: webview-mobile-app-file-picker-accept
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/72ff8fee-6790-471f-8304-e0a3f5b4a5bd.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/72ff8fee-6790-471f-8304-e0a3f5b4a5bd.png
tags: web-development, html, claude-code

---

If you asked Claude Code to add a photo upload to your mobile app and tapping the button opens Documents, look at the file input it generated. Adding a PDF to the list of accepted formats changes which picker Despia opens.

You can keep your existing upload endpoint. For standard inputs, [Despia reads the HTML attributes](https://setup.despia.com/native-features/file-picker) to choose the native picker. There’s no SDK call to add to the button.

Check the picker on each device when you [build and submit your WebView app with Despia](https://blog.despia.com/webview-apps-what-they-are-and-how-to-ship-one).

## Do you want one upload button or two?

For a single attachment field that accepts photos and PDFs, a document picker is expected. If customers need a short path to their photo library, give photos and documents separate controls.

```text
<label>Choose photos
  <input type="file" name="photos" accept="image/*" multiple>
</label>
<label>Attach a PDF
  <input type="file" name="document" accept="application/pdf">
</label>
```

Keep the field names your backend expects. If both controls feed the same upload component, confirm which input your change handler reads. A handler that always looks up the first file input can send the wrong file.

## How do I open the camera instead?

Use a separate input for taking a new picture. This requests the rear camera.

```text
<label>Take a photo
  <input type="file" name="camera" accept="image/*" capture="environment">
</label>
```

Check the rendered input in your browser’s Elements panel. UI libraries sometimes put the attributes on a surrounding button. The native runtime needs them on the file input itself.

In a Chromium test we compared the controls above with a fourth input accepting `image/*,.pdf`. The two photo controls advertised the same file type. Only the camera control had a capture attribute, and only the gallery control allowed multiple files. That verifies the markup. The picker itself needs a phone.

## See which files the customer actually selected

Before sending a file to your upload service, check the field name, file count and reported media type together. Wrap the three labeled inputs above in one `<form id="attachments">` element and place this preview after the closing form tag. The example lists local metadata. No files are uploaded.

```html
<p id="summary" role="status">Nothing selected</p>
<ul id="selection"></ul>
<button id="clear-files" type="button">Clear selection</button>
<script type="module">
  const form = document.querySelector('#attachments')
  const list = document.querySelector('#selection')
  const summary = document.querySelector('#summary')

  function renderFiles() {
    const rows = []
    list.replaceChildren()
    for (const input of form.querySelectorAll('input[type="file"]')) {
      for (const file of input.files) {
        rows.push({ field: input.name, name: file.name,
          type: file.type || 'Unknown type', bytes: file.size })
      }
    }
    for (const row of rows) {
      const item = document.createElement('li')
      item.textContent = [row.field, row.name, row.type, row.bytes + ' bytes'].join(' · ')
      list.append(item)
    }
    summary.textContent = rows.length + ' files selected'
  }
  form.addEventListener('change', renderFiles)
  document.querySelector('#clear-files').onclick = () => {
    form.reset()
    renderFiles()
  }
</script>
```

Keep this exercise in its own form. `form.reset()` resets all controls in that form, including unrelated text inputs if you reuse it inside a larger application.

Select two sample photos and then one PDF. The local `rows` array might look like this.

```json
[
  { "field": "photos", "name": "front.jpg", "type": "image/jpeg", "bytes": 32010 },
  { "field": "photos", "name": "back.jpg", "type": "image/jpeg", "bytes": 29940 },
  { "field": "document", "name": "guide.pdf", "type": "application/pdf", "bytes": 81300 }
]
```

`rows[2].field` tells you the PDF came from the document input. In a real upload, use `new FormData(form).getAll('photos')` to retrieve both photos. A single `get('photos')` would return only the first entry. If you inspect an empty form, filter out empty placeholder file entries before counting uploads.

The file type may be blank and is supplied by the client. Your server must enforce permitted formats and size limits. Don’t send filenames to analytics. They can contain personal information even when the file itself was never uploaded.

## What should you test before release?

[Build the mobile app in Despia](https://despia.com/) and try selecting two photos, cancelling the camera, then choosing a PDF. Confirm cancellation leaves the form usable. Verify the received files on the server too. The [file input](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/file) helps people choose a format, while your backend decides which uploads to accept.

If every field opens the same chooser, search the project for `native_overwrite=true`. Despia’s picker override can persist across page navigation until the app relaunches. Check why the override was added before changing it.

## Check the picker in your own mobile app

Open your deployed form in a [Despia test build](https://despia.com/). Choose a photo in the first field, then cancel the document picker. Confirm your first selection survives. Submit a test file with the wrong content for its extension and check the server rejects it without clearing the rest of the form. The picker controls what a customer sees. The upload endpoint decides what you accept.
