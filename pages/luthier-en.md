---
layout: default
title: "Luthier: an offline book reader for language learners"
description: "Luthier is a free, open-source book reader for Mac, iPad, and iPhone designed for learning a language through reading. Look up words inline, mark how well you know them, and sync through your own iCloud Drive."
keywords: Luthier, language learning, reading, extensive reading, Lute, Mac, iPad, iPhone
permalink: /luthier/en/
lang: en
stylesheet: /css/luthier.css
share_image: /images/luthier/share.jpg
alternates:
  - lang: zh-CN
    url: /luthier/
  - lang: en
    url: /luthier/en/
---
<article markdown="1">
<div class="luthier-head">
  <img src="{{ '/images/luthier/icon.webp' | relative_url }}" alt="">
  <div>
    <h1>Luthier</h1>
    <p>An offline book reader for learning a language through reading · <a href="{{ '/luthier/' | relative_url }}" lang="zh-CN">中文</a></p>
  </div>
</div>

If you already know the basics of a language and want to start reading real books, stopping to switch to a dictionary every few lines gets old fast. Luthier is built for that stage.

It is a free, open-source reader for Mac, iPad, and iPhone. When you come across a word you don't know, tap it to see what it means right on the page. Mark how well you know it, and it will show up in that color the next time you meet it. There is no account to create, no subscription, and it works offline.

<p class="luthier-get">
  <a class="luthier-button" href="https://github.com/Xiao-La/Luthier/releases/latest">Download Luthier</a>
  <small>Free and open source (MIT). Requires macOS 15, iOS 18, or iPadOS 18 and later.</small>
</p>

<figure>
  <img src="{{ '/images/luthier/panel.webp' | relative_url }}" alt="A page of Alice in Wonderland with the word curiosity looked up" loading="lazy">
</figure>

## Why learn by reading

Compared to drilling word lists, picking up vocabulary from a book you actually want to read tends to feel much less like a chore. In a book, the same word often comes back a few pages later in a new sentence, and after seeing it a few times in context you simply start to remember it. Being able to check what a word means without losing your place also helps you learn [noticeably more](https://doi.org/10.1017/S0272263119000688) as you go.

So Luthier isn't a flashcard app. It tries to do one thing well: let you glance at the meaning and read on.

<figure class="luthier-phones">
  <img src="{{ '/images/luthier/phone.webp' | relative_url }}" alt="A page on a phone" loading="lazy">
  <img src="{{ '/images/luthier/phone-word.webp' | relative_url }}" alt="The word peeped looked up on a phone" loading="lazy">
</figure>

## You can also

- Look up English words offline. Luthier comes with an English dictionary (with both English and Chinese definitions) and automatically picks up anything installed in Apple's Dictionary app.
- Let it handle word forms for you. Mark *peep* once, and *peeped* follows when you run into it later.
- See which unknown words show up most often in a book, and export words to Anki along with the sentences they came from.
- Sync your books, reading progress, and vocabulary across Mac, iPad, and iPhone through your own iCloud Drive folder. Your data stays on your devices and in your iCloud, with no other server in between.

It works for other languages too. Common ones like French, German, Spanish, Italian, Japanese, and Korean have free offline dictionaries you can download in the app, and any other language can use Wiktionary or a dictionary website you add.

## Install

**Mac**: [Download](https://github.com/Xiao-La/Luthier/releases/latest) the `.dmg` file, open it, and drag Luthier to Applications. Because the app isn't notarized by Apple, macOS will block it the first time you open it. Dismiss the warning, go to Privacy & Security in System Settings, scroll to the bottom, and click Open Anyway. After that, it opens normally.

**iPhone and iPad**: Luthier isn't on the App Store, so it has to be signed with your own Apple ID. The [README](https://github.com/Xiao-La/Luthier#iphone-and-ipad) explains how to set that up.

---

The idea and the name come from the open-source project [Lute](https://github.com/LuteOrg/lute-v3). If you have used Lute before, you can bring your books and words straight over. Questions, bug reports, and ideas are always welcome on [GitHub](https://github.com/Xiao-La/Luthier/issues).
</article>
