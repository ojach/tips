---
updated: 2026-12-05
---

A website works perfectly in Safari, but the moment you add it to an iPhone Home Screen, something changes. Perhaps it opens the wrong page, shows browser controls, or uses an unexpected icon even though the Android version works.

In 2026, iPhone Home Screen web apps are supported. **The useful question is not whether Safari supports PWAs at all, but which part of your implementation produces the unexpected result.** This guide is for developers debugging that difference.

## Check Safari and Home Screen launch separately

Opening a URL in a Safari tab is not the same as launching a Home Screen web app. Test both on a real iPhone. If the Add to Home Screen interface offers an option to open as a web app, check that setting too.

```js
const standalone = window.matchMedia('(display-mode: standalone)').matches
  || navigator.standalone === true;
console.log({ standalone, url: location.href });
```

This checks the current display context, not whether an app is installed somewhere on the device. A false result in an ordinary Safari tab is expected. If browser controls appear only after following a link, investigate navigation scope rather than assuming installation failed.

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡 An installation problem and a navigation problem are two different things.
</div>
</div>

## Check whether the Web App Manifest is loaded

The page must actually reference the intended manifest. For example:

```html
<link rel="manifest" href="/app/manifest.webmanifest">
```

For a directory-based app, a starting configuration could be:

```json
{
  "id": "/app/",
  "name": "My App",
  "short_name": "My App",
  "start_url": "/app/",
  "scope": "/app/",
  "display": "standalone",
  "icons": [{"src": "/icon.png", "sizes": "512x512", "type": "image/png"}]
}
```

Use HTTPS, check the manifest and image responses, and make sure the JSON is valid. For dynamically generated manifests, inspect the actual configuration on the page being added, not just the configuration on the site homepage.

## Why start_url may open the wrong page

If a product or profile page is added but the icon opens the homepage, inspect `start_url`. A value of `/` deliberately points to the origin root.

In PWA LAB and Petal development, the difference between the saved page and the launch destination became an important design issue. A page-based app needs a launch URL that represents the intended page.

A relative value such as `.` is not a universal current-page shortcut: in an ordinary external manifest it resolves relative to the manifest URL. Also check redirects and authentication flows before blaming the manifest.

## How scope affects browser UI

If the app launches correctly but browser-style controls appear after navigation, check whether the destination falls outside the manifest scope. For example, `/help/` is outside `/app/`.

A root scope is not automatically the best solution. When several apps share an origin, broadening the scope can affect the intended experience on Android too. See [my cross-platform scope experiment](https://tips.ojapp.app/en/pwa-scope-ios-android-google-ui-debug/) for the practical trade-off. Keep application identity and navigation scope conceptually separate.

## Why your custom Home Screen icon is ignored

An existing `apple-touch-icon` in the HTML can affect icon selection on iPhone. This matters especially when a shared header contains a fixed icon but the manifest is generated separately for each page.

Check both sources of icon information. Test a fresh Home Screen addition separately from an existing icon: replacing an image on the server does not guarantee an immediate update to an installed icon.

## Is a Service Worker actually required?

A Service Worker is useful for offline functionality and caching, but its absence alone does not explain why a Home Screen web app fails to launch in standalone mode.

If the app shows old content, distinguish HTTP caching, Service Worker caches and the server response. Service Workers have an update lifecycle; a newly installed worker may wait before taking control. Inspect registration, active and waiting workers, and the cache strategy.

For a display or launch problem, a minimal test on a separate URL without a Service Worker can help isolate the cause without disrupting the production app.

## How to test your PWA on a real iPhone

Separate installation, launch and navigation. Record the options shown during installation, inspect the URL and display mode immediately after launch, and follow links both inside and outside the intended scope. Then investigate icon and caching behavior independently.

For platform restrictions that cannot simply be fixed by changing a manifest, read [iOS PWA limitations and developer pitfalls](https://tips.ojapp.app/en/safari-pwa-limitations-2/). If you are trying to fix an existing app as a user rather than its developer, see [the symptom-based iPhone PWA troubleshooting guide](https://tips.ojapp.app/en/ios-pwa-not-working-fix/).

Treating every unexpected result as a Safari limitation makes it easy to miss configuration errors. Find the point where the actual behavior diverges from the intended behavior first.
