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

## What should you test before release?

[Build the mobile app in Despia](https://despia.com/) and try selecting two photos, cancelling the camera, then choosing a PDF. Confirm cancellation leaves the form usable. Verify the received files on the server too. The [file input](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/file) helps people choose a format, while your backend decides which uploads to accept.

If every field opens the same chooser, search the project for `native_overwrite=true`. Despia’s picker override can persist across page navigation until the app relaunches. Check why the override was added before changing it.
