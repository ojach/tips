Apps such as Brave and Discord let users choose an alternative app icon in their settings. It is a small but welcome feature if you like organizing your home screen by color.

Can web developers offer something similar in a PWA? Yes: let users choose an icon before installation and generate a Web App Manifest that reflects their choice. I built this feature into a timer demonstrating UDA (User Defined App).

## How website owners can offer selectable PWA icons

This is not a guide to replacing the icon of somebody else's website with your own image. It is a feature that developers can build into their own web apps, offering a predefined set of icons for users to choose from.

It is also different from changing an already installed native app icon in place. Here, the user chooses an icon before adding the PWA to the home screen.

Normally, the developer specifies images in the manifest's `icons` field. But the manifest does not have to be a fixed file. It can be generated dynamically based on the selected image.

## Demo: My Timer, a UDA example

[My Timer](https://ojapp.app/en/timer/) lets users choose a duration from 1 to 60 minutes, count up or down, and display seconds or minutes and seconds. There are four icon options: Blue, Red, Green and Purple, each supplied as a 512×512 PNG.

For example, a red five-minute countdown timer uses this URL:

```text
/timer/?time=5&mode=down&seconds=on&icon=red
```

The URL stores not just the icon but the duration and display settings. Adding the configured URL to the home screen is designed to restore those settings on launch. It does not save an in-progress countdown.

## Select an icon using a URL query parameter

First, provide defaults in the HTML. These are the icon-related elements from the actual Timer head.

```html
<meta id="ojappIconMeta" name="ojapp:icon" content="./icons/blue.png">
<meta name="ojapp:query" content="true">
<link id="appleTouchIcon" rel="apple-touch-icon" href="./icons/blue.png">
<link id="favicon" rel="icon" href="./icons/blue.png">
```

On page load, the following logic reads the query. This excerpt omits the title-setting code from the original implementation.

```js
const params = new URLSearchParams(location.search);
const choices = new Set(["blue", "red", "green", "purple"]);
const requested = params.get("icon");
const icon = choices.has(requested) ? requested : "blue";
const source = `./icons/${icon}.png`;
document.querySelector("#ojappIconMeta").content = source;
document.querySelector("#appleTouchIcon").href = source;
document.querySelector("#favicon").href = source;
```

`icon=red` selects red and `icon=green` selects green. Missing or unrecognized values fall back to blue. The allowlist prevents arbitrary query strings from being used directly as image paths.

`ojapp:icon` is a custom meta tag used by OJapp FREE to generate the manifest, not a standard browser attribute. Updating `apple-touch-icon` also addresses icon selection in the iPhone home-screen flow. The favicon serves the normal browser interface; changing it alone does not change the PWA installation icon.

## Generate a dynamic manifest for the selected icon

Timer runs the initialization above before loading this script:

```html
<script src="https://ojapp.app/js/ojapp_1p1a.js"></script>
```

OJapp FREE reads the settings and generates the manifest. Setting `ojapp:query` to true enables query-aware app identity and launch URL configuration.

The same principle works without OJapp. Here is a minimal alternative implementation using the `source` variable above. This is an illustrative example, not the actual Timer implementation, and assumes the page has no existing manifest.

```js
const page = new URL(location.href);
page.hash = "";
const manifest = {
  name: "My Timer",
  short_name: "Timer",
  id: page.href,
  start_url: page.href,
  display: "standalone",
  icons: [{
    src: new URL(source, page).href,
    sizes: "512x512",
    type: "image/png",
    purpose: "any"
  }]
};
const link = document.createElement("link");
link.rel = "manifest";
link.href = "data:application/manifest+json," +
  encodeURIComponent(JSON.stringify(manifest));
document.head.append(link);
```

The example uses absolute image URLs to avoid ambiguous relative URL resolution when generating a data URL manifest. Installation and presentation still depend on browser support.

## Navigate to the configured URL instead of relying only on the History API

When settings change, Timer updates the URL using `history.replaceState()` and calls `window.ojappRefreshManifest?.()`. However, the icon meta tags themselves are set during page initialization.

When the settings differ from those at initial navigation, the primary button changes from Start to Apply these settings (「この設定にする」). Pressing it navigates to the final URL with `location.assign()`. Simplified to an icon-only change, the navigation looks like this:

```js
const url = new URL(location.href);
url.searchParams.set("icon", "red");
location.assign(url.href);
```

On iOS, changing the visible URL with the History API alone may not change the URL captured by the Add to Home Screen flow as expected. Navigating to the final URL lets the page initialize with the selected query before installation.

In the demo, press the apply-settings button, then add the page to your home screen after navigation. If the page was already opened with the same configuration, the button displays Start instead.

## Can different icons become separate instances of the same PWA?

Changing an icon alone does not guarantee that the browser will allow separate installations. The manifest's `id` identifies the app, while `start_url` specifies where it launches.

Timer's query-aware configuration is intended to distinguish entry points with different colors or durations. A red five-minute timer and a green ten-minute timer can therefore be designed as distinct instances. Whether both can be installed depends on the operating system and browser's identity handling. Adding a query to `scope` does not necessarily create an independent scope for each configuration.

## Icon selection lets users define their own apps

I do not see a PWA icon merely as a place to display a website logo. It also has value as a visual cue that tells users what they are about to open.

With a timer, colors can distinguish different purposes. The icon becomes more than a cosmetic preference: it helps users organize different uses of the same tool.

That is what makes UDA interesting to me. Developers provide the functionality and choices; users define the entry point that suits them. Selectable icons extend that idea to the appearance of the app itself.

This approach does not guarantee immediate changes to installed icons. To use another color, the basic approach is to add the newly configured URL again. Once we stop treating the manifest as necessarily fixed, PWAs can offer this kind of customization too.
