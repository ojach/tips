---
updated: 2026-12-04
---

A PWA works perfectly on Android. Then you add it to an iPhone and discover a different icon, unexpected browser controls, and an install button that does nothing.

The core PWA features are practical on iOS in 2026, but an implementation designed for Android Chrome does not automatically deliver the same experience on iPhone.

Rather than listing every supported feature, this article focuses on seven iOS PWA limitations that affect development decisions, and what you can do about them. For a broader overview, see the [complete guide to PWAs on iPhone](https://tips.ojapp.app/en/pwa-ios-2026-complete-guide/).

## 1. You cannot reuse Android's install prompt on Safari

Chrome on Android can expose the `beforeinstallprompt` event when the relevant conditions are met. Developers can use it to build a custom installation button. Safari on iPhone does not provide this mechanism.

If your button does nothing, the manifest is not necessarily broken. Waiting for an event that the browser does not implement will never produce an installation prompt.

A practical approach is to offer the browser-driven installation flow only when the event is available. Otherwise, provide instructions for adding the page to the Home Screen. The absence of the event does not, by itself, prove that the app is already installed.

On iPhone, the user needs to initiate the addition through the browser's interface, such as the Share menu. This is as much an onboarding difference as a technical limitation.

## 2. Fullscreen does not behave like Android fullscreen

It is tempting to assume that this manifest setting gives you the same screen layout on every device:

```json
{
  "display": "fullscreen"
}
```

On iPhone, designing around Android-style fullscreen behavior can cause layout problems. You also need to account for system UI and the device's safe areas.

For a tool with controls fixed to the top or bottom of the screen, design around `standalone` and use `env(safe-area-inset-top)` or `env(safe-area-inset-bottom)` where appropriate. Accounting for safe areas is not the same as hiding operating system UI.

Similarly, do not assume that manifest orientation settings or the Screen Orientation API will always lock the screen. A layout that remains usable in both orientations is a more reliable starting point.

## 3. Leaving the manifest scope can expose browser controls

Imagine that your tool lives under `/app/`, but its settings page lives under `/settings/`.

```json
{
  "start_url": "/app/",
  "scope": "/app/",
  "display": "standalone"
}
```

The settings page is outside the scope. On iPhone, navigating outside that boundary can expose browser-style navigation controls.

If settings belong to the same app, one solution is to move them to `/app/settings/`. A broader scope may make sense for a site-wide app, but it can also affect installation behavior on Android when multiple apps share a domain.

In PWA LAB, we encountered exactly this kind of cross-platform trade-off when adjusting scope to remove the iPhone's mini UI. See the [iOS and Android scope experiment](https://tips.ojapp.app/en/pwa-scope-ios-android-google-ui-debug/) for the details.

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡 A fix for iPhone is not necessarily a fix for Android!
</div>
</div>

## 4. The manifest icon is not always the icon iOS chooses

You might generate a different manifest icon for each page, only to find that every Home Screen entry on iPhone uses the same image.

Check whether the HTML still contains a shared icon declaration:

```html
<link rel="apple-touch-icon" href="/common-icon.png">
```

On iOS, `apple-touch-icon` can influence icon selection. Updating the manifest alone may leave the shared HTML icon in use.

For page-specific icons, keep the manifest and HTML icon settings consistent and test the actual installation result. Do not assume Android's `maskable` icon handling will produce identical shapes or behavior on iPhone either.

## 5. Web Push requires a Home Screen app and user interaction

Web Push is supported on iPhone, but a regular Safari visitor cannot necessarily follow the same notification registration flow as a visitor using Android Chrome.

Home Screen web apps on iOS 16.4 and later can request notification permission in response to a user interaction.

For a service that relies on notifications, design three distinct steps: adding the app to the Home Screen, launching it from there, and enabling notifications. Keep the core service usable even if the user declines notification permission. Otherwise, users may get stuck halfway through onboarding.

## 6. Offline storage is not permanent storage

Service Workers, Cache Storage, and IndexedDB can help a web app function without a connection. However, the web app does not control every aspect of device storage management or user-initiated data deletion.

Consider a work checklist that stores completed entries only on the device. What happens if that data disappears?

Separate replaceable assets, such as cached images and HTML, from valuable user-generated data. Provide server synchronization or an export option for important records. The app should also be able to recover from an empty storage state.

## 7. JavaScript is not guaranteed to keep running in the background

A countdown timer is easy to implement by subtracting one second on every `setInterval()` callback. But JavaScript execution may be throttled or suspended when the user returns to the Home Screen or locks the device.

For a countdown, store the target end time rather than relying on the number of callbacks that have executed:

```javascript
const endAt = Date.now() + 5 * 60 * 1000;
const remaining = () => Math.max(0, Math.ceil((endAt - Date.now()) / 1000));
```

When the user returns, calculate the remaining time from the current clock. This restores the correct display even if execution was interrupted. It does not guarantee that an alarm will fire while the app is in the background.

Screen Wake Lock is intended to keep the screen awake, not to guarantee background execution. Likewise, a Service Worker should not be treated as an always-running process.

## Some iOS PWA limitations can be designed around. Others cannot.

Icon selection and scope problems can sometimes be resolved through configuration or URL structure. Other restrictions, such as the missing browser-driven install prompt and continuous background execution, cannot simply be removed by changing the manifest.

Understanding that distinction saves you from repeatedly rewriting a manifest to solve a problem it cannot solve.

When developing for iPhone, do not stop testing once the site works in Safari. Add it to the Home Screen, launch it, navigate between pages, test notifications where relevant, and check what happens when the app resumes.

The point of understanding iOS PWA limitations is not to give up on PWAs. It is to design an experience that the web can actually deliver.
