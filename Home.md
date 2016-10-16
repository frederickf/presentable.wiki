The following applies to all presentation frameworks. Refer to the navigation to the right for presentation specific documentation, including installation instructions.

## titles

Presentable will turn any a "title" tag into an entry in the table of contents. By default, a "title" is any HTML element that meets the following requirements:
* It is an `<h1>`, `<h2>`, `<h3>`, or
* any tag marked with the .presentable-title class

The first eligible element in the DOM will be the table of contents title

```
<section>
    <h1>This will be the title in the table of contents</h1>
    <h2>This will not</h2>
</section>
```

Every slide should have a "title" or it will be assigned the title "Untitled Slide" in the table of contents. However, untitled slides can be omitted from the table of contents by using the "hideNoTitle" option. There is also an option to change the default untitled slide text.

## Navigation

Use the slide icon to navigate back to the TOC or press the `t` key navigate back to the TOC from anywhere in the presentation. 
