---
updated: 2026-12-02
---

*This article was substantially revised on June 5, 2026, based on my real-device testing up to that point. In particular, I reconsidered my earlier assessment of PWAs on iOS.*

Whatever happened to Progressive Web Apps (PWAs)?

A few years ago, PWAs arrived with enormous expectations. You could distribute them without app store approval, open them through a URL, add them to the home screen, and provide offline support and push notifications. Some people even wondered whether the age of native apps was coming to an end.

So where do things stand in 2026?

**PWAs are certainly not dead. But I think it is time to reconsider the original expectation that they would completely replace native apps.**

Meanwhile, PWA support on iOS has become much more practical than it used to be. Dismissing it on the assumption that web apps barely work on an iPhone means overlooking what is already possible.

In my testing, the fundamentals — adding a web app to the home screen, standalone display, controlling `scope` and `start_url`, and specifying icons — have worked surprisingly well.

In this article, I want to look at the reality of PWAs in 2026 from a developer's perspective, including the important differences between iOS and Android.

## Why were expectations for PWAs so high?

Put simply, a PWA allows a website to be used more like a smartphone app.

With caching controlled by a Service Worker and app names and icons defined in a web app manifest (`manifest.json`), developers saw several compelling possibilities:

- Publish and distribute without going through an app store.
- Reach users immediately by sharing a URL.
- Place an app icon on a smartphone's home screen.
- Use caching to improve loading performance and provide offline functionality where needed.
- Remove browser chrome, such as the address bar, for a more immersive experience.

Those advantages still matter. Small utilities, personal digital business cards, event websites, and internal business applications are all areas where PWAs remain a compelling option.

The mistake was expecting this technology to replace every native app.

## The reality in 2026: Different technologies, different roles

Rather than becoming obsolete, **PWAs have become a technology whose strengths and limitations are increasingly clear.**

Early expectations pushed PWAs into unnecessary competition with native apps. Native apps still have advantages in areas such as advanced camera controls, Bluetooth communication, deep OS integration, complex background processing, and discovery through app stores.

PWAs, on the other hand, can be distributed immediately through a URL and give users a home screen entry point without requiring an app store installation.

PWAs haven't died. They have found a role of their own.

## PWAs on iOS are more usable than you might think

This is the assumption I most want to challenge.

Not long ago, I often saw comments suggesting that PWAs on iOS were unusable because of Safari's limitations. Compared with Chrome on Android, restrictions certainly remain.

But iOS can already deliver much of the app-like experience we want.

For example, a web app added to the home screen can launch in a `standalone` window separate from an ordinary Safari tab. Without the address bar, it looks remarkably similar to a native app.

In my testing, `short_name`, which specifies a short home screen label, and `start_url`, which defines the launch URL, have also worked. One particularly important setting is `scope`. Navigation within the defined scope can retain the app-like display, while navigation outside it, such as following an external link, can bring up a compact Safari interface.

That is a surprisingly polished web app experience. For applications built around the home screen, iOS has already reached a practical level.

## But don't underestimate the quirks of iOS

The mistake developers need to avoid is assuming that the same implementation will behave identically on Android and iOS.

In my experience, Chrome on Android tends to reflect manifest settings such as `display`, `theme_color`, `background_color`, `orientation`, and maskable icons relatively directly.

iOS, meanwhile, has a long history of its own WebClip conventions.

It understands `display: standalone`, but you cannot expect `fullscreen` or `minimal-ui` to behave in the same way as on Android. It can also use the manifest's `icons`, yet the `apple-touch-icon` declared in the HTML head may take priority. That setting has proved useful in my testing.

Developing PWAs for iOS therefore involves finding a practical balance between modern PWA specifications and Apple's older WebClip conventions.

## What PWAs can do on iOS in 2026

Based on real-device testing, these are the capabilities I consider useful in practice on iOS:

- Place an app icon through Add to Home Screen.
- Launch in a separate window from the home screen.
- Display an app-like interface without the browser address bar (`standalone`).
- Specify a short home screen label using `short_name`.
- Define the launch page using `start_url`.
- Control the navigation scope using `scope`, with compact browser UI appearing outside it.
- Improve performance and provide partial offline support with a Service Worker and the Cache API.
- Provide an icon suited to the iPhone using `apple-touch-icon`.

These capabilities are already powerful. Services that let users place their own individual URLs on the home screen can offer a particularly natural experience on iOS.

## What not to expect too much from on iOS

There are also areas where assuming that every specification will behave as expected can cause problems:

- Browser-driven installation prompts cannot be implemented in the same way as on Android.
- `display: fullscreen` should not be expected to hide even the status bar.
- Forcing portrait or landscape orientation through `orientation` can be unreliable.
- Maskable icons may not be handled in the same way as on Android.
- Push notifications have additional requirements, including home screen installation and a user action before requesting permission.

The biggest obstacle, though, is not necessarily technical. It is user awareness and installation UX.

Unlike Android's browser-driven installation flow, adding a web app through Safari requires users to open the Share menu and select Add to Home Screen themselves.

No matter how clean your code is, users will never launch the installed web app if they don't know how to add it. When targeting iOS, designing an effective onboarding experience can be just as important as implementing the features themselves.

## Android still offers considerable freedom

PWAs on Android remain powerful enough to compete with native apps in many situations.

Chrome on Android makes it relatively easy to build an app-like experience using manifest settings. `display: fullscreen` can make more of the screen available, `orientation: landscape` can lock the display to landscape on supported configurations, and `theme_color` can help control interface colors. Actual behavior still depends on the device and browser.

For dashboards, immersive casual games, and field-work applications designed to operate without connectivity, Android and PWA technology remain a compelling combination.

## The real value of PWAs is turning URLs into home screen entry points

If you judge PWAs solely by their ability to replace app store applications, they can easily look like inferior native apps. Change your perspective, though, and their real value becomes apparent.

To me, the point is not replacing apps. It is **placing a URL directly on the user's home screen as an accessible entry point.**

Some experiences don't justify downloading a large app from a store. Yet you don't want them buried among browser bookmarks either. You want to open them with a single tap whenever you need them.

PWAs and WebClips are particularly well suited to that kind of experience. Rather than competing with native apps on their own terms, we should make use of the web's greatest advantage: low-friction access.

## Lightweight tools and personal pages are where PWAs shine

Consider a small utility that runs entirely in the browser, such as a tool that regenerates passwords from a master key without sending or storing the input on a server.

Searching an app store and installing a native app can feel like too much effort for a utility like this, even though you want it to open quickly when you need it. If the necessary assets have been cached by a Service Worker, it can even launch offline on a plane or in the subway.

This is exactly the kind of problem PWAs are well suited to solve.

Personal profiles and digital business cards are another good example. Imagine placing a person on your home screen through an icon that opens their individual page whenever you tap it. That experience is not easily achieved through conventional native app design.

It combines the flexibility of the web with the convenience of launching an app from the home screen.

## How I think we should approach PWA development in 2026

For practical PWA development today, I think these principles make sense:

1. Don't force a design to become a complete replacement for native apps.
2. Make the ease of sharing a URL central to the experience.
3. Accept the differences between iOS and Android and optimize for each platform.
4. On iOS, pay attention to `apple-touch-icon` and WebClip conventions rather than relying exclusively on modern specifications.
5. On Android, take advantage of capabilities such as fullscreen display and theme colors.

Rather than focusing only on what iOS lacks, make good use of the fundamentals already available: standalone display, scope control, and a recognizable home screen icon. These alone can make a substantial difference to the user experience.

## Go beyond the specifications and keep testing on real devices

Reading specifications is not enough to understand PWAs. A single line in `manifest.json` can behave very differently depending on the OS and browser version.

Something works on Android but is ignored on an iPhone.

An Apple-specific HTML tag suddenly makes the icon look right.

A Service Worker keeps serving cached files, and your latest changes refuse to appear.

These are the kinds of problems developers encounter repeatedly. Working through them is an important part of understanding the technology. Don't stop when the code is written. Install the web app on real devices, clear caches, test offline, and compare behavior across operating systems.

That repeated process is what leads to a better web app experience.

## Related articles

For the fundamentals, see [What Is a PWA? A Simple Guide to How Websites Become “Apps” on Smartphones](https://tips.ojapp.app/en/what-is-pwa-2/).

For implementation details, including the manifest and Service Workers, see [How to Build a PWA: A Beginner-Friendly Guide to manifest.json, Service Workers, and Home Screen Setup](https://tips.ojapp.app/en/how-to-pwa-2/).

For a closer look at iPhone-specific limitations, see [What Can PWAs Do on iPhone in 2026? Safari Limits Explained](https://tips.ojapp.app/en/safari-pwa-limitations-2/).

## Conclusion: PWAs have become a technology of subtraction

PWAs are not dead. Now that the initial hype has faded, I see them as a mature, practical technology built around doing less.

Instead of trying to make every website behave exactly like a native app, we can preserve the lightweight nature of the web while giving it a place on the home screen.

In 2026, PWAs designed around that idea can be a powerful tool for both users and developers.
