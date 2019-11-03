**Read**
* [Learn Handlebars.js in 10 Minutes tutorial](https://tutorialzine.com/2015/01/learn-handlebars-in-10-minutes)

0. Add the Handlebars.js file to your html with a script tag just before the closing body tag but also before any js files that will use the handlebar library.
`<script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"></script>`
1. Add the handlebar template inside a script tag in your html head tag.  Set the script tag to have a value of `type="text/x-handlebars-template"`, this is so the browser doesn't try to run the script as javascript.  Build your html template as you would normally inside the script tags and wrap expressions in curly braces `{{}}`.
2. Expressions inside 2 curly braces `{{ }}` will be printed as is, if the expression contains raw html you can print that as it is by placing inside 3 curly braces `{{{ }}}`.
3. Helpers like `#each` can help with context so you can access properties of objects.
 

* [A Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

  - FlexBox is one-dimension, meaning you deal with one dimension at a time, either column or row.
  - FlexBox lets you write in any mode you of you choose, left to right or right to left.
  - FlexBox uses a flex container, setting display to flex or inline-flex sets items inside container to be flex items.
  - Flex-wrap defines how flex items wrap to the next line.
  - FlexBox has multiple settings for justifying content.

`Display: flex;` turns the display of a container to be flexbox.

`justify-content: <justify setting>;` sets the **horizontal** justify an element, either start, end, center, or 2 spacing types.

`align-items: <align settings>;` sets the **vertical** align an element, either start, end, center or 2 spacing types.

`flex-direction: <direction setting>;` This property sets the direction items are placed in the container, it accepts row, row-reverse, column, column, or column-reverse.

A combination of flex-direction, align-items, and justify-content can position content.

`order: int...; can control where elements land, 0 means default and positive or negative values moves the order of selected element.

`align-self: <align settings>;`

`flex-wrap: <wrap setting>;` Controls when and how content moves to the next line.

The combination of flex-direction and flex-wrap are often used in combination, there is a shorthand flex-flow which lets you set both, `flex-flow: <flex-direction> / <flex-wrap>.

`align-content: <spacing between lines>;`

* [Flexbox Froggy](https://flexboxfroggy.com/)
  * Complete all steps of this tutorial

**Reference**

Reference: [Handlebars.js Official Documentation](http://handlebarsjs.com/)
