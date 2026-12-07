---
title: "Docs & Slides Translator: Keeps Formatting"
layout: app
---

# Docs & Slides Translator: Keeps Formatting

Docs & Slides Translator: Keeps Formatting is a free Google Docs™ and Google Slides™ add-on by TrueRows. Its purpose is simple: it translates the document or presentation you have open into another language, in place, so your layout and formatting stay as they were.

## What it is for

You have a document or a slide deck in one language and need it in another. The add-on replaces the text where it stands, so your slides keep their layout and your document keeps its styles. Bold, italics, colours, fonts, sizes and links stay with the words they belong to, even when the translation puts those words in a different order.

- **In Google Slides:** every slide or only the slides you select, speaker notes, tables, grouped shapes and text boxes. Or add a translated copy after each slide for a bilingual deck.
- **In Google Docs:** the body, headers, footers, footnotes, tables, lists and every tab, or only the paragraphs you select.
- **134 languages**, with the source language detected for you, and a "don't translate" list that keeps names, brands and product terms as written.
- **Long files:** work is done in short steps with a progress bar. If Google's daily translation limit for your account is reached, the add-on saves its place and you can continue later.

![A translated slide deck](screenshot-1-deck.png)

![A translated document](screenshot-2-doc.png)

![A bilingual deck](screenshot-3-bilingual.png)

## How to use it

1. Open your document or presentation, then **Extensions › Docs & Slides Translator: Keeps Formatting › Translate document**.
2. Choose the target language and what to translate.
3. Press the translate button and wait for the progress bar to finish.

To undo a translation, use File › Version history. Translations are automatic: read them before you rely on them.

## What it accesses, and why

The add-on asks Google for three permissions and nothing else:

- **See, edit, create and delete only the document it is used in** (`documents.currentonly`): to read the text and formatting of the open document and write the translation back into it.
- **See, edit, create and delete only the presentation it is used in** (`presentations.currentonly`): to read the text and formatting of the open presentation, write the translation back into it, and add copies of slides to it when you ask for a bilingual deck.
- **Display and run third-party web content in prompts and sidebars inside Google applications** (`script.container.ui`): to show its own sidebar inside Google Docs and Google Slides.

It cannot open your other files, your Drive, your email or your profile. Translation is done by Google's own translation service inside Apps Script (LanguageApp), under your Google account. The add-on makes no other network requests, and no text is sent to TrueRows or to any other company. There is no TrueRows server.

## Privacy, terms and contact

- [Privacy policy](/privacy/docs-translator/)
- [Terms of use](/privacy/docs-translator/#terms-of-use)
- Support: truerows@hobbyhack.net

Google Docs™ and Google Slides™ are trademarks of Google LLC. Docs & Slides Translator: Keeps Formatting is made by TrueRows and is not affiliated with Google.
