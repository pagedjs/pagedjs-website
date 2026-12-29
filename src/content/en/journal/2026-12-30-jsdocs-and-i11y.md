---
title: "JSdocs international"
date: 2026-12-30
draft: true
author: "@julientaq"
intro: "We updated paged.js website a while ago, and it’s time we make a few words about it"
---

Paged.js has been an international project from the beginning.

When Fred and I were part of Coko, i was in the south of France, he was in the south of the USA, Adam was in New Zealand, and the team was all around the world between India, Greece, Netherland, Kenya, South Africa, and so on.

And while we were all able to work together because we were using english as a main lang (sometimes it was our own english), we figured out over the years that informations is not the only thing that go through the words and the sentences we make.

And all that disappear when we speak only one language. 

We were working on some publishing tool, and we wanted to be able to manage different languages and way of working, and if the industrial needs are more or less the same from one place to another, the cultural ones are quite different. 

Therefore, I made the promise to myself to try and make this internationalization of the community more visible for two reasons. First because not everyone has the luxury to learn another language. And not every one feels confident to pass ideas through a language that’s not their native ones, and this should not be a barrier to join the process of using HTML and CSS to make printed stuff.

So this is it, paged.js website is now updates (it’s been tested for the last 6 months) to manage multiple languages. We’re still using Eleventy (and made a bunch of custom code for it) to allow internationalization in every sections of the site. 

Not everything is translated yet, but we’re getting into that piece by piece. And with the new paged.js most of the documentation will need to be updated. 

The way this work is quite simple. Each page on the site, each entry of the doc and the journal has its own id that we use to map the translations. If a page exist in multiple lang, you can switch to the lang easily. And you can read the content in all the available languages on the site. 

On all the not translated page, we have a small text to invite folks to help if they feel like it. We the exponential LLM work that happens in the open source software right now, we feel that we want to discuss with folks before we get new features and tools up, thus, we want to get a conversation before a pull request. 

The second bit of info is that we managed to set jsdocs for most of the code. 

The jsdocs for 0.5 is available on https://pagedjs.org/devdocs, but we manage to add this to paged.js 1.0 alpha (you’ll be able to go through it on https://pagedjs.org/1.0.0-alpha/devdocs). 

The docs for 1.0 alpha is made with documentation.js but it does basically what jsdocs is doing: creating a huge references of all the code that exists in paged.js, which is the beginning of the documentation for the new paged.js that will be updated over 2027.  

Have a good day folks!
