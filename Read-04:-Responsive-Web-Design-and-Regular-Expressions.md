**Read**
* [CSS Grid Garden](https://cssgridgarden.com/)
  * Complete all steps of this tutorial

`grid-column-start: int;` where int is a starting column location.  

`grid-column-end: int;` where int is the ending column location.  
int for start or end can be a negative number and you select in the opposite direction.

`grid-column-end: span val;` instead of defining start and end you can specify a span where val is the number of columns to span, this works with either start or end.

`grid-column: intStart / intEnd;` start and end can be specified with the shorthand property grid-column.

`grid-column: 2 / span 3;` you can also use span in your column shorthand.

`grid-row-start: int;` like column there is also a property for grid row.

`grid-row intStart / intEnd;` here is the shorthand for grid row.

Both grid row and column can be combined, like so.
```CSS
grid-column: 2 / span 4;
grid-row: 1 / 6;
```
`grid-area: intRowStart / intColumnStart / intRowEnd / intColumnEnd;`

**Reference**
* [RegExr - Pay particular attention to the cheatsheet](https://regexr.com/)
* [Regex Tutorial](https://medium.com/factory-mind/regex-tutorial-a-simple-cheatsheet-by-examples-649dc1c3f285)
* [Regex 101](https://regex101.com/)