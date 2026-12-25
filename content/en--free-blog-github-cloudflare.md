When you want to start a free blog, signing up for a hosted blogging service is often the first option that comes to mind.

But you can also create and publish your own blog using GitHub and Cloudflare, without paying for hosting as long as you stay within their free tiers.

I used to run OJapp Tips on WordPress. Today, it runs on OJapp Blog Kit, the static blogging engine I developed myself.

I recently made Blog Kit possible to set up entirely in a browser. You no longer need to install a development environment on your computer to get started, making it easier to run a blog even from a smartphone.

Here's how the system works, what it costs, and how to get your own blog online.

## How you can create and host a blog for free

Publishing a blog requires somewhere to keep your articles and somewhere to deliver pages to readers.

In this setup, different services take care of those jobs.

| Service | Role |
| --- | --- |
| GitHub | Stores and manages articles, images, and configuration files |
| Cloudflare | Generates web pages from the articles and publishes them |
| OJapp Blog Kit | Assembles the articles and configuration into a complete blog |

When you add an article to GitHub, Cloudflare rebuilds and publishes the blog using the updated files. Readers access the finished pages hosted by Cloudflare.

This is called a static website. HTML is generated in advance whenever the site is built, so you do not need to maintain a server that runs PHP or queries a database every time someone opens a page.

Blog Kit is an SSG, or static site generator, designed to create sites in this way.

There are many other SSGs. I covered options including Astro and Hugo in [6 Best Free Static Blog Tools in 2026](https://tips.ojapp.app/en/free-static-blog-tools/).

## Is it really free to run a blog this way?

The basic setup uses GitHub's free plan, Cloudflare's free plan, and Blog Kit, which I distribute for free.

If you start with the `workers.dev` address assigned by Cloudflare, you do not need to buy a domain to launch the blog.

Here is how the costs work as of December 25, 2026.

| Item | Cost or condition |
| --- | --- |
| GitHub | Repositories can be managed on the Free plan |
| Blog Kit | Free |
| Cloudflare static file hosting | No cost or request cap for requests served as static assets |
| Building and publishing | Free within the Workers Builds allowance of 3,000 minutes per month |
| workers.dev address | No domain purchase required |
| Custom domain | Registration and renewal fees apply if you buy a new domain |

Cloudflare Workers also has limits on the number and size of static files. The free plan supports up to 20,000 files per Worker version and 25 MiB per individual file. Check the pricing of any additional paid features you decide to use.

For the current terms and allowances, see [GitHub's plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans), Cloudflare's [static asset billing](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/), [build limits and pricing](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/), and [platform limits](https://developers.cloudflare.com/workers/platform/limits/).

I would start a personal blog on the free address and actually write a few posts before buying a domain. For a serious business website, starting with a custom domain is a sensible way to establish a permanent address from day one. Cloudflare also recommends using a custom domain or route for production beyond personal or hobby projects in its [workers.dev documentation](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/).

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡 You can start with a free address. Buying your own domain is a separate decision!
</div>
</div>

## How to start a free blog with GitHub and Cloudflare

Let's walk through getting the blog online with Blog Kit.

You will need two accounts:

- A [GitHub account](https://github.com/)
- A [Cloudflare account](https://dash.cloudflare.com/)

You can work in a browser on your computer or smartphone. There is no need to install development tools such as Node.js on your device for this setup.

### 1. Start with Deploy to Cloudflare

Here is the actual deployment button for Blog Kit.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ojach/blogkit-template)

If the image does not load, [open the deployment page directly](https://deploy.workers.cloudflare.com/?url=https://github.com/ojach/blogkit-template).

Sign in to Cloudflare and follow the prompts to authorize the GitHub connection. Choose names for the repository and the project you want to create.

The button starts a setup process that copies the Blog Kit source into your own GitHub account and prepares the project to be published on Cloudflare. Cloudflare explains this process in its [Deploy to Cloudflare documentation](https://developers.cloudflare.com/workers/platform/deploy-buttons/).

### 2. Build and publish the blog

In the Cloudflare setup screen, check the following configuration.

| Setting | Value |
| --- | --- |
| Build command | `npm run build` |
| Deploy command | `npm run deploy` |

Start the deployment. When the first build finishes, you can find the blog's public address.

It will look something like this:

```text
https://my-blog.my-account.workers.dev/
```

This is an example. Use the actual address shown in your own Cloudflare dashboard.

Initially, you will see a blog containing sample articles. At this point, you have your own GitHub repository and a public website that readers can visit.

### 3. Set the blog name and public address

Open your GitHub repository and find the file called `site.json`.

Edit the blog name, description, author, public URL, and other settings to suit your own site. For example, the site name and URL could look like this:

```json
{
  "title": "My Everyday Life Blog",
  "url": "https://my-blog.my-account.workers.dev/"
}
```

This is only an excerpt. Keep the existing configuration and change the relevant fields.

Pay particular attention to `url`. Blog Kit uses this value to generate the sitemap and URL information for search engines.

Saving changes to the repository is called committing. When your changes reach the production branch (usually main), Cloudflare automatically builds the site and publishes the updated version.

For more details on site settings and workflows, see the [Blog Kit guide](https://blogkit.ojapp.app/en/guide/).

## How to write and publish articles

Blog Kit does not require a separate blogging dashboard. Article bodies are stored as Markdown text files.

For example, create a file named `hello-blog.md` in the `content/` directory of your GitHub repository.

```md
Today I launched my own blog.

## What I want to write about

- Everyday life
- My hobbies
- Things I learned by trying them myself

I plan to add more posts over time.
```

In Markdown, starting a line with `##` creates a heading, and starting with `-` creates a list item. Once you know a few basics, you can write articles in an ordinary text editor.

The `articles.json` file holds information about articles, such as titles and descriptions. Here is an example for the article above.

```json
{
  "hello-blog": {
    "title": "I've Started a Blog",
    "excerpt": "I'm starting a blog of my own to record my everyday life.",
    "published": "2026-12-25"
  }
}
```

If the file already contains other articles, add this entry without deleting the existing ones. The important part is matching the article key to the Markdown filename.

Once the article and settings reach the production branch and Cloudflare finishes building successfully, the post is published. You do not need to manually upload your finished site from the Cloudflare dashboard every time you update it.

If you spot a typo, edit the file on GitHub and commit the change. Publication takes a little time because Cloudflare is generating the updated pages.

Because new Markdown files can be included in the published site, keep unfinished drafts outside the publishing directory or in your own notes until you are ready. If you choose a public GitHub repository, remember that other people can also see the source files and drafts stored there.

## Can you manage the blog with just a smartphone?

You can open GitHub in a mobile browser and create or edit Markdown files.

Your everyday workflow can be as simple as writing a post on your phone, saving it to GitHub, and checking the published page. Cloudflare runs the code and converts the files into HTML.

When migrating articles from WordPress to Blog Kit, I tried generating the migration files using only a smartphone. It made me realize that updating a blog does not necessarily require a PC when the relevant files can be managed in a browser.

The previous version of Blog Kit already supported mobile updates after the initial configuration. Adding Deploy to Cloudflare made it possible to go through the initial setup in the browser as well. That is the big change.

A computer is still more convenient for detailed design changes or editing many articles at once. You can write daily posts on your phone and use a PC when you need to.

## Benefits and responsibilities of running your own free blog

With a hosted blogging service, you typically work within the features and design options provided by that service.

A GitHub and Cloudflare setup keeps articles, site configuration, and design files in your own repository.

- Customize the page structure and appearance.
- Keep article files outside a hosted blogging platform.
- Use a custom domain and grow the blog as your own website.
- Retain the underlying files if you decide to change hosting providers.

If you want to monetize the site with ads, you can integrate them yourself while following the hosting provider's terms and the advertising service's approval requirements. In this setup, GitHub manages source files and Cloudflare hosts the website. If you use GitHub Pages for hosting instead, its [terms of service](https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features#pages) restrict sites primarily intended to facilitate commercial transactions, among other uses.

A custom domain or free static hosting does not guarantee approval by advertising networks or higher search rankings.

If you want to write using a dedicated CMS dashboard, or need comments and membership features ready to use, a hosted blogging service with those features included may be easier to start with.

Running your own blog also means taking responsibility for your accounts, configuration, and backups. GitHub's revision history is useful, but it is wise to keep another copy of important articles.

## I wanted to make the preparation for blogging easier

One of the reasons I built Blog Kit was to spend more time writing articles. I explained the background in [Why I Left WordPress and Built My Own Blog Engine, OJapp Blog Kit](https://tips.ojapp.app/en/why-i-built-ojapp-blog-kit/).

But even if I reduce the work involved in writing and publishing posts, requiring people to set up several development tools before they can start is still exhausting.

That is why I used GitHub and Cloudflare to make the first setup possible in a browser.

If you are looking for a free blogging platform, consider the option of running your own blog instead of simply signing up for an existing service.

Start with a free address and publish one article. Later, grow it into a website with your own design and domain.

It is your blog. You can make it your own, one step at a time.
