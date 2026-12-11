---
updated: 2026-12-11
---

When a PWA keeps showing an old version of a page, the first thing to check is how its Service Worker handles requests. A cache strategy determines whether a request is served from the cache, the network, or a combination of both.

The three common strategies are **Cache First, Network First, and Stale-While-Revalidate (SWR)**. You do not have to choose just one for your entire website.

## What Is a Cache Strategy?

A Service Worker can intercept requests and decide how to respond. The Cache API lets it store responses for later use. This is separate from the browser’s ordinary HTTP cache, which can also affect freshness.

| Behavior | Cache First | Network First | Stale-While-Revalidate |
|---|---|---|---|
| First choice | Cache | Network | Cache, if available |
| Cache miss | Fetch from network | Fetch from network | Fetch from network |
| Freshness | Depends on invalidation | Depends on network response | Cached response may be stale |
| Offline | Cached response | Cached fallback | Cached response |
| Typical use | Versioned assets | Article pages | Public article lists |

Offline access in this table assumes that a suitable response has already been cached. None of these strategies automatically makes every page available offline.

## ① Cache First

### How it works

1. Look for a matching cached response.
2. Return it immediately if found.
3. Otherwise, fetch the resource and cache a suitable response.

Cache First avoids unnecessary network requests and works particularly well for versioned static assets, such as `app.a123.css`, fonts, and images with stable URLs.

The trade-off is freshness. If you change a file without changing its URL or invalidating its cached response, users may continue receiving the old file. A blog can still use Cache First for its assets even if its article pages need a different strategy.

## ② Network First

### How it works

1. Request the resource from the network.
2. Return the successful response and update the cache if appropriate.
3. If the request fails, return a cached response if available.

Network First is useful for content where freshness matters, such as article pages or public news feeds. It does not guarantee the latest version: HTTP caching, server responses, and network failures can all affect the result.

A slow connection can also delay the response. Falling back after a timeout requires explicit implementation; it is not automatic. Network First is a freshness decision, not a guarantee of better SEO.

## ③ Stale-While-Revalidate

### How it works

1. Look for a cached response and start a network request.
2. Return the cached response immediately if available.
3. Update the cache when a suitable network response arrives. On a cache miss, wait for the network response.

SWR is useful when fast display matters and a slightly older response is acceptable. A public article list is a good example.

Updating the cache does not automatically replace the content already displayed on screen. The new response can be used on a subsequent request, or the application can explicitly refresh its UI. Background cache updates should be kept alive with the Service Worker event lifecycle, for example using `event.waitUntil()`.

## When to Use Each Strategy

Imagine a blog with a stylesheet, article pages, and a public list of recent posts. A reasonable starting point is:

| Resource | Strategy | Reason |
|---|---|---|
| Versioned CSS, JS and fonts | Cache First | The URL changes when the asset changes |
| Article HTML | Network First | Readers should receive corrections when online |
| Public article list | Stale-While-Revalidate | Fast display with background refresh |
| Account or payment data | Network only | Stale or shared cached data may be inappropriate |

Here is an illustrative routing example using Workbox in a Service Worker build that supports module imports:

```js
import { registerRoute } from 'workbox-routing';
import { CacheFirst, NetworkFirst, StaleWhileRevalidate } from 'workbox-strategies';

registerRoute(
  ({url, request}) => url.origin === self.location.origin &&
    url.pathname.startsWith('/assets/versioned/') &&
    ['style', 'script', 'font', 'image'].includes(request.destination),
  new CacheFirst({cacheName: 'static-assets-v1'})
);

registerRoute(
  ({url, request}) => url.origin === self.location.origin &&
    request.mode === 'navigate' && url.pathname.startsWith('/articles/'),
  new NetworkFirst({cacheName: 'public-articles-v1'})
);

registerRoute(
  ({url}) => url.origin === self.location.origin &&
    url.pathname === '/api/public/articles',
  new StaleWhileRevalidate({cacheName: 'public-article-list-v1'})
);
```

These paths are examples, not OJapp Tips routes. Use them only for resources that are safe to cache publicly; do not apply them to personalized responses. A production implementation also needs cache expiration, cleanup, and appropriate offline error handling.

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
Choose a strategy for each resource, not just one for the entire PWA!
</div>
</div>

## The Most Common Beginner Mistake

Using Cache First for every request can make a website feel fast while hiding newly published content. But switching everything to Network First can create unnecessary delays for assets that rarely change.

Start by asking how old each resource can safely be. A versioned font and a live account balance have very different answers.

## Why PWA Updates May Not Appear

A cache strategy is only one part of the update process. If a new version does not appear, check these separately:

- Whether the request is served from Service Worker Cache Storage.
- Whether HTTP caching is returning an older response.
- Whether a new Service Worker is waiting to activate.
- Whether the active worker still uses an old cache name or routing rule.

In Chrome DevTools, the Application panel can help you inspect Service Workers and Cache Storage. The Network panel can help identify how a response was served. Test online and offline behavior separately.

`skipWaiting()` can activate a waiting worker sooner, but it does not clear caches or automatically refresh the page. Activating a new worker while an old page is open can also create version mismatches, so use it deliberately.

For the distinction between ordinary browser caching and other cache behavior, see [how browser caching works](/en/browser-cache-explained/). For offline behavior, see [how PWA offline support works](/en/how-pwa-offline-support-works/).

## Summary: Choose a Strategy for Each Resource

Cache First is useful when cached content can be reused safely. Network First prioritizes a network response. Stale-While-Revalidate prioritizes immediate display while refreshing cached content in the background.

The important question is not which strategy is best for PWAs in general. It is which strategy makes sense for each request in your own application.
