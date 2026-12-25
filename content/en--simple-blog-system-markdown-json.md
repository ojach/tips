To publish a blog post, you open the dashboard, enter the title, paste the article, upload images, and configure the description that appears in search results.

Each task is small, but repeating them for every article takes a surprising amount of time.

While running OJapp Tips, I started wondering whether all these functions really needed to be part of the place where I write.

That led me to develop OJapp Blog Kit, a static blog engine that stores articles in Markdown and JSON.

Tips now runs on this system. The goal is to keep the features a useful blog needs while reducing the repetitive work involved in publishing. Here's how it works and why I designed it this way.

## What makes a blog system simple?

To me, a simple blogging system is one that takes an article I've written and handles the work required to publish it.

A useful blog still needs listings, search, tables of contents, related articles, and information for search engines. Creating these things by hand every time would take time away from writing.

With Blog Kit, I provide the articles and configuration as files. The engine generates the pages and supporting files.

This approach is called static site generation, or SSG.

A conventional CMS often saves posts in a database through a dashboard and uses that data to display pages. A static site generator creates HTML before the site is published.

| Task | How Blog Kit handles it |
| --- | --- |
| Write article content | Markdown |
| Manage titles and publication dates | JSON |
| Configure the site name and design | JSON, CSS, and templates |
| Create listings and related articles | Generated at build time |
| Create OGP images and sitemaps | Generated at build time |
| Serve published pages | Static hosting |

Writing the article and deciding what information it should contain are human tasks. Turning that information into a complete blog is something the system can handle.

## Keep article content in Markdown and metadata in JSON

In everyday use, Blog Kit mainly requires two types of files for articles.

### Markdown: write the article

Markdown is a plain-text format that lets you define headings, links, lists, and other elements using simple syntax.

For example, a file named `content/my-article.md` could contain the following:

```md
Today, I'd like to introduce my new blogging setup.

## Tools I'm using

- GitHub
- Cloudflare
- OJapp Blog Kit

I manage my articles in Markdown.
```

You can write Markdown in VS Code or a text editor on your phone. HTML is also supported when you need it.

Storing articles as text files means you can switch editors later and keep working with the same content.

### JSON: manage article information

Article titles, publication dates, short descriptions, and other information go into `articles.json`.

Here's an example of the metadata corresponding to the Markdown file above:

```json
{
  "my-article": {
    "title": "How My Blog Works",
    "published": "2026-12-25",
    "category": "Web Development",
    "excerpt": "An introduction to my Markdown-based blog.",
    "summary": "A short summary of the article's main points."
  }
}
```

Matching the filename `my-article` with the JSON key tells Blog Kit which metadata belongs to which article. When adding an article to an existing JSON file, keep the other entries and append the new one.

You can add fields as needed. For example, use `permalink` to specify a different URL path or `meta_description` to supply a separate search description.

You can also keep a Markdown-first workflow. Blog Kit does not require every metadata field to be written manually. Choose the fields that matter for each article.

The reason I use JSON is that it makes structured information easy to process. Whether I'm reading one article or checking titles and publication dates across the entire blog, I can open the relevant file.

As it turns out, this separation also works well for AI-assisted writing.

## How the blog fits together

Here's a simplified view of the Blog Kit file structure, focusing on the files relevant to running a blog:

```text
blog/
├── content/          Article content
├── pages/            Static pages such as About
├── public/images/    Article images
├── templates/        HTML templates
├── scripts/          Build processing
├── articles.json     Article information
├── pages.json        Static page information
├── site.json         Site-wide configuration
├── hubs.json         Topic hub configuration
└── dist/             Generated files for publishing
```

You don't need to edit HTML templates every time you add a post. Site-wide details such as the blog name, public URL, and author information are managed together in `site.json`.

For a local build, run:

```bash
npm run build
```

The build combines articles, images, templates, and settings, then writes the finished files to `dist/`.

These are the files readers access. The original article data is separate from the web pages that are served publicly.

Connecting GitHub to Cloudflare lets you automate building and publishing. You can also manage updates directly in a browser without installing Node.js on your own computer.

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡 Articles and settings are the ingredients. The build assembles them into a blog!
</div>
</div>

## Automate the work around writing at build time

One of the most important design decisions for Blog Kit was deciding what the build should automate.

Converting Markdown into HTML is straightforward with a small tool. Running an actual blog involves considerably more than creating HTML files.

### Generate SEO information for every article

Blog Kit uses article URLs, titles, descriptions, publication dates, and other information to generate canonical links, meta descriptions, Open Graph metadata, and article structured data.

When a new article is added, its URL is included in the sitemap. Rather than maintaining those settings separately in several screens, the build generates them from the article data.

Set the correct public URL in `site.json`, and provide titles and descriptions that reflect the article. Generating information for search engines can be automated; the value of an article and its search ranking cannot be determined automatically by the build.

### Create Open Graph images automatically

The image that appears alongside an article's title when you share its URL on social media or messaging apps is often an Open Graph image.

Blog Kit automatically generates these images using the article title, blog name, author information, and brand color. A font for Japanese text is included.

This eliminated the need to open image-editing software and design a new sharing banner for every article.

You can still create your own illustrations and screenshots for the article itself. Automated sharing images leave you free to choose the visuals that communicate the content best.

### Convert images to WebP

Article images go in `public/images/`.

For example, put a PNG screenshot there and reference it in Markdown:

```md
![Blog editing screen](editor.png)
```

During the build, Blog Kit converts JPG, JPEG, and PNG files into WebP. It normally updates article image and thumbnail references to use the converted versions. The originals are retained as well.

This reduces the need to decide on an image format manually for every post. Image dimensions are not automatically optimized for every use, however, so preparing large images at appropriate resolutions is still worthwhile.

### Generate RSS, tables of contents, search, and related articles

RSS is a file readers and external services can use to subscribe to blog updates. An XML sitemap helps search engines discover page URLs. Both can be generated from article data. For sitemap submission, see [Google’s official guidance](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl).

Blog Kit also builds tables of contents from headings and highlights code blocks at build time, which is especially useful in technical articles.

The search index, article listings, and related-article sections are generated as well. On Tips, I also use topic hubs. Assigning an article to a theme through its metadata allows related posts to be grouped together.

Adding a `summary` to the article metadata also lets Blog Kit display a collapsible one-minute summary above the main content. On Tips, I prioritize these summaries so readers can find the answer as soon as they open an article.

Once those systems are in place, I do not need to update each of these supporting files by hand every time I publish another article.

## Why plain files turned out to be useful in the age of AI writing

On Tips, I often publish Japanese and English versions of the same article.

When I ask AI to help prepare an article or translate it, my current workflow is to request three files packaged together as a ZIP:

```text
article.zip
├── article.md
├── en--article.md
└── articles.json
```

The JSON contains metadata for both versions, which I use to append the new entries to my existing `articles.json`.

I decide on the topic, provide the details of what I have tried and the results of any experiments, and review the writing. AI can help with translation, Markdown formatting, and generating article metadata.

By defining the output format up front, I've reduced the need to copy completed text into a series of separate input fields.

I don't have to publish AI-generated text unchanged, either. It is ordinary Markdown, so I can take my time revising it locally.

This workflow has made it easier to separate the tasks AI is good at from the decisions I need to make myself.

I also explained the migration from WordPress and my original reasoning in [Why I Left WordPress and Built My Own Blog Engine, OJapp Blog Kit](https://tips.ojapp.app/en/why-i-built-ojapp-blog-kit/).

## Why I chose not to build a dashboard or database

Blog Kit has no custom publishing dashboard and no database for storing posts.

I like having my writing saved as ordinary files.

Using GitHub means I can look back at previous changes through version history. Keeping the files locally also allows me to switch to a workflow that does not depend on GitHub.

If I want to change hosting providers, I can publish the generated static files elsewhere, making any necessary adjustments to URLs, redirects, and other hosting settings.

Without a CMS dashboard and database in the published site, there is less of that infrastructure to maintain. When I ran my blog on WordPress, I also had to consider theme and plugin updates. With Tips today, my main responsibilities are managing the articles and the build process I developed.

Dependencies, templates, and account security still require attention.

Features such as reader accounts or submitted comments would also require additional services or server-side processing. Blog Kit's basic architecture is designed for a blog where I write and publish the articles.

## What do you want to simplify about your own blog?

I don't think a blog system's simplicity can be measured only by the number of available settings.

For example, removing SEO fields might make configuration shorter. But if that means carrying out separate SEO tasks every time I publish, it makes the overall workflow more complicated.

My priorities are writing articles, taking responsibility for their content, and delivering them to readers. I keep the features that support those goals and move repeatable processing into the build.

With Markdown and JSON as the source files, I can continue evolving the publishing system to suit my writing process.

There are other static site generators available, too. I compared some of the options in [6 Best Free Static Blog Tools in 2026](https://tips.ojapp.app/en/free-static-blog-tools/).

OJapp Blog Kit is available for free. You can find its features and configuration instructions on the [official Blog Kit website](https://blogkit.ojapp.app/en/blogkit/) and in the [README](https://blogkit.ojapp.app/en/readme/).

If you'd like to set up a blog in your browser, you can also start here:

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ojach/blogkit-template)

Writing something and publishing it.

How much unnecessary work can I remove between those two steps?

As someone who built my own blog engine, that is what a simple blogging workflow means to me.
