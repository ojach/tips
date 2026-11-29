When starting a blog, WordPress used to be my first consideration.

But if publishing articles is the main goal, generating pages on the server for every request is not necessarily something you need. A static blog offers another approach: write in Markdown, generate HTML, and publish the resulting files.

I developed OJapp Blog Kit to move OJapp Tips from WordPress to a static blog. In this article, I introduce six free static site generators, including my own, from that developer's perspective. This is a comparison of features and design priorities, not a ranking based on hands-on testing of all six tools.

## What is a static blog, and why can it be free to host?

A static site generator (SSG) combines content, such as Markdown files, with templates to generate HTML before publication.

When you add an article, you build the site and publish the generated files. There is no need to retrieve articles from a database and assemble HTML for each visit, so static hosting is sufficient.

This makes it easier to build a fast, inexpensive publishing setup, while keeping your original content files under your control. Static sites are not automatically fast, however: image sizes and third-party scripts still affect performance.

## Six free static blog tools

### 1. Astro

Astro is a versatile web framework that supports static site generation for everything from blogs to corporate and product websites.

- Markdown and MDX support
- Integration with UI components such as React and Vue
- A wide selection of templates
- JavaScript can be limited to the parts that need it

It suits people who want to start with a blog and eventually customize an entire website. Blog features such as search and RSS depend on the chosen template or additional implementation. Estimated difficulty: intermediate.

Official website: [Astro](https://astro.build/)

### 2. Hugo

Written in Go, Hugo is a strong option when build speed matters.

- Markdown content management
- Multilingual site support
- A wide selection of themes
- Fast static site generation

It is particularly attractive for large blogs and people who want to keep build times manageable as their article count grows. Existing themes make getting started easier, while custom designs require learning Hugo's template syntax. Estimated difficulty: intermediate.

Official website: [Hugo](https://gohugo.io/)

### 3. Jekyll

Jekyll is a Ruby-based SSG well known for its integration with GitHub Pages.

- Markdown content management
- GitHub Pages publishing support
- An established collection of themes and tutorials
- Customization through Liquid templates

It suits people who want a straightforward personal blog using GitHub. The standard GitHub Pages build environment restricts which plugins can be used, so a separate build process may be preferable for more extensive customization. Estimated difficulty: beginner to intermediate.

Official website: [Jekyll](https://jekyllrb.com/)

### 4. Eleventy (11ty)

Eleventy is a Node.js-based SSG for developers who want control over their HTML and templates.

- Support for multiple template languages
- Markdown support
- No mandatory client-side JavaScript by default
- Flexible HTML and CSS design

Rather than starting with a complete blogging system, you can assemble a site around your own requirements and decide which blog features to include. Estimated difficulty: intermediate.

Official website: [Eleventy](https://www.11ty.dev/)

### 5. Hexo

Hexo is a Node.js-based SSG designed for blogging. It is a useful option when you know you want a blog and prefer to start with an existing theme.

- Markdown support
- Blog-oriented themes
- Plugin-based extensions
- Deployment to services such as GitHub Pages

It suits personal bloggers who want to choose a theme and add functionality as needed. Estimated difficulty: beginner to intermediate.

Official website: [Hexo](https://hexo.io/)

### 6. OJapp Blog Kit

The final option is the SSG I develop, focused specifically on writing and running a blog.

- Article management using Markdown and JSON
- Built-in search, tables of contents, and related articles
- Automatic RSS, sitemap, and Open Graph image generation
- JPG and PNG conversion to WebP
- Japanese and English article support
- Optional page-level PWA support

What I wanted was not another framework that could build anything. I wanted a system where writing an article was enough to produce the things a blog needs.

At OJapp Tips, I now manage article bodies in Markdown and titles, summaries, and other metadata in JSON. Linking Japanese and English articles and assembling related articles on hub pages are handled during the build. When working with AI on articles, it is also convenient to keep the generated content and metadata directly as files.

If a large third-party theme ecosystem or community matters to you, compare the established SSGs as well. Blog Kit is intended for people comfortable with basic Node.js and JSON operations who want to prioritize writing. Estimated difficulty: beginner to intermediate.

Official website: [OJapp Blog Kit](https://blogkit.ojapp.app/)

## Comparing the six SSGs

| Tool | Environment | Main strength |
| --- | --- | --- |
| Astro | Node.js | General website development |
| Hugo | Go executable | Generating large numbers of articles |
| Jekyll | Ruby | Blogging with GitHub Pages |
| Eleventy | Node.js | Flexible site design |
| Hexo | Node.js | Theme-based blogging |
| OJapp Blog Kit | Node.js | Writing and blog management |

All six tools are free to use. Difficulty estimates are my own judgment and depend on your experience and choice of theme.

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡 Freedom to build a blog and ease of keeping it updated are two different things. Think about where you want to spend your time!
</div>
</div>

## You can host a static blog for free, too

HTML generated by an SSG can be published using static hosting services.

| Hosting | Free tier | Custom domains |
| --- | --- | --- |
| [Cloudflare Pages](https://pages.cloudflare.com/) | Available | Supported |
| [GitHub Pages](https://pages.github.com/) | Available | Supported |
| [Netlify](https://www.netlify.com/) | Available | Supported |
| [Vercel](https://vercel.com/) | Available | Supported |

Free tiers have conditions covering builds, bandwidth, commercial use, and other factors. Check each provider's terms, particularly for commercial blogs. Registering and renewing a custom domain costs extra.

## Is running a static blog really free?

Even with a free SSG, running costs depend on your hosting and domain. These are separate from the price of the software itself.

### WordPress versus static blog running costs

A typical self-hosted WordPress installation needs a server capable of running PHP and a database. WordPress itself is free, but conventional hosting usually involves monthly or annual fees.

A static blog serving prebuilt HTML, CSS, and images needs neither PHP nor a database at request time. Using free static hosting can eliminate hosting fees.

| Setup | Hosting cost | Domain cost |
| --- | --- | --- |
| WordPress with paid hosting | Subscription fee | Custom domain fee, unless included in the plan |
| SSG with free hosting and provider URL | Free | Free |
| SSG with free hosting and custom domain | Free | Registration and renewal fees |

This comparison assumes static delivery within free-tier limits. Free WordPress hosting options also exist, but may restrict features, advertising, or custom domains.

### Cloudflare Pages can reduce running costs to the domain alone

With Cloudflare Pages, you can use the supplied `pages.dev` address without buying a domain. If you want your own domain, you pay its registration and renewal fees, while hosting can remain free within the plan limits.

For example, if your domain renewal costs $15 per year, a purely static blog can cost $15 per year to run. This is an illustrative amount, not a price quote; actual domain fees vary by extension and registrar.

I moved OJapp Tips to a static blog and publish it through Cloudflare Pages. Since it uses a subdomain of my existing `ojapp.app` domain, I do not need to buy a separate domain for Tips.

Static asset requests are free, but limits still apply to builds, file counts, and other resources. Adding Functions or external databases may introduce additional costs.

References: [Cloudflare Pages pricing](https://developers.cloudflare.com/pages/functions/pricing/) and [platform limits](https://developers.cloudflare.com/pages/platform/limits/).

### GitHub Pages: pay attention to advertising and commercial-use restrictions

GitHub Pages also offers free publishing with a provider-supplied address. However, it restricts use for online businesses, websites primarily facilitating commercial transactions, and commercial SaaS hosting.

Advertising is not categorically prohibited, but content primarily intended for advertising or promotion is not permitted. If you plan to monetize through ads or affiliate links, check your site's purpose against the applicable terms. Connecting a custom domain does not remove these restrictions.

Vercel's free Hobby plan is also intended for personal, non-commercial use. With Netlify, check the usage conditions of its free tier before deciding.

References: [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits), [GitHub advertising policy](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies), and [Vercel pricing](https://vercel.com/pricing).

If I were planning to add advertising or grow a blog into an entry point for my own services, I would choose hosting suited to that purpose from the start. You can also keep your source files on GitHub and publish through Cloudflare Pages. Source management and hosting do not have to happen on the same platform.

## Which SSG should you choose?

Moving to a static blog reminded me that building a blog and running one are different jobs.

You might spend the first week adjusting the design. But once you have 100 or 200 articles, the task you repeat is writing and publishing. The effort required to add or edit an article becomes increasingly important over time.

Choose Astro if you want to build out an entire website, Hugo if build speed matters, or Jekyll if you want to start with GitHub Pages. Consider Eleventy for design freedom, Hexo for existing blog themes, or OJapp Blog Kit for reducing the work involved in writing and running a blog.

There are plenty of free options. I would choose not just by imagining the time it takes to build the first site, but by imagining myself publishing another article six months later.

I explain the motivation behind Blog Kit in [Why I Left WordPress and Built My Own Blog Engine, OJapp Blog Kit](https://tips.ojapp.app/en/why-i-built-ojapp-blog-kit/).
