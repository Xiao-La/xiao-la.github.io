---
layout: default
title: "Luthier：读外语原著的免费阅读器"
description: "Luthier 是一个运行在 Mac、iPad 和 iPhone 上的免费开源阅读器，用来边读外语原著边查生词、记录掌握程度，支持离线查词、iCloud 同步和导出到 Anki。"
keywords: Luthier, 英文原著, 外语阅读, 背单词, Lute, 语言学习, Mac, iPad, iPhone
permalink: /luthier/
lang: zh-CN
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
    <p>用来读外语原著的免费阅读器 · <a href="{{ '/luthier/en/' | relative_url }}" lang="en">English</a></p>
  </div>
</div>

如果你已经有一点外语基础，想试着直接去读原版书，但又嫌每遇到一个生词就切出去查词典太打断节奏，Luthier 就是为这个场景做的。

它是一个运行在 Mac、iPad 和 iPhone 上的免费开源阅读器。读到不认识的词，点一下就能在旁边看到意思；顺手标一下掌握程度，下次它在书里再出现时，就会带着对应的颜色提醒你。不需要注册账号，也不需要联网，装好就能用。

<p class="luthier-get">
  <a class="luthier-button" href="https://github.com/Xiao-La/Luthier/releases/latest">下载 Luthier</a>
  <small>免费开源（MIT 协议），需要 macOS 15、iOS 18 或 iPadOS 18 及以上系统。</small>
</p>

<figure>
  <img src="{{ '/images/luthier/panel.webp' | relative_url }}" alt="《爱丽丝梦游仙境》的一页，点开了 curiosity 这个词" loading="lazy">
</figure>

## 为什么用读书来学

比起对着单词表反复背，读一本自己想看的书，记词的过程往往轻松得多。同一个词在书里隔几页常常又会出现在新的句子里，有上下文带着，多见几次自然就认识了。而且读的时候只要能随手看到释义，不因为查词把阅读打断，一本书读下来记住的词也会[明显更多](https://doi.org/10.1017/S0272263119000688)。

所以 Luthier 没有做成背单词软件，它只想做好一件事：让你看一眼意思，就接着往下读。

<figure class="luthier-phones">
  <img src="{{ '/images/luthier/phone.webp' | relative_url }}" alt="手机上的一页" loading="lazy">
  <img src="{{ '/images/luthier/phone-word.webp' | relative_url }}" alt="手机上点开 peeped" loading="lazy">
</figure>

## 还可以

- 离线查英语单词。软件自带中英文释义词典，也会自动读取苹果系统里已有的词典，不用自己折腾配置。
- 词形变化会自动关联。给 *peep* 标过一次状态，后面在书里遇到 *peeped* 也会跟着算上，不用重复标。
- 按出现次数查看一本书里还不认识的词。如果想专门复习，也可以把生词连同书里的原句一起导出到 Anki。
- 通过你自己的 iCloud 云盘在 Mac、iPad 和 iPhone 之间同步书、阅读进度和词库。数据只在你的设备和 iCloud 里，不经过别人的服务器。

除了英语，别的语言也能读。德、法、西、意、日、韩等常见语种，可以在软件里免费下载离线词典；没有离线词典的语言，也能用维基词典或者你自己添加的词典网站来查。

## 安装

**Mac**：[下载](https://github.com/Xiao-La/Luthier/releases/latest) `.dmg` 文件，打开后把 Luthier 拖进“应用程序”。因为软件没有经过苹果公证，第一次打开时 macOS 会拦下来，关掉提示后，到“系统设置”里的“隐私与安全性”最下面点一下“仍要打开”，以后就能正常使用了。

**iPhone 和 iPad**：软件没有上架 App Store，需要用自己的 Apple ID 签名安装，具体步骤写在 [中文说明](https://github.com/Xiao-La/Luthier/blob/main/README.zh.md#iphone-和-ipad) 里。

---

边读边标生词的思路，以及 Luthier 这个名字，都来自开源项目 [Lute](https://github.com/LuteOrg/lute-v3)。如果你之前用过 Lute，里面的书和单词可以直接导进来。使用中遇到问题或者有什么想法，欢迎在下面留言，也可以去 [GitHub](https://github.com/Xiao-La/Luthier/issues) 提。
</article>
{% include comments.html %}
