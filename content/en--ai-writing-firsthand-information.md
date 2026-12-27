Sometimes an AI-assisted article reads beautifully, yet I find myself wondering why anyone would need to read my particular version of it.

If all I offer is a rearrangement of information anyone can find, it is difficult to give readers a reason to visit my blog.

I develop PWAs and web applications, and I write about the behavior and experimental results I encounter on OJapp Tips. AI helps me organize and translate my articles.

Before asking it to write, I produce my own material.

Here is how I collect firsthand information and turn it into an article, using a real experiment as an example.

## What counts as firsthand information in an AI-assisted article?

Primary information comes from direct observations, research you conduct yourself, or material published by the original source.

Imagine writing about PWA home screen icons. The information you collect might fall into these categories:

| Information | Type |
| --- | --- |
| An icon remained unchanged on my own iPhone | My device test |
| Implementation details or specifications from a browser developer | Primary source documentation |
| Test results described on someone else's blog | Referenced third-party information |
| A possible reason inferred from test results | My interpretation or hypothesis |

I especially want to include what I have observed and what I learned from it.

Official documentation matters when checking technical specifications. But if AI simply reorganizes information already available in that documentation, the finished article may offer few new insights.

A test of my own can give the article additional value.

## Start with one question that readers might search for

When gathering original material, I do not begin by aiming to write a long article.

A question that arises during development is often the starting point.

For example, if you change a PWA icon, will the icons of already installed apps update automatically?

The questions a reader might want answered are concrete:

- When will the home screen icon change?
- Does the behavior differ on iPhone and Android?
- What should I do to make the new icon appear?

I think about search intent in terms of the questions someone would search for to solve that problem.

An experiment directed at those questions adds more substance than a personal anecdote unrelated to what the reader needs.

## Record what you actually did

One of my Tips experiments involved changing a PWA icon and leaving the installed apps untouched on smartphones for a month.

I replaced the OJapp icon with the OJapp PRO image while keeping the Manifest's app identity field, `id`, unchanged.

Here are the observations:

| Test condition | Observed result |
| --- | --- |
| Left the iPhone and Android installations unopened for a month | The original icon remained |
| Opened the apps repeatedly afterward | The original icon remained |
| Removed the old entry and added the page to the home screen again | The new icon appeared |
| Opened the installed PWA on PC | An update prompt allowed me to update it |

These are results from an experiment I actually conducted. I documented it in [Do PWA Icons Update Automatically? A One-Month iPhone and Android Test](https://tips.ojapp.app/en/pwa-icon-update-one-month-test/).

Simply asking AI whether PWA icons update automatically cannot produce these experimental results.

Even for the same kind of icon change, different devices, installation methods, or configuration changes may yield different outcomes. Documenting the conditions helps readers understand how to check the behavior in their own environment.

### Your notes do not have to sound like finished prose

When I use AI, I don't need to turn my observations into polished writing immediately.

Notes such as these are enough to communicate the experiment:

```text
Question: Does a PWA icon update by itself?
Changed: icon image
Unchanged: Manifest id
Test: left iPhone and Android apps unopened for one month
Result: both retained the original icon
Launched repeatedly: no change
Removed and re-added: new icon appeared
PC: update prompt appeared and update was possible
```

This is an example of notes reconstructed from the existing experiment.

When preparing a real article, also record OS and browser versions when known, dates, test code, and screenshots. These help someone else reproduce the conditions.

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">Appin</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡 You can polish the writing later, but you cannot invent experimental results you never observed!
</div>
</div>

## Separate observations from assumptions when briefing AI

Once my notes are ready, I ask AI to organize them into an article for readers.

One thing to watch for is that, while trying to make the prose flow naturally, AI may present an unconfirmed explanation as if it were established fact.

In the icon experiment, the existing smartphone icons did not update. That is an observation. The experiment alone does not tell me exactly how the OS or browser implements its internal update process.

I find instructions like the following useful:

```text
Write an article based on the supplied test notes.

Reader's question:
Do installed PWA icons update automatically?

Main finding:
Existing smartphone icons did not change.
The new icon appeared after adding the page again.
On PC, the update prompt allowed an update.

Writing requirements:
- Preserve the observed results.
- Do not add conditions that were never tested.
- Keep possible explanations separate from facts.
- Cite sources when explaining official specifications.
- Explain what readers can actually do.
```

AI can organize conclusions, build comparison tables, and structure headings from those notes.

Providing the answer and its supporting evidence first helps prevent the article from becoming another collection of generic claims.

## Adding primary information is different from adding more anecdotes

Original information does not have to be a long personal story.

Depending on the topic, even a short record of one of these things may be useful:

- A difference between documentation and observed behavior.
- What changed after modifying a single setting.
- Approaches that failed and the one that solved the problem.
- Measurements or differences you observed yourself.

Instead of making the tone sound human or inserting an artificial failure story, focus on adding new information that helps answer the reader's question.

Google's [guidance on generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content/) recognizes AI's value for research and structuring original material. It also explains that generating many pages without providing additional value may violate its spam policies.

Its [guidance on helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) includes questions about original information, research, and firsthand experience.

E-E-A-T is not one direct ranking factor. Original research cannot guarantee higher rankings either.

For me, firsthand information is evidence that lets readers trust an answer, rather than decoration added for search engines.

## Return to the original question before publishing

When AI has finished drafting, I check whether the article answers the question I started with.

In the icon example, will readers know what to do when the existing icon on their home screen fails to change?

Useful articles provide the conditions, observed results, and practical next steps. Where a device or possible explanation was not tested, make the limits clear.

SEO also involves improving articles based on actual search data. Whether the article performs better in search has to be evaluated after publication.

I discussed the broader problem in [Why AI-Generated SEO Articles Don't Rank — And How to Fix It](https://tips.ojapp.app/en/ai-seo-2/).

Before wondering what to ask AI to write, think about what you can bring to the article yourself.

For me, experimenting during development and writing blog articles have become closely connected.

Every new discovery provides material for another article. That is one of the things I enjoy most about blogging with AI.
