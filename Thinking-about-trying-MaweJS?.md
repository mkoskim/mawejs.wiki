# I could try, but...

You are here because you read the README. You are a bit interested to see, what MaweJS is about, how it really works, and if it suits your purposes or not. You might feel that Word is too limited, and Scrivener is too much. You may prefer starting with just writing, and are looking for a tool that allows you to structure the text later.

This page is meant to give you necessary information about making that decision.

# Getting MaweJS

MaweJS is an independent open-source project distributed directly via GitHub. It is not published through commercial app stores. Because of modern platform requirements (code signing certificates on Windows/macOS and security policies affecting Electron apps on Linux), installation may involve a few manual steps instead of a single “click-and-install” button.

You do not need an account. The application runs locally, and your files stay on your own machine.

## Linux binary

A Linux AppImage binary is included in each release: https://github.com/mkoskim/mawejs/releases

On newer Ubuntu versions, Electron-based AppImages may require the `--no-sandbox` flag due to Chromium security model changes:

    $ mawejs-x.y.z.AppImage --no-sandbox

This is related to Ubuntu’s packaging policies for Chromium and Electron, not to MaweJS specifically.

## Running from sources

To run MaweJS from sources, you need two tools, `npm` and `git`. Check if you have them:

    $ git -v
    $ npm -v

If you don't, install them for your system.

Once you have both tools, clone the repository, install dependencies and run MaweJS:

    $ git clone https://github.com/mkoskim/mawejs.git
    $ cd mawejs
    mawejs$ npm install
    mawejs$ npm run dev

**Linux:** Some newer Ubuntu versions require adjusting the Chromium sandbox permissions. There is a helper target:

    mawejs$ npm run fix

It uses sudo and will ask for your password. Manual commands:

    mawejs$ sudo chown root node_modules/electron/dist/chrome-sandbox
    mawejs$ sudo chmod 4755 node_modules/electron/dist/chrome-sandbox

# First steps

Before importing your own manuscript, it is worth spending a few minutes exploring how MaweJS works with safe example material. The first few steps you could try in any order are:

1. Check out the built-in tutorial/workbook
2. Check out the example files
3. Try out importing text

## Try out the tutorial

MaweJS is shipped with two tutorials, one in English and the other in Finnish. You can access them by clicking the question mark (?) symbol in the top-right corner. This is not only a tutorial, it is also a workbook. It not only shows the basic features, but also contains many “try it yourself” tasks. Try them. The tutorial document is just a normal Mawe file. You can experiment freely. If you break it, simply reload it.

## Example files

MaweJS Git project contains a lot of example files you can load and examine:

https://github.com/mkoskim/mawejs/tree/master/examples

Now note, that these files are not entirely only as for examples, but also for testing purposes, too. The root itself contains some miscellaneous example files used for testing features in various phases. The subdirectories:

* [import/](https://github.com/mkoskim/mawejs/tree/master/examples/import) - this directory contains files to test importing. It contains Mary Shelley's Frankenstein downloaded from [Gutenberg project](https://www.gutenberg.org/ebooks/84), and converted to various formats. It also contains an imported .mawe file, which is compressed. We will come back to importing later.

* [invalid/](https://github.com/mkoskim/mawejs/tree/master/examples/invalid) - this directory contains files, which are invalid mawe files. These are for testing purposes. Except to see errors if you try to load them.

* [issue/](https://github.com/mkoskim/mawejs/tree/master/examples/issue) - issue folder contains test files needed to fix some issues. Very, very specific files.

* [migration/](https://github.com/mkoskim/mawejs/tree/master/examples/migration) - this folder contains different versions of .mawe files. It is used to test migration chain. MaweJS must always be able to read all the formats, because I have hundreds of files on my disk, and they are various format versions. So, I always keep sure, that MaweJS can read older file formats.

* [performance/](https://github.com/mkoskim/mawejs/tree/master/examples/performance) - performance/ folder contains files that are used to test the editor performance. These are deliberately large files, and difficult in many other ways for the editor to handle.

* [tutorial/](https://github.com/mkoskim/mawejs/tree/master/examples/tutorial) - here are the files which you can access from help menu.

## Peek inside!

You can load examples to MaweJS and see what happens. But do not only do that, but take a look inside the files, too!

For example, take a look inside "Lorem30k.mawe" file: https://github.com/mkoskim/mawejs/blob/master/examples/Lorem30k.mawe

This is mawe version 2 file and the current version is 6. You can also see, that the XML is outputted in human readable form. Load it in your preferred text editor to examine it more. Even if MaweJS did not exist, the textual content could still be extracted from the file.

# Importing files

How do you bring texts from other source to MaweJS?

By importing them. Import is a technical term that means to bring in non-native formats to a software. With MaweJS it means bringing non-mawe files to an editor.

Now the simplest way to bring text to MaweJS is just copy-paste. Just mark some text in some other editor or browser, copy it, and paste it to MaweJS. By all means, try that first! For example, load the tutorial, and paste text from browser to it.

That works, but it is bit inefficient for large text blocks. In file menu, MaweJS has two options:

1. "Import file..." - with this, you choose a file to be imported. The current supported formats are plain text and office formats (.doc, .docx).
2. "Import From Clipboard" - for formats not yet supported by MaweJS, this is a choice. Select all in your editor, copy it to clipboard and choose this import method.

The next thing that happens is that MaweJS opens an import dialog.

<img alt="image" src="https://github.com/user-attachments/assets/601504d2-6f6f-49f3-a89f-4ccc2075190b" />

What you should pay attention to is the selections at the right hand: act, chapter and scene prefixes.

If these fields are empty, the text will be imported as one large scene, and you need to do the splitting manually.

But if the file you are importing in has some prefix for act, chapter and scene level headers, tell them here. For example: Frankenstein text file has named the chapters like "Chapter 1", "Chapter 2" and so on. Give chapter prefix e.g. "chapter", and import tool will automatically split the text to chapters. Note: Frankenstein text also uses word "Letter" at the beginning of the text. You need to split them manually.

So, if the text you are importing has some kind of prefix to the elements like act/part (many times "part"), chapter (many times "chapter") and scene (many times a separator like "* * *"), give them here in import dialog. You will see the effect at the left-hand index, if the prefix you gave is working. When it is working, the index looks right.

Try first this. Try first importing with "examples/import/Frankenstein.txt", and try then to import from clipboard.

# Ready to try it out?

You have now tried basic features. But is this editor really for me?

For that purpose, you need some of your unfinished: an idea you have sketched, an unfinished story - something that is not ready yet. MaweJS is designed for drafting, restructuring and finishing a story — not for archiving a completed one. If your text is already complete and requires no further editing, you probably will not benefit much from using it. To see if MaweJS really works for you, take something unfinished and give like one week to try to get it finished. Whether you finish the draft or not, you will know if the editor supports your way of working.

## Preparations

A small amount of preparation can make the import much smoother. That means that it is best to prepare your draft (or its export) suitable for importing. So, configure the editor you are using to place textual markers for different text styles, as MaweJS imports work on them.

Most importantly this means adding some sort of prefix to your act, chapter and scene breaks, if you don't have them already. The details depend heavily on the editor you are using. For example, Word and Google Docs give you some options to give prefixes for headings, and use them.

The next step is to try to import the text, either from exported file or from clipboard. Once you see in MaweJS's import dialog that the prefixes are working, press import.

Once you have imported your text, save it as a .mawe file. You don't have to worry anything else at the moment. Notice that this does not do anything for your existing draft. You can keep your original draft as it is. You just try out if you can make a good starting point for MaweJS.

## Start working

Once you got your draft to MaweJS, the real work starts. MaweJS headers are breaks, and more specifically named breaks - breaks that have description what is under them. When you import your draft, the header most probably don't tell anything about the content of the scene, chapter or act, and you need to add that information.

The good thing here is that you don't have to make it all at once. Start with the parts that you are struggling. Give the scenes some description what is happening there: "Albert meets Anna", "Anna and Albert start to fight". Once you do that, you see that the index starts to populate with more meaningful entries.

Be aware, that these names are just only for you, they are not (usually) exported to the draft! They are just telling you what happens inside that scene, chapter or act! These names are for you, not for the reader. They are working labels. They help you see the structure at a glance.

I stress this: you don't have to do this for all scenes, chapters and acts at once! Just do it for the parts you are working at. Leave everything else later!

## The work process

Once you have started to work, become familiar with the tools MaweJS gives to your possession. Split, merge and reorganize. Check what you have from the Story Arc view. Mark unfinished parts with "missing text" style. Write comments. I usually work so that I first write some description what should happen here. Then I mark it unfinished ("missing text"). Once I write the scene, I mark the previous one as comment scene. When the part is finished, I drag-and-drop the comments to "Cuts" section.

# One week behind

After a week, you probably have a realistic impression of whether MaweJS supports your way of working.

## It was not for me

After a week, you say, that this editor was not for me. It didn't help me to accomplish anything. What should I do?

1. If you haven't made any progress, you just remove the editor and the .mawe file.
2. If you made some progress, but not enough for you, you export the draft you got, and load it in the editor that suits better for you. You can do this in the export view.
3. If you have something in the storybook, you can export that, too, and you can "select all - copy - paste" everything from the Cuts section to another editor.

Your original imported file remains untouched. Nothing is lost.

Still, I bet that you will be missing several features afterwards:

* Drag-and-droppable index: After MaweJS, you will never be the same. You miss it in Word, Googledocs and everywhere.
* Folding: Whenever you are later working with Word, Googledocs or anything, you will miss the folding feature. I guarantee you that.
* Metatext within a text: You will miss this feature, to be able to write comments and such within the text.

If you miss them hard enough, you give MaweJS another try. If not, that is OK, too.

## I really like it, but...

You found out that yes, really, this is the way I could get my stories done. But you are still unsure, because trusting your 100,000 word novel projects to a tool you have used for a week feels insecure. Here are some things to help you with that decision.

### MaweJS will be quite stable

It is true, that some development versions will crash. But they are development versions, not releases. The editor is in daily use for real projects. I use MaweJS to write my stories, it can't be unusable for a long time. I cannot afford to break the tool I use.

At the moment, MaweJS release cycle is slow, because the features it has work on daily basis, and there is no need to make a new release. Approximately ten latest releases (0.12.0 - 0.22.0) are more about some internal work or some niche UI modifications than bug fixes.

### You can always get your text out

You can always export your draft and storybook to RTF and load it to another editor. You can always "select all - copy - paste" the text to another editor.

### MaweJS will always load older file formats

This is just absolutely crucial feature to me. I have so many different version files in my disk, that there is no option, that MaweJS would not read them. Backward compatibility is a design requirement.

### XML as a long-term fallback

XML is standard file format, and there are numerous tools to operate with them. It takes one line of Python or JavaScript code to read it in. The single line used in MaweJS is here:

https://github.com/mkoskim/mawejs/blob/master/src/document/xmljs/load.js#L66

As MaweJS saves XML in human readable format, you can use it just as that. But if you want something fancier, there are lots of tools to process it.