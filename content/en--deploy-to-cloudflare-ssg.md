When you publish a web tool or a static site generator on GitHub, one surprisingly difficult part is getting people started with it.

I developed OJapp Blog Kit to let people run a blog by writing Markdown. But its original setup instructions introduced Node.js, npm, GitHub, and Cloudflare before users could even publish their first article. That is a lot to learn when all you want to do is start writing.

I recently added Cloudflare's Deploy to Cloudflare button to the project.

The underlying blog engine remains the same, while repository creation, the initial build, and deployment are now part of a single onboarding flow. Here is how I configured it, using the actual Blog Kit setup as an example.

## What is Deploy to Cloudflare?

Deploy to Cloudflare provides a way to launch an application from a public GitHub or GitLab repository in your own Cloudflare account.

This is the button I added to OJapp Blog Kit:

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ojach/blogkit-template)

The button opens a setup flow where you can connect GitHub to Cloudflare and configure your project. A copy of the application's source is created in your own GitHub account, and Cloudflare builds and deploys it.

In other words, you can start with a developer's template and end up with a website you manage yourself.

Although this is often called one-click deployment, the initial setup still involves signing in, granting access, and reviewing settings. Think of the button as a single entry point for the entire onboarding process.

Cloudflare explains the feature in its [Deploy to Cloudflare buttons documentation](https://developers.cloudflare.com/workers/platform/deploy-buttons/).

## Why I changed the Blog Kit setup process

The previous README described how to install Node.js and dependencies locally, build the blog, or connect a GitHub repository to Cloudflare Pages.

Once Git integration was configured, Pages already supported automatic deployment when changes were pushed. The problem was the work required to reach that point.

I spend a lot of time developing in VS Code, so running npm commands feels entirely normal to me.

But not everyone who wants to start a blog is a developer. By the time someone has worked through the instructions for setting up a local environment, they might have lost the motivation to write their first post.

Here is what changed in the recommended setup:

| Step | Previous Pages setup | New Workers setup |
| --- | --- | --- |
| Repository | Create and prepare it from the template | Created during onboarding |
| Cloudflare connection | Create a project and connect Git | Configure through the button |
| Build | Locally or on Cloudflare | On Cloudflare |
| Hosting | Cloudflare Pages | Workers Static Assets |
| Publishing updates | Push changes to GitHub | Push changes to GitHub |

Managing posts after deployment works just as before. Most of the changes concern the very first step.

For the background behind the blog engine, see [Why I Left WordPress and Built My Own Blog Engine, OJapp Blog Kit](https://tips.ojapp.app/en/why-i-built-ojapp-blog-kit/).

## Moving from Cloudflare Pages to Workers Static Assets

I changed the recommended deployment target for the public template from Cloudflare Pages to Cloudflare Workers Static Assets.

The reason is straightforward: the Deploy to Cloudflare button supports Workers applications. It does not deploy existing Pages projects.

When you hear "Workers," you might picture a JavaScript application that runs code on every request.

Workers Static Assets can serve prebuilt HTML, CSS, JavaScript, images, and other files directly. A project that serves only static files does not even need its own Worker script.

Blog Kit already generates article pages, a sitemap, RSS feeds, OGP images, and other files at build time. Everything goes into the `dist/` directory. All I needed was to configure Workers to serve that output.

Cloudflare's [guide to static site generation and custom 404 pages](https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/) explains the relevant hosting behavior.

## Configure build and deployment commands in package.json

Here is the relevant portion of Blog Kit's actual `package.json`.

```json
{
  "scripts": {
    "build": "node scripts/build.js",
    "deploy": "npx wrangler deploy"
  },
  "engines": {
    "node": ">=20"
  }
}
```

The `npm run build` command executes the same Blog Kit build script used before. It reads Markdown and JSON files and generates the files to publish.

The `npm run deploy` command uses Wrangler, Cloudflare's command-line tool, to deploy the generated output.

Keeping these two responsibilities separate is important:

- Build: Generate static files from the articles.
- Deploy: Publish those files to Cloudflare.

In Cloudflare, configure `npm run build` as the build command and `npm run deploy` as the deployment command.

Cloudflare's build environment runs these operations, so users do not need to install Node.js on their own computer or phone.

The JSON above is an excerpt. Keep the existing dependencies and other settings in your original `package.json`. If you use a different static site generator, use its corresponding build command.

## Configure static file hosting with wrangler.jsonc

This is the `wrangler.jsonc` I use for Blog Kit.

```jsonc
{
  "name": "blog",
  "compatibility_date": "2026-12-20",
  "assets": {
    "directory": "./dist",
    "html_handling": "force-trailing-slash",
    "not_found_handling": "404-page"
  }
}
```

That is the entire configuration.

The `name` field identifies the Worker. Make sure the deployed project's name matches the Wrangler configuration. Choose a compatibility date appropriate for your project.

### assets.directory

The `directory` field points to the generated output of the static site generator. For Blog Kit, that is `./dist`.

If another generator writes to `public/` or `_site/`, configure the corresponding directory instead.

### html_handling

I use `force-trailing-slash` to standardize HTML page URLs with a trailing slash.

Blog Kit generates articles using directory-based output, so an article URL follows a pattern such as `/article-name/`. Aligning the hosting behavior with this URL structure makes links easier to manage.

### not_found_handling

The `404-page` setting allows the hosting layer to serve a custom not-found page with an HTTP 404 status.

A blog gives every article its own URL, so missing pages should return the correct status. Include a `404.html` file in your generated output if you want to provide a custom error page.

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡 For a static site, just point Workers at the directory containing your generated files!
</div>
</div>

## Add the Deploy to Cloudflare button to your README or website

Once the configuration is ready, use the URL of your public repository to construct the following Markdown.

This is the actual code used for OJapp Blog Kit:

```md
[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ojach/blogkit-template)
```

It is simply a linked image in Markdown. You can place it in a GitHub README, a blog post, or documentation that supports Markdown.

The equivalent HTML is:

```html
<a href="https://deploy.workers.cloudflare.com/?url=https://github.com/ojach/blogkit-template">
  <img src="https://deploy.workers.cloudflare.com/button" alt="Deploy to Cloudflare">
</a>
```

For another project, replace the repository URL after `url=` with your own. The source repository must be public.

The button itself does not run a build. The repository it points to must already contain the configuration and commands required to build and deploy the application.

## From clicking the button to publishing a blog

Users need a GitHub account and a Cloudflare account. This is the new Blog Kit onboarding flow:

1. Click the Deploy to Cloudflare button.
2. Sign in to Cloudflare and authorize the GitHub connection.
3. Configure the repository name and Worker project name.
4. Check that the build command is `npm run build` and the deploy command is `npm run deploy`.
5. Start the deployment and wait for the initial build and publication.
6. Open the generated URL to check the blog.

At this point, your own GitHub repository and Cloudflare hosting environment have been created. Subsequent changes pushed to the production branch trigger builds and deployments through Workers Builds.

See the [Workers Builds configuration guide](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/) for more details.

You can also edit files on GitHub through a smartphone browser. Once the initial setup is complete, it is possible to run the blog without maintaining a local development environment.

## Update the site.json URL after the initial deployment

There is one Blog Kit-specific step that you should not forget.

When you deploy the template, `site.json` initially contains a placeholder URL. Once the publication URL is assigned, edit the `url` field in your own repository's `site.json`.

```json
{
  "url": "https://your-blog.example.workers.dev/"
}
```

This is an illustrative URL. Use your actual assigned address and keep the other configuration fields intact. You can also update the blog name, description, author name, and other site settings.

Blog Kit uses this URL to generate canonical links, sitemap URLs, and OGP information. A page can look perfectly fine in the browser while those generated URLs still point to the original placeholder.

The same principle applies when you connect a custom domain later. Change `site.json` to match the new public address and rebuild the site.

## Rethinking how people get started with a static site generator

What I found most interesting about this change was how much easier I could make the setup without having to redesign the actual writing workflow.

Blog Kit still generates static files at build time. It does not need to generate HTML dynamically on every request just because it runs on Cloudflare Workers. The existing options for hosting it on GitHub Pages or Cloudflare Pages remain available.

I also covered other choices in [6 Best Free Static Blog Tools in 2026](https://tips.ojapp.app/en/free-static-blog-tools/). The same deployment approach may suit other static site generators once their output directories and build commands are configured appropriately.

As an indie developer, I have come to think that the way people first start using a web tool deserves as much attention as its features.

After all, it would be a shame to build a blog engine specifically to make writing easier and then make it difficult to install.

With Deploy to Cloudflare, users keep the source in their own repository and host it through their own Cloudflare account, while the onboarding process becomes much shorter.

You can find the updated setup in the README of the [public OJapp Blog Kit template](https://github.com/ojach/blogkit-template).
