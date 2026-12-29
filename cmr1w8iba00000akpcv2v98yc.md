---
title: "Google Play Debug Symbols Warning for Android App Bundles"
seoTitle: "Google Play Debug Symbols Warning for Android App Bundles"
seoDescription: "Google Play warns about missing native debug symbols in your Android App Bundle. Learn what you can diagnose, which build files to request and when to act."
datePublished: 2026-07-01T09:49:04.067Z
cuid: cmr1w8iba00000akpcv2v98yc
slug: app-bundle-debug-symbols-warning-safe-to-ignore
cover: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/10706bbf-53f3-44b1-86f8-90ab82cd59f3.png
ogImage: https://cdn.hashnode.com/uploads/gql/67f0239ff4f5a0b7b4a852c4/10706bbf-53f3-44b1-86f8-90ab82cd59f3.png
tags: android, googleplay

---

When Google Play says your Android App Bundle contains native code without debug symbols, check the release screen for separate blocking errors. The missing-symbols warning tells you something specific about the crash reports you’ll get. Here’s how to decide what to do with a bundle you built through [Despia](https://despia.com/?utm_source=despia_blog&utm_medium=referral&utm_campaign=app-bundle-debug-symbols-warning-safe-to-ignore&utm_content=home_1).

## What do you lose without the symbols?

Suppose a customer taps **Scan** and the app closes. A crash report might show a library name and an address. With the matching symbols, Play can often show which native function was running. That distinction matters if several libraries are active while the camera is open.

| What you see | What to collect |
| --- | --- |
| A native crash with addresses in a .so library | Library name, affected version code, device architecture and matching native symbols |
| Obfuscated Java or Kotlin frames | The mapping file for that build if code shrinking was enabled |
| A web screen that fails while the app stays open | The failing request, web release and JavaScript error, with personal data removed |

A JavaScript source map won’t resolve a native address. Uploading the wrong symbols can waste the time you need to reproduce the crash.

## What should I do with a Despia build?

1. Match the package and version code in Play Console with the [Android build you uploaded](https://setup.despia.com/deployment/google-android/automatic). Write them down before creating another bundle.
2. In App Bundle Explorer, select that version. Check which files are already available for it. If you need symbols for a managed build, ask Despia support whether matching files exist for that version and library. Include the version code and a redacted crash reference. Keep signing credentials private.
3. Open Android vitals. Check whether a crash cluster affects that release, then repeat the affected action on the same device family if possible. An unresolved crash during sign-in warrants investigation even when the console lets you proceed.

## What if I build the Android project myself?

For a project that compiles native libraries with a compatible Android Gradle plugin, [Android documents two symbol levels](https://developer.android.com/build/include-native-symbols). In a Groovy module build file, merge this setting into the existing release configuration.

```gradle
android {
    buildTypes {
        release {
            // bundle native debug symbols so Play can symbolicate crashes
            ndk { debugSymbolLevel 'SYMBOL_TABLE' }
        }
    }
}
```

`SYMBOL_TABLE` can provide function names. Use `FULL` when you also need source files and line numbers and that information is available. A dependency may already have stripped its debug information. Changing Gradle settings cannot recreate missing data from that library.

After the next build, check the new version’s files separately. Keep each set associated with the exact artifact that produced it. Before rolling out, test the affected action on an installed release and check the console for any outstanding errors.

For a separate upload error about a reused number, [check the Google Play version code](https://blog.despia.com/google-play-version-code-already-used-the-fix) on the next bundle.