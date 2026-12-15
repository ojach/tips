In December 2026, news of a ConoHa WING hosting service suspension made me wonder what happens to a website's accumulated Google rankings and indexed pages when it becomes unavailable for several days.

ConoHa published a service suspension notice on December 14 and an update about unauthorized access and service resumption on December 15. The latest information is available on the [official ConoHa news page](https://www.conoha.jp/news/).

Rather than measuring the search impact of this particular incident, I want to use it as a starting point to examine Google's official guidance on website downtime and SEO.

## How long can a website be offline before disappearing from Google Search?

Google's guidance for a short-term shutdown is **one to two days**.

Its documentation on [temporarily pausing or disabling a website](https://developers.google.com/search/docs/crawling-indexing/pause-online-business) recommends an informational page with HTTP status 503 when an emergency requires a shutdown of that duration.

The [crawling error troubleshooting guide](https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors) describes retries for roughly two days when URLs return 503 or 429, followed by the risk of removal from the index if the errors persist.

This is not a universal 48-hour countdown after which every page disappears simultaneously. The outcome depends on when Googlebot visits individual URLs and what errors it encounters.

| Situation | Implications of Google's guidance |
| --- | --- |
| A few hours to one or two days | A temporary 503 response is an option |
| Errors continuing for several days | Risk of URL removal and reduced crawling |
| Extended shutdown | Keep content available and limit functionality where possible |

For unavoidable extended closures, Google also describes an indexable informational homepage returning HTTP 200. That does not guarantee preservation of existing indexed articles if they are all replaced with the same notice.

## What server downtime looks like to Googlebot

When a visitor cannot open a website, Googlebot may also be unable to retrieve its pages. The crawler must consider the HTTP response and whether a connection succeeds, not just what a human sees on screen.

If Googlebot revisits an article that was available yesterday but receives no successful response, it cannot confirm the latest content of that article.

Google's [crawl rate documentation](https://developers.google.com/crawling/docs/crawlers-fetchers/reduce-crawl-rate) explains that widespread 500, 503 or 429 responses can reduce crawling across the hostname, including URLs that still return content. Crawling increases automatically as the errors subside.

The consequences of an outage can therefore extend beyond the individual pages that failed to load.

## HTTP 404 vs 500 vs 503

Several different HTTP responses can leave a website unavailable to visitors, but their meanings differ.

| Status | HTTP meaning | Relevance during downtime |
| --- | --- | --- |
| 200 | OK | Returns normal content |
| 404 | Not Found | The requested resource cannot be found |
| 500 | Internal Server Error | Server-side processing failed |
| 503 | Service Unavailable | The service is temporarily unavailable |
| 429 | Too Many Requests | Too many requests have been received |

For planned maintenance, 503 communicates temporary unavailability more appropriately than returning 404 for articles that have not been removed.

A 503 response can also provide a suggested retry interval:

```http
HTTP/1.1 503 Service Unavailable
Retry-After: 3600
```

This example suggests retrying after 3,600 seconds. It does not reserve or guarantee an indexed position.

DNS failures and connection timeouts, on the other hand, may prevent any HTTP response from being delivered. A 503 configuration cannot help if the infrastructure responsible for sending that response is itself unavailable.

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡 A 503 communicates temporary downtime. It cannot protect your search listings indefinitely!
</div>
</div>

## Will rankings return when the server comes back online?

Server recovery and search recovery are separate events.

Google does not necessarily revisit every URL as soon as a site becomes accessible again. Pages that have been removed from the index need to be crawled and processed for indexing again.

Google's website suspension guide also explains that the time required for reindexing after a prolonged closure, and whether previous search visibility returns, are uncertain.

After recovery, first verify that important articles return HTTP 200 at their original URLs and contain the expected content. If the website was restored from a backup, check whether recent articles or edits are missing.

Then use Search Console's URL Inspection tool to check live accessibility and request indexing for important URLs where necessary. Review the sitemap and page indexing report as well.

When evaluating search performance, distinguish the outage period from the recovery period. A fall in clicks during downtime is not sufficient evidence that an article has become worse or that its title and content need an immediate rewrite.

## Static vs dynamic websites: comparing failure dependencies

This is where my own experience running websites becomes relevant.

A typical WordPress installation uses PHP and a database to generate pages when a cached response is unavailable. A static website can generate its HTML before deployment and serve the resulting files directly to visitors.

| Factor | Typical WordPress setup | Static website setup |
| --- | --- | --- |
| HTML generation | At request time, with caching possible | At build time |
| Database dependency | Required for uncached dynamic generation | Not required to serve static HTML |
| PHP execution | Normally required for dynamic generation | Not required to serve static HTML |
| Build or update failure | Depends on the update and architecture | Existing deployment can remain available if the setup preserves it |
| DNS or delivery infrastructure failure | Can affect availability | Can affect availability |

This is a comparison of typical architectures, not a measured uptime benchmark. WordPress caching and CDNs can also reduce dependence on the origin server.

What I find attractive about static sites is the ability to reduce the number of components needed to read an article. If serving an article does not require a database, a database failure cannot directly prevent delivery of that static HTML.

## What I learned from moving from WordPress to OJapp Blog Kit

OJapp Tips previously ran on WordPress. Today I generate its articles using OJapp Blog Kit, a static site generator I developed, and publish them through Cloudflare Pages.

I manage articles in Markdown and generate the HTML before publication. I explain the background in [Why I Built OJapp Blog Kit](/en/why-i-built-ojapp-blog-kit/).

Combining [OJapp Blog Kit](https://blogkit.ojapp.app/) with Cloudflare Pages separates article generation from delivery. Reading published articles does not require keeping a WordPress administration environment, PHP runtime or database running.

Cloudflare delivery or DNS failures can still make a static website unavailable. Nor does this mean that a static architecture would have prevented the ConoHa incident.

Nevertheless, I see value in reducing the dependencies of public pages, especially for blogs whose content does not need a database query on every visit.

## Keeping a website available is part of SEO

SEO discussions often focus on content quality, internal links and performance. But all of those depend on Googlebot being able to retrieve the content in the first place.

Google's one-to-two-day guidance is a useful figure to remember during an outage. Treat it as a reason to avoid prolonged downtime, not a guaranteed period of index protection.

Running a website involves not only writing articles, but also designing an architecture that can keep those articles available.

## References

- [ConoHa official news](https://www.conoha.jp/news/) (December 14 and 15, 2026 notices)
- [Google: Temporarily pause or disable a website](https://developers.google.com/search/docs/crawling-indexing/pause-online-business)
- [Google: Troubleshoot crawling errors](https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors)
- [Google: Reduce Google crawl rate](https://developers.google.com/crawling/docs/crawlers-fetchers/reduce-crawl-rate)
