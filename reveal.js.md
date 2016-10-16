# Instructions for older versions of Reveal.js < 1.5

The following are instructions for adding Presentable JavaScript. The HTML and CSS instructions don't vary for the different versions and can be found in the regular documentation.

## JavaScript
**Versions <= 1.3**

Place the following towards the bottom of the presentation source code file with the other &lt;script&gt; tags: 

`<script src="path/to/presentable.js"></script>`

**Version 1.4**

Use head.js() to load presentable.js by adding 'path/to/presentable.js' as demonstrated below: 
```
head.js( !document.body.classList ? 'lib/js/classList.js' : null )
.js( 'js/reveal.js', 'path/to/presentable.js', function() {
```

## Initialization
**Version <= 1.4**
Place presentable.toc() before Reveal.initialize()
```
presentable.toc({
    framework: "revealjs"
});

Reveal.initialize({...
```
The table of contents HTML must be in the DOM before Reveal is initialized so that the fancy roling effect will be applied to the links in the table of contents.