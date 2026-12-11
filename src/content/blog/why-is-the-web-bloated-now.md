---
title: 'Why is the web bloated now?'
description: 'The web is too bloated now.'
pubDate: 'Dec 09 2026'
heroImage: '../../assets/why-is-the-web-bloated-hero.png'
heroAlt: 'Image from Contentful'
---

It seems that a while ago, things changed on the internet. We've gone from mere kilobytes for pages, to having to download 4MB JavaScript files to request an API endpoint, to get a JSON file, just to get a blog page.

Why is this? Genuinely? Well I can't really explain everything, but I can give you a web dev history lesson.

## Sources

These sources were useful while writing this, so go check them out :3

[https://programmingsoup.com/history-of-javascript-frameworks](https://programmingsoup.com/history-of-javascript-frameworks)
[https://dev.to/_adam_barker/the-super-brief-history-of-javascript-frameworks-for-those-somewhat-interested-3m82](https://dev.to/_adam_barker/the-super-brief-history-of-javascript-frameworks-for-those-somewhat-interested-3m82)
[https://web.archive.org/web/20060112050544/http://ajaxpatterns.org/Ajax_Frameworks](https://web.archive.org/web/20060112050544/http://ajaxpatterns.org/Ajax_Frameworks)
[https://blog.logrocket.com/the-history-and-legacy-of-jquery/](https://blog.logrocket.com/the-history-and-legacy-of-jquery/)

## The (early) 2000s

Some time around 2005, sites like Gmail and Flickr were popping up. These were prominent early examples of what is now known as web apps. It was magical back then to see something visually and user-experience wise like a full desktop app. These apps used the AJAX technology, a term coined by Jesse James Garrett. (**A**synchronous **Ja**vaScript + **X**ML)

## The first frameworks

Frameworks like Prototype.js (yes, naming hasn't changed since 2005. You don't look futuristic or modern by following your library name with `.js`), Dojo, Mootools, Yahoo! User Interface Library, which all handled AJAX, dynamic loading, cross-browser events, and browser incompatibilities. These were lightweight

However, in 2006, jQuery was released. While it didn't have AJAX at first, they later added methods for AJAX. While somewhat hated nowadays, jQuery back then made JavaScript a lot easier to get into, and it wasn't bloated at all. So what happened?

## The modern day web disease

React (2013) and AngularJS (2010) were released around 3 years apart, but they both contributed to a shift in SPAs (Single Page Applications). Server Side Rendering is when the server renders the page and sends it to you with little to no JavaScript (like astro, what powers this site!). There's still JavaScript in SSR sites like this, where the navbar adds a small bit of JavaScript. Client-rendered SPAs however, **usually** make your client download a runtime, ([in the case of Blazor a .NET runtime in WASM!](https://dotnet.microsoft.com/en-us/apps/aspnet/web-apps/blazor)) then use it to fetch data (often JSON) and build the page itself. Despite this having the disadvantage of [often worse initial loading times due to heavier pages when compared to a framework like Astro](https://httparchive.org/reports/techreport/tech?client=desktop&tech=Astro,React,AngularJS,Angular,Blazor&geo=ALL&rank=ALL&page=1), it does have some positives, like smooth page transitions, because your browser isn't fully reloading the page, just changing the URL bar and updating the page. It's also more appealing for businesses, because a lot of people use React.

This can be good for sites like Gmail or Spotify, where they're meant to feel more like an app than a website, but this isn't good for most of the sites its used for. If you're making a cooking blog, I can almost guarantee you that you could do everything you're doing with your React app in a lightweight framework, or without a framework.

## Current day

A lot of the simple sites you go to that need absolutely zero React use it for every single thing. I'm tired. Can we go back?

## Notes

Hi! Thank you for reading! Something I feel I should note here is that SSRs and CSRs aren't mutually exclusive. Nowadays many modern frameworks like NextJS render the first page on the server, and from that point on use CSR. This technique combines the fast loading time of SSR sites with the smoothness of page transitions that CSR pages have.
