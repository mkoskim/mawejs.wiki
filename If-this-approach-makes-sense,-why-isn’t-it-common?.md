# If this approach makes sense, why isn’t it common?

This is a very good question!

Why did I spend my free time building this? Why build a new editor at all? Haven't I found something to suit my needs already? If many writers work this way, why is there no dominant tool built around this workflow?

And the answer is: I have made MaweJS because there is no tool for me at the market.

But this leads to another question: writers can be coarsely divided to planners, pantsers and plantsers. Plantsers are the vast majority. Still, the marketing caters for planners (Scrivener, yWriter, Manuscript, Novelibre) and pantsers (Word, Notepad, Wordpad). If plantsers are the majority, why don't them have a dedicated writing tool?

The answer is complex.

## I don't like it, but I use it

When I meet a plantser and ask what tool s/he uses, I get the response that it is mostly something like this:

1) "I use word, because structured tools are too heavy for me" - I use Word, because it does not necessarily suit my purposes, but it gets the work done. Fair enough. Many of them - like me - have tried more structured editors, and became to a conclusion that it is just too complex and clumpsy to use. Many of these people already say they are "pantsers", because, you know, Scrivener-type tools are for planners.

2) "I use Scrivener because Word is too light, even if it feels complex" - I use Scrivener, because Word was too little for me, even that Scrivener-type software is far too much. I paid for that software and I have learned to live with that.

## ROI and Marketing

Now, think about it a little. I go to some venture financier, and tell my idea: I am going to make a Wordpad with drag-and-droppable index. That is what MaweJS basically is, at least at surface. I say, that making it will take something like 5 man years, so I ask for half a million to make Wordpad with DnD-index.

Would you give me the money to do that?

Mostly the answer is no.

The thing here is that it is not easy to make an editor, which is unstructured outside, and structured inside. The core difficulty is keeping a tree-structured model while presenting a flat writing surface.

It was really only possible because of SlateJS and ProseMirror -style low level editor components, which do not crash when editing structures. But even with SlateJS, the amount of work to make it really work is unbelievable. Off-the-self SlateJS basically supports the idea, that if you add `<li>` tag, it is surrounded by `<ol>` or `<ul>` tags. It handles wrapping, merging and splitting. But to make it support structured text is totally another level of work, which you can see, if you take a peek to my slatejs folder:

https://github.com/mkoskim/mawejs/tree/master/src/gui/slatejs

“Five man years” is an exaggeration — but even as a part-time project, the effort is significant. I might have developed MaweJS since 2019, but only parttime and only partially. The amount of work is still considerable.

## Word, Googledocs and others

Word-like tools cover a vast amount of everyday writing needs. They are WYSIWYG editors: you write the content and shape the final appearance at the same time. Formatting, layout, styles, templates and export options are central. For companies, students and many writers, this is exactly what is needed.

They are mature, widely supported and deeply integrated into existing workflows. For many people, they are entirely sufficient.

MaweJS? You have an editor which is something like Notepad or Wordpad. You can't tailor the output. It is just plain text. For most, it does not matter, that MaweJS is made for structuring what you write. On the surface, MaweJS feels minimal — closer to a plain writing surface than to a full publishing tool. You cannot fine-tune typography or layout. It does not aim to produce the final formatted manuscript. Its focus is elsewhere.

## Scrivener, yWriter and others

On the other hand, there are plentiful editors for writers. These are mostly structured editors, and close all of them edit the manuscript in a structured way: you create the hierarchy, and edit the leaves. These tools are built around an explicit hierarchy. You define acts, chapters and scenes first, then write inside them.

They work just fine, if you are familiar with the way they produce manuscripts. These tools assume you create the hierarcy, and fill it with the text. If you work that way, they suit you perfectly. For many writers, this clarity is exactly what makes them productive.

They also look very professional with lots of options, and they are generally beyond the needs of everyday writing tasks. They are not marketed to companies, individuals or even scientists as a common writing tool, but a professional writers to produce manuscripts. Most of these market themselves not as a word processing tools, but word management tools.

In marketing sense, these are the tools that are marketed to writers. The implicit marketing message is clear: a professional writer uses a professional tool, not some Notepad or Word to make the manuscript.

## Why are tools like MaweJS so rare?

A tool built for plantser-style writing is difficult to position in the market.

It does not look like a professional publishing environment with visible structure, corkboards and planning panels. Nor does it look like a general-purpose document editor with layout control, templates and formatting tools. On the surface, it appears minimal — almost ordinary.

Its value is not in visual complexity or feature lists, but in an internal model that allows structure to emerge gradually without forcing it in advance. That is not easy to demonstrate in a screenshot, nor easy to summarize in a marketing slogan.

- To an investor, it may look like “Wordpad with a drag-and-drop index.”
- To a planner, it may look underpowered.
- To a pantser, it may look unnecessary.

But for writers who begin with text and only later need structure — and who cannot finish without eventually shaping that structure — the gap is real.

Tools like this are rare not because the workflow does not exist, but because it sits between two clearer categories: presentation-first editors and structure-first manuscript managers. Building something that appears simple while maintaining internal structural integrity is technically demanding, and commercially difficult to frame.