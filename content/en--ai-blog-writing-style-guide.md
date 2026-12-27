Do you find yourself repeatedly telling AI to use a natural tone, follow the same style, or leave out an explanation you already asked it not to include?

While making articles for OJapp Tips with AI, I noticed how much time I spent repeating instructions. The style varied between posts, and the Markdown or JSON output sometimes differed from what I needed.

So I started collecting the blog's writing rules in a single Markdown file.

I call it `writing-style.md`. It documents the writing style and delivery requirements for Tips.

Here is how I approach that document and how you can create a reusable writing guide for your own AI-assisted blog.

## Separate reusable writing rules from each article's prompt

When using AI to write a blog post, there are two broad kinds of information to communicate.

The first is specific to the article: the subject, reader's question, experimental results, and your own opinion.

The second consists of rules that apply across the blog: tone, headings, article metadata, and output format.

| Instructions that change with each article | Rules shared across the blog |
| --- | --- |
| Topic | Tone of voice |
| Reader's question | Treatment of facts and assumptions |
| Test results or experience | Markdown conventions |
| Main conclusion | Delivery format |
| Specific requirements | Title and summary rules |

Mixing everything into every prompt makes it easier to lose track of what you forgot to explain.

I keep the shared instructions in a separate file and add the information specific to each new article. In an environment where AI can read the file, I can reuse it for subsequent assignments.

Think of this as separating the source material from the publishing conventions.

## What should go into writing-style.md?

I focus on four main areas.

### 1. The blog's perspective and tone

Tips is a technical blog where an independent developer shares things he has tried and conclusions he has reached.

I want articles to sound like explanations from a developer who has actually worked with the subject.

For example, a shared style guide might contain:

```md
## Writing style

- Use a clear, conversational tone.
- Explain firsthand observations and conclusions directly.
- Avoid overly formal phrasing and unnecessary preambles.
- Avoid defensive qualifications that serve no purpose.
- Choose an appropriate structure for each article.
```

This is a simplified example based on my actual Tips writing guide.

One thing I particularly noticed was AI's tendency to repeatedly write unnecessary diplomatic disclaimers, such as saying that another approach is not necessarily bad.

When I am describing a method I chose based on my own testing, I want to explain my reasoning directly. Unnecessary qualifications can dilute the conclusion.

### 2. Rules for facts and firsthand experience

Even when AI writes in my voice, I don't want it to describe experiences I never had.

My writing guide therefore includes rules about preserving the boundaries of confirmed information.

```md
## Facts and evidence

- Describe only things actually tested as personal experience.
- Distinguish official specifications from device test results.
- Do not present assumptions as confirmed facts.
- Do not invent missing details.
- Verify and link necessary sources.
```

For example, if I tested a feature on iPhone, presenting Android as having the same observed behavior would change the meaning of the article.

AI can organize the prose and structure. The actual experimental findings must come from me.

I discussed this principle in [Why AI-Generated SEO Articles Don't Rank — And How to Fix It](https://tips.ojapp.app/en/ai-seo-2/).

### 3. Rules for structure and summaries

For SEO, the reader's question needs to remain at the center of the article.

On Tips, I try to establish one main search intent per article. Other themes can be covered through relevant links when appropriate.

However, I don't require the same number of headings every time, or a fixed structure of introduction, advantages, disadvantages, and conclusion.

For a test report, it may feel more natural to describe the problem, the experiment, and the result.

Tips also has a one-minute summary above each article. The summary gives readers the answer first, while the article explains the reasons and the investigation behind it.

```md
## Article structure

- Focus on one main search intent.
- Choose headings that fit the subject.
- Avoid unnecessary introductions or summaries.
- Start the short summary with the answer.
- Explain evidence and examples in the article.
```

The shared principle is what the reader should take away. Leaving the precise structure flexible makes each article more interesting.

### 4. Specify the output format

This has become an especially important part of my workflow.

Tips runs on OJapp Blog Kit, my own static blog engine. Article bodies are Markdown files, and article information is stored in JSON.

When I ask AI for an article, I therefore request files ready to use in my publishing workflow:

```text
article.zip
├── article.md
├── en--article.md
└── articles.json
```

The ZIP contains the Japanese and English Markdown files and shared metadata for the two articles. I append the entries to my existing JSON file.

The output rules specify that the article body should not contain an H1 because Blog Kit displays the title itself, that article links must refer to existing URLs, and that the JSON must have valid syntax.

The guide also covers limits for summaries and the available categories.

Receiving files directly makes it easier to avoid formatting problems caused by copying Markdown out of the chat. I open and review the files before adding them to the blog.

I described why I built this system in [Why I Left WordPress and Built My Own Blog Engine, OJapp Blog Kit](https://tips.ojapp.app/en/why-i-built-ojapp-blog-kit/).

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡 Specify not only how the article should read but also which files you want to receive!
</div>
</div>

## Does a longer writing guide produce better results?

Once you start building a guide, it is tempting to add a rule for every problem you encounter.

I have revised my guide many times, but I don't want important requirements to get lost in long explanations.

Adding an exception for every one-off problem can push the writing toward rigid rule-following instead of the article's subject.

Keep the requirements that genuinely matter across articles in the reusable guide. Communicate one-off requirements with the relevant assignment.

For instance, decide whether a particular experimental article needs a comparison table when preparing that article. Requiring a table in every post can make even unrelated articles feel formulaic.

I separate editorial principles from file specifications when revising my guide. I want flexibility in how articles are written and precision in how files are delivered.

## How do I brief AI on a new article?

Once the shared guide is ready, describe what the new article needs to communicate.

For a device test, the prompt could look like this:

```text
Please write the article according to the attached writing-style.md.

Topic:
Do the icons of installed PWAs update automatically?

Reader's question:
Why might an old icon remain after changing the Manifest image?

Source material:
Attached test notes, screenshots, and official documentation.

What the article should explain:
Observed differences before and after the change,
and practical steps for refreshing a home screen icon.
```

Supply the relevant source material along with the brief. AI now has both the shared rules and the information specific to the article.

Saving a guide does not automatically make it available to every AI session. Attach it, make it available as project reference material, or otherwise provide it in the environment you use, and ask AI to consult it.

Keep confidential files, API keys, and other material that is unnecessary for the article out of the brief.

## Review the article and output before publishing

When the files are ready, I check things such as:

- Did the article preserve the experimental results I supplied?
- Do the conclusion and title match the reader's question?
- Are there incorrect claims or nonexistent URLs?
- Do the Japanese and English versions communicate the same meaning?
- Is the Markdown and JSON syntax valid?

A style guide helps produce output closer to what I need. It does not automatically make the information correct.

Google's [guidance on generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content/) emphasizes manually fact-checking and reviewing generated content and metadata for accuracy and quality before publication.

On Tips, I still revise AI-produced Markdown, and I sometimes change the direction of the writing before publishing.

If I discover a recurring issue after publication, I can improve the article and update the shared rule to address it in later work.

That is how I gradually refine my blog's writing process.

## Teach AI how your blog works

A writing style guide is ordinary text that can move with you even if the AI system you use changes.

Instead of explaining the blog from scratch whenever you start a new post, document its perspective, editorial rules, and publication workflow in a reusable file.

Then focus your attention on what you want the new article to communicate.

Having AI write an article is no longer unusual.

What matters to me is that, even with AI doing part of the work, my blog continues to develop its own identity over time.

That is why I keep updating `writing-style.md`.
