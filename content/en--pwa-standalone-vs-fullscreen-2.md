---
updated: 2027-01-02
---

The Web App Manifest provides four standard display modes for PWAs: `standalone`, `fullscreen`, `minimal-ui`, and `browser`.

For most PWAs, I recommend starting with `standalone`. It removes the normal browser interface and provides an app-like experience without requiring the entire screen.

However, choosing a display mode is not as simple as deciding how much browser UI you want to remove.

When I tested these settings on real iPhone and Android devices in PWA LAB, I found that the same Manifest configuration could produce noticeably different results depending on the platform.

## What are PWA display modes?

The `display` property in a Web App Manifest controls how the browser presents a web app when it is launched as an installed application.

For example:

```json
{
  "name": "My Web App",
  "start_url": ".",
  "display": "standalone"
}
```

This configuration requests an app-like window without the normal browser interface.

There are four standard values available.

| Display mode | Intended behavior |
| --- | --- |
| `browser` | Normal browser interface |
| `minimal-ui` | Limited browser navigation controls |
| `standalone` | Independent, app-like presentation |
| `fullscreen` | Full-screen presentation without browser UI |

These values describe the intended presentation of a web app. They do not guarantee that every browser and operating system will display exactly the same interface.

## browser: Keep the normal browser interface

```json
{
  "display": "browser"
}
```

The `browser` mode presents the web app using the normal browser interface.

Users retain familiar browser controls, such as the address bar and navigation buttons.

It is also the default display mode when no valid `display` value is specified.

This mode makes sense when the website benefits from the normal browsing experience rather than an independent app window.

## minimal-ui: Keep essential navigation controls

```json
{
  "display": "minimal-ui"
}
```

The `minimal-ui` mode requests an app-like presentation while retaining a limited set of browser controls.

Depending on the browser, these may include back, forward, or reload controls.

It sits somewhere between `browser` and `standalone`.

However, the actual controls are determined by the browser. Developers cannot use this setting to specify exactly which buttons should appear.

## standalone: The practical default for most PWAs

```json
{
  "display": "standalone"
}
```

The `standalone` mode presents the web app in an independent, app-like window without the normal browser navigation interface.

The operating system may still display elements such as the status bar or system navigation controls.

This is the display mode I normally use when developing PWAs.

It works well for:

- Blogs and articles
- Ecommerce websites
- Dashboards
- Profile pages
- Booking services
- General-purpose web tools

For OJapp's 1P1A (One Page. One App.) approach, the main purpose of installing a web page is to make it easier to return to that specific page.

There is usually no reason to remove every part of the surrounding system UI.

## fullscreen: Use the entire screen

```json
{
  "display": "fullscreen"
}
```

The `fullscreen` mode requests a presentation that uses the entire screen without browser UI.

It is particularly useful when additional screen space directly improves the experience.

Examples include games, timers, presentation tools, digital signage, and immersive media interfaces.

However, fullscreen is not automatically a better choice simply because it looks more like a native app.

The interface itself should benefit from the additional screen space.

Also, the Manifest's `fullscreen` display mode is separate from the JavaScript Fullscreen API. Setting `display: fullscreen` does not automatically place a document into a Fullscreen API session.

## PWA display modes on iPhone and Android

This is where the Manifest specification and actual device behavior become particularly interesting.

In PWA LAB, I tested all four display modes on real devices:

- `browser`
- `minimal-ui`
- `standalone`
- `fullscreen`

The most noticeable difference in my testing was between `standalone` and `fullscreen` on Android.

### Android: standalone vs fullscreen

With `standalone`, the normal browser address bar disappeared and the web app felt separate from a browser tab.

However, some surrounding UI remained visible in my test environment.

Switching to `fullscreen` removed more of that UI and provided a noticeably more immersive presentation.

For applications that need as much screen space as possible, this difference can be useful.

### iPhone: standalone and fullscreen looked almost identical

The iPhone result was more interesting.

I repeatedly changed the Manifest between `standalone` and `fullscreen`, added the web app to the Home Screen, and launched it again.

In my test environment, I saw very little visual difference between the two modes.

Both appeared as Home Screen web apps with a similar presentation.

This means that a display setting that produces a clear visual difference on Android may not produce the same result on iPhone.

I documented this behavior in more detail here:

[Is display: fullscreen Practical for PWAs? Comparing iPhone and Android Behavior](https://tips.ojapp.app/en/pwa-display-fullscreen-iphone-android-2/)

## PWA display modes comparison

The following table separates the intended behavior of each display mode from the observations made during my device testing.

| Display mode | Intended presentation | Typical use |
| --- | --- | --- |
| `browser` | Normal browser UI | General browsing |
| `minimal-ui` | Limited browser controls | Navigation-focused web apps |
| `standalone` | Independent app-like window | Most installed PWAs |
| `fullscreen` | Maximum screen space | Games and immersive tools |

The difference between standalone and fullscreen in my actual device tests was as follows:

| Comparison | standalone | fullscreen |
| --- | --- | --- |
| Android | App-like presentation with some surrounding UI remaining | More surrounding UI removed |
| iPhone | Home Screen web app presentation | Very little visual difference |
| Typical use | General-purpose PWAs | Interfaces requiring maximum screen space |

The first table describes the intended behavior defined by the display modes. The second describes observations from my test environment.

Actual results may vary depending on the device, browser, and operating system version.

## What happens when a display mode is not supported?

The Web App Manifest defines a fallback order for display modes.

```text
fullscreen
    ↓
standalone
    ↓
minimal-ui
    ↓
browser
```

If the browser does not support the requested display mode, it can fall back to the next supported mode in this sequence.

For example, a Manifest requesting `fullscreen` may result in `standalone` if fullscreen presentation is not supported.

This is one reason why the value written in `manifest.json` should not be treated as proof of the display mode actually being used.

The Manifest also supports a separate property called `display_override`, which allows developers to request a custom preference order for supported display modes.

For the standard display mode definitions and fallback behavior, see the [Web App Manifest specification](https://www.w3.org/TR/appmanifest/#display-member).

## How to detect the current PWA display mode

Instead of relying only on the Manifest configuration, you can check the current display mode using JavaScript.

```js
function getDisplayMode() {
  const modes = [
    'fullscreen',
    'standalone',
    'minimal-ui',
    'browser'
  ];

  return modes.find(mode =>
    window.matchMedia(`(display-mode: ${mode})`).matches
  ) || 'unknown';
}

console.log(getDisplayMode());
```

This checks the display mode reported by the browser rather than simply reading the value requested in the Manifest.

You can also use the `display-mode` media feature directly in CSS.

```css
@media (display-mode: standalone) {
  .install-button {
    display: none;
  }
}

@media (display-mode: fullscreen) {
  .app-header {
    display: none;
  }
}
```

This can be useful when adapting navigation, hiding installation prompts, or adjusting an interface for different presentation modes.

However, the `display-mode` media feature describes the current presentation mode. It is not, by itself, proof that the user launched the app from the Home Screen.

For more practical runtime checks, see:

[How to Check PWA Status: Mode, Service Worker, Push, and Installable Explained](https://tips.ojapp.app/en/how-to-check-pwa-status/)

## Which PWA display mode should you use?

My usual approach is simple.

Start with `standalone`.

If the web app benefits from keeping browser navigation controls, consider `minimal-ui` or `browser`.

If surrounding UI actually gets in the way of the interface, test `fullscreen`.

The important thing is to choose a display mode based on what the user needs to do, rather than how closely the website resembles a native app.

A product page does not need the same presentation as a game. A dashboard does not necessarily benefit from the same interface as a digital sign.

The display mode should serve the purpose of the web app.

## Always test PWA display modes on real devices

The biggest lesson from my PWA LAB testing was that changing a single Manifest property does not guarantee identical results across platforms.

Android showed noticeable differences between standalone and fullscreen. The iPhone I tested showed very little visual difference.

After changing your Manifest, install the PWA again and launch it on the devices you intend to support.

Check the actual interface, the available screen space, and the display mode reported by the browser.

The Manifest defines how you want your web app to be presented.

The browser and operating system determine how that presentation is actually implemented.

That difference is worth understanding before choosing a PWA display mode.