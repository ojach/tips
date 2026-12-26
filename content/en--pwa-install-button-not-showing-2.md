---
updated: 2026-12-27
---

## Conclusion: a missing install button does not always mean you cannot install the PWA

If Chrome does not show a PWA install button, first open the browser menu and check whether installation is available there. The address bar install icon, a custom install button, and installation through the browser menu do not necessarily follow the same rules.

If you are developing the website, open Chrome DevTools and inspect **Application → Manifest**. Check whether the manifest loads, whether its icons are valid, and whether the Installability section reports any errors. An icon can display normally on a web page and still fail Chrome's installability checks.

## A problem I ran into more than once

While testing PWA behavior myself, I often hit the same confusing situation: the manifest was there, the page worked, but the browser still would not offer installation.

That is what makes this problem annoying. From the outside, the site may look perfectly fine.

A working HTML page does not guarantee that Chrome will promote installation. The browser evaluates its own installability criteria, and a missing or unsuitable icon can prevent the install prompt even when the page itself works normally.

## Cause 1: manifest.json is not being loaded correctly

For a PWA, the Web App Manifest is one of the most important files.

It defines the app name, icon, display mode, start URL, and other app-like settings.

For example, your PWA may fail to be recognized properly if any of these are missing or incorrect:

- Both `name` and `short_name` are missing
- `start_url` is missing
- `display` is still set to `browser`
- Required icon sizes are missing
- The link to `manifest.json` is wrong

Icons are especially easy to overlook. The site may look normal in the browser, but the PWA install check may still fail if no suitable icon is available.

### Check the actual icon dimensions, not just the manifest

Chrome's published guidance recommends providing 192 × 192 and 512 × 512 pixel icons for install promotion.

For example:

```json
{
  "icons": [
    {
      "src": "/icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "/icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any"
    }
  ]
}
```

The `sizes` property describes the actual image dimensions. It does not resize the image. A file declared as 512 × 512 that is actually 64 × 64 may be unsuitable for installation. A mismatch does not always cause installation to fail, but it is worth checking the original file rather than trusting its filename or manifest entry.

### JPG and JPEG icons can prevent Chrome from offering installation

An image that displays correctly in an HTML page is not necessarily a suitable PWA icon.

Chromium's installability icon selection uses a restricted set of image types:

| Image format | Accepted by the restricted icon-type check |
|---|---|
| PNG | Yes |
| WebP | Yes |
| SVG | Yes |
| JPG / JPEG | No |
| GIF | No |

If your manifest contains only JPEG icons, try replacing them with actual PNG images of the appropriate dimensions. Changing a file extension without converting the image is not the same thing.

Check that the manifest's `type` matches the real format (for example, `image/png` or `image/webp`). Chromium uses the declared type when available and otherwise checks the URL's extension.

This restriction concerns Chrome's PWA installability check, not every possible way of adding a website to the Home Screen. Other browser versions and installation paths may behave differently. PNG is a practical fallback when troubleshooting compatibility.

Source: [Chromium manifest icon selector](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/common/manifest/manifest_icon_selector.cc) and [installability evaluator](https://chromium.googlesource.com/chromium/src/+/main/components/webapps/browser/installable/installable_evaluator.cc).

### Check whether the icon is actually accessible

Open each icon URL directly and inspect the Network panel in DevTools.

- Make sure the image URL returns the actual image, rather than a 404 page or an HTML fallback.
- Check that the server returns an appropriate image Content-Type.
- Remember that relative icon URLs are resolved against the manifest URL.
- Provide a regular icon with `purpose: "any"` (or omit the purpose). A manifest containing only maskable icons may fail Chromium's regular icon check.

If you want to provide a separate maskable icon, keep the regular icon as well.

## Cause 2: the site is not served over HTTPS

PWAs generally need to run in a secure HTTPS environment.

If something works during local development but fails in production, it is worth checking the actual URL and hosting setup.

Services like GitHub Pages, Cloudflare Pages, and Cloudflare Workers usually provide HTTPS by default. Still, right after setting up a custom domain, there can sometimes be temporary instability.

## Cause 3: iPhone handles installation differently

On Android Chrome, when the conditions are met, the browser may show an install prompt or install button.

On iPhone Safari, the flow is different. Instead of a clear install button, users usually add the site from the Share menu using “Add to Home Screen.”

So even with the same PWA, Android and iPhone can look very different.

If you expect iPhone Safari to behave exactly like Android Chrome, it is easy to think the PWA is not working.

## Cause 4: Chrome is not currently offering an install prompt

There are several different installation paths:

- **Browser install promotion:** Chrome can display an install icon or other installation UI when its conditions are met.
- **Custom install button:** A website can use the `beforeinstallprompt` event where supported. If the page never receives that event, a button that depends on it may remain hidden.
- **Manual installation:** Depending on the browser and platform, installation can still be available through the browser menu even without install promotion.

Chrome also considers whether the app is already installed and whether the user has interacted with the page. Check those conditions before assuming your manifest is broken.

A Service Worker is useful for offline features and caching, but it is not a universal installation requirement. Current Chrome install promotion criteria do not list a Service Worker as a required condition. If your app can be installed but does not work offline, investigate that separately.

See [Chrome's installability criteria](https://web.dev/articles/install-criteria).

## How to find the actual cause in Chrome DevTools

1. Open the affected page in desktop Chrome.
2. Open DevTools and select **Application → Manifest**.
3. Verify the manifest URL, parsed fields and icon previews.
4. If an **Installability** section appears, read the reported errors.
5. Check the Network panel for failed manifest or icon requests, and verify the actual image dimensions and MIME types.

See [Debug Progressive Web Apps](https://developer.chrome.com/docs/devtools/progressive-web-apps) for details.

## Things to check first

- Is installation available in the browser menu?
- Is the app already installed?
- Is the manifest being loaded and parsed correctly?
- Is at least one of `name` and `short_name` set, and are `start_url` and `display` suitable?
- Are the icons accessible, correctly declared, and in a supported format?
- Do the declared icon sizes match the actual images?
- Is a regular icon available, rather than only a maskable icon?
- Is the site served over HTTPS (or a trusted local development origin)?
- If you use a custom install button, is the installation event being received?
- On iPhone, are you using the Share menu and Add to Home Screen?

## What I learned from testing

PWA code can look simple when you only read the examples.

But in real testing, behavior can change a lot depending on the browser, OS, cache state, and device.

Safari in particular can be tricky. Updates may not appear immediately, and home screen icons can stay stuck with old cached versions.

That is why PWA development is not just “write the code and done.” Real-device testing matters a lot.

## Related articles

If you want to start from the basics, read [What Is a PWA? A Simple Explanation of How Websites Become App-Like on Smartphones](https://tips.ojapp.app/what-is-pwa/).

If you want to check the actual setup flow, [How to Build a PWA: manifest.json, Service Worker, and Home Screen Support](https://tips.ojapp.app/how-to-pwa/) is also useful.

If you are mainly concerned about iPhone behavior, [Safari PWA Limitations: What Works and What Does Not](https://tips.ojapp.app/safari-pwa-limitations/) is closely related.

## Summary

When the PWA install button does not appear, first distinguish a missing install prompt from an inability to install. If Chrome does not recognize the manifest, inspect its icon formats, real dimensions, purpose and network responses in DevTools. A missing Service Worker alone is not a reason to assume installation is impossible.

Especially on iPhone, expecting the same install prompt as Android can lead to confusion.

PWAs are useful, but browser differences are still real. In the end, checking on an actual device is the most reliable way to know what is really happening.
