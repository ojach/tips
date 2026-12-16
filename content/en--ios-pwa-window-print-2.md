---
updated: 2026-12-16
---

I was building a small web tool for use as a PWA and decided to add a print button.

In JavaScript, that should be about as simple as it gets: call `window.print()` and let the browser handle the rest.

I expected this part to take a minute.

It did not.

The print interface opened normally in Safari, but when I launched the exact same page from the iPhone home screen as a PWA, pressing the button appeared to do nothing.

My first assumption was that I had broken something in my own code. So instead of changing the implementation immediately, I started comparing Safari and standalone mode step by step on an iPhone running iOS 27.

## December 16, 2026 Update: PWA Printing Works Again in iOS 27.3!

After updating my iPhone to iOS 27.3, I returned to the same test page and tested `window.print()` again in standalone mode.

And this time, the print interface actually opened!

Previously, calling `window.print()` did not appear to initiate the print process. In iOS 27.3, the print interface opens and the page is rendered correctly in the print preview.

I also checked the event log after closing the print interface.

The log confirmed the following:

- Standalone display mode
- Return from `print()`
- `beforeprint`
- `print=true`
- `print=false`
- `afterprint`

All three print-related signals that previously failed to respond were now observable.

| Test | Earlier iOS 27 environment | iOS 27.3 |
| --- | --- | --- |
| window.print() call | Reached | Reached |
| beforeprint | No response | Fired |
| matchMedia('print') | No response | Changed |
| afterprint | No response | Fired |
| Print interface | Not displayed | Displayed |
| Print preview | Unavailable | Displayed |

**In my real-device test, iOS 27.3 restored the print flow in standalone PWAs.**

I have not tested physical printer output, but the return of the print interface, preview, and related events is a significant improvement.

For business-oriented web applications that handle invoices, quotations, receipts, and other documents, printing is not simply an optional convenience.

This update removes one of the barriers to implementing printing in iPhone PWAs.

The following sections document my original tests conducted before this improvement.

## window.print() worked normally in Safari

Here is the website I used for testing:\
[https://oj-app.github.io/x/print-test](https://oj-app.github.io/x/print-test)

The easiest way to see the difference is to try it yourself before and after adding it to your home screen. (Please note that the website is in Japanese.)

I used the same HTML for both tests. The only difference was whether the page was opened directly in Safari or launched from the home screen in `standalone` mode.

In Safari, calling `window.print()` opened the print interface as expected.

I also checked several signals around the print process:

- `beforeprint`
- `matchMedia('print')`
- `afterprint`

All three could be observed during the Safari test.

That was important because it suggested that the print button and the basic JavaScript implementation were not the problem.

## The same page did nothing in standalone mode

I then launched the same page from its home screen icon and ran the test again.

This time, **the print interface did not appear at all.**

JavaScript itself was still running. My logs showed that execution reached the `window.print()` call, and there was no obvious exception stopping the script.

But after that, none of the print-related signals I was watching responded:

- `beforeprint`
- `matchMedia('print')`
- `afterprint`

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption></figure>

<div class='balloon__text balloon__text-right'>The interesting part is that print() itself did not throw an obvious error. The print process simply appeared not to begin.</div>
</div>

## I also verified the display mode

At this point I wanted to make sure the home screen version was actually running as a PWA rather than just opening another browser view.

In Safari, the detected display mode was:

```text
browser
```

When launched from the home screen, it was:

```text
standalone
```

So the page was behaving as expected in that respect. If you want to check this in your own PWA, I have a separate guide on [detecting whether a PWA was opened from the home screen with display-mode: standalone](https://tips.ojapp.app/en/pwa-detect-standalone-launch-2/).

The interesting part was now clear: the same page and the same JavaScript behaved differently depending on whether it was running in Safari or as a standalone home screen web app.

## Safari also showed a print-specific security prompt

Another detail appeared while I was repeatedly testing printing in Safari.

After triggering print again, Safari displayed a confirmation indicating that automatic printing from the website was being blocked. After allowing it, the normal print interface appeared.

So in my Safari test, printing involved more than simply displaying the print UI. Safari was also applying a confirmation flow around repeated print attempts.

The standalone PWA did not show that confirmation either.

That made the behavior more interesting. It did not look like the PWA was merely failing to display the final print sheet; it looked as though it was not entering the same print flow I observed in Safari.

However, that is an observation from this test, not an explanation of the underlying WebKit behavior. From this experiment alone, I cannot say whether the difference is an intentional iOS 27 restriction, a bug, or another implementation detail.

## Safari vs PWA: the test results

<table><thead><tr><th>Test</th><th>Safari</th><th>PWA (standalone)</th></tr></thead><tbody><tr><td><code>window.print()</code> call reached</td><td>Yes</td><td>Yes</td></tr><tr><td><code>beforeprint</code></td><td>Observed</td><td>No response</td></tr><tr><td><code>matchMedia('print')</code></td><td>Observed</td><td>No response</td></tr><tr><td><code>afterprint</code></td><td>Observed</td><td>No response</td></tr><tr><td>Print interface</td><td>Displayed</td><td>Not displayed</td></tr></tbody></table>

At least in this iOS 27 test environment, `window.print()` did not appear to fail as a normal JavaScript call.

Instead, the print process that followed the call in Safari appeared not to start in standalone mode.

This is not the only area where iPhone home screen web apps can behave differently from Safari. I keep more of those practical differences in [my overview of PWA limitations on iPhone](https://tips.ojapp.app/en/safari-pwa-limitations-2/).

## Printing workarounds for earlier iOS 27 versions

Although the print interface now opens in iOS 27.3, the following alternatives may still be useful when supporting older iOS versions.

In this test, I did not find a way to make the standalone PWA open the normal print interface through `window.print()`.

For a real tool that needs printing, a practical fallback would be to **open the content in Safari and print from there**, or, depending on the use case, **generate or display a PDF** that the user can handle separately.

This does not mean that `window.print()` can never work in every iOS PWA or that the behavior will remain the same in future versions. The result here is narrower: on the iOS 27 device I tested, the same page printed correctly in Safari but did not start the print flow when launched from the home screen in standalone mode.

When something works in Safari but fails after being added to the home screen, it helps to separate those environments before rewriting your code. My guide on [checking PWA status and display mode](https://tips.ojapp.app/en/how-to-check-pwa-status/) covers a few useful ways to do that.

## I thought print() would be the easy part

I expected this feature to be one line of JavaScript and done.

Instead, Safari worked, the PWA did not, the print events also disappeared in standalone mode, and Safari even exposed an additional confirmation flow during repeated testing.

It turned into a very iPhone-like debugging session.

Still, this is exactly why I prefer recording what actually happens on a real device rather than stopping at “printing does not work.” Knowing where the behavior starts to diverge makes the result much more useful later.

On December 16, 2026, I repeated the same test on iOS 27.3 and confirmed that the print interface and related events were working again.

This is exactly why keeping reproducible test pages available is so valuable.