**Read**
* [CSS Grid Garden](https://cssgridgarden.com/)
  * Complete all steps of this tutorial

`display: grid;` Displays content in the grid format.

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
`grid-area: intRowStart / intColumnStart / intRowEnd / intColumnEnd;` is shorthand combining both row and column start and end.

`order: int;` The order property can change the order of a grid by moving the cell to . a new location, this is similiar to `z-index`.

`grid-template-columns: width1 width2 width3 width...` The grid-template-columns property lets you specify the columns and there width on page.
`grid-template-columns: repeat(count, width);` there is a repeat function that lets you specify columns and width.
Values for width can take any units, px, em, percent,...

There are also fractional units with fr.

`grid-template-rows` work much the same as columns.

`grid-template: <grid-template-rows> / <grid-template-columns>;` Shorthand for rows and columns exist.

**Reference**
* [RegExr - Pay particular attention to the cheatsheet](https://regexr.com/)
* [Regex Tutorial](https://medium.com/factory-mind/regex-tutorial-a-simple-cheatsheet-by-examples-649dc1c3f285)
* [Regex 101](https://regex101.com/)

**RegEx**
Regex search patterns are placed within 2 slash character on either end `/` and a flag on the end defining global with `g`, multi line with `m` and `i` with for case insensitive.  for example `/ <regex search pattern> /g`.

> One of the most interesting features is that once you’ve learned the syntax, you can actually use this tool in (almost) all programming languages ​​(JavaScript, Java, VB, C #, C / C++, Python, Perl, Ruby, Delphi, R, Tcl, and many others) with the slightest distinctions about the support of the most advanced features and syntax versions supported by the engines)

### Some references:
- Anchors
  - Start of match `\G`
  - Start of string `^`
- Escaped characters
  - tab `\t`
  - line feed `\n`
- Meta Sequences : 
  - Any single character `.`
  - Any whitespace character `\s`
- Lookaround
  - positive lookahead `(?=ABC)`
  - negative lookahead `(?!ABC)`
- Quantifiers
  - Zero or one of a `a?`
  - Zero or more of a `a*`
- Group Constructs
  - Capture everything enclosed `(...)`
  - Match everything enclosed `(?:...)`
- Character Classes
  - A single character of: a, b, or c `[abc]`
  - A character in the range a-z `[a-z]`
- Flags/Modifiers
  - Global `g`
  - case insensitive `i`
- Substitution
  - Complete match contents `\0`
  - Contents in capture group 1 `\1`
