---
layout: src/layouts/Article.astro
title: Switch off rich link pasting in Edge
navMenu: false
pubDate: 2020-10-06T11:35:54+01:00
authors:
    - steve-fenton
categories:
    - Browsers
tags:
    - Edge
description: Disable Microsoft Edge's rich link pasting feature to return to copying and pasting plain URLs by default.
---

There is a cool new feature in Microsoft Edge that pastes links with rich formatting. If you copy a link from the page or from the address bar, it will paste in a rich format, so instead of seeing `https://www.example.com/` you'll see `Example Website (example.com)` and it will already be linked to your selected destination. You can choose to "Paste as Plain Text" in applications that give you that option.

However, if you're old-school, technical, or just plain obstinate like me, you might need to share the actual URLs more often than you want to share nicely formatted links. You can get back to plain old addresses by updating the Share Copy Paste settings (edge://settings/shareCopyPaste) in your browser. Just choose "Plain Text" and you'll be back to your old ways in no time.

:::figure{.inset}
:img{src="/img/2020/10/switch-off-rich-links-in-edge.jpg" alt="Select 'Plain Text' To Switch Off Rich Links in Edge" loading="lazy"}
:::

Equally, if you find you want to upgrade your experience, you can visit that same settings page to select "Link" mode.
