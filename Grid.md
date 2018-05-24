
### Grid

Container vs Item
> Same relationship as flexbox has with columns and rows are also referred to as “tracks”, 

Implicit grid
> created by the browser, extra or wrapped elements that have not been defined 

Grid-auto-rows
>  how to make edits to implicit rows 

Grid-auto-flow
>  row (default) or column ← Same thing but for columns

Explicit grid: 
> created exclusively by the programmer 

Implicit tracks: 
> test

Explicit tracks: 
> test

FireFox Dev Tools:
>  Right click > inspect element > Layout tab




Display: grid; 
>  generates a block level grid

Inline-grid; 
> generates an inline level grid

subgrid; 
> if your grid container is a grid item, you can use this property to indicate that you want the sizes of its

#### Area-names

Grid-gap: 10px; 
>  in between tracks of the grid

grid-template-columns: 20% 20%;
> this would make two columns at 20% each

grid-template-rows: 20% 20;
> this would make two rows at 20% each

Span the entire grid: (shorthand) 
> grid-column: 1 / -1 

> grid-row: 1 / -1 

css grid-area
> grid-row-start/ grid-column-start/grid-row-end/ grid-columns-end
auto or (20px auto 20px) 

> take up remaining space 
repeat(5, 100px) 

>  repeat (number of things to repeat (ex: 5 columns) , size (at 100px) ) 

fr unit 
>  flexible grid unit without using percentages.The fr unit is responsive - fr means one fraction of the available space can mix fr with pixels.The amount of space left after all the elements have been laid out. (similar to flex grow or flex shrink its in proportion to the amount of space less → “free space” ) 

> The default height of a grid or element is just however high the height of contents are but the default width of the element is as wide as the viewport is. 

Auto-fill/Auto-fit AND min/max
>  Helps to make grid items responsive. 

fit-content(100px) 
> will essentially “clamp” this value at 100px and not stretch bigger. 

Grid-template-areas:

```
“header header header” 
“Aside main main” 
“. footer footer”
``` 
> . ← means “dead space” in grid-template-areas.

Can also be used in media queries and redefine what the layout looks like:  

grid-auto-flow: dense;
>  will try to put the items back on available space if it can. 

place-items: center center; 
 will do justify content and align items in a single CSS Property