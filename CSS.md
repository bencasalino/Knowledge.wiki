Quick Reference Links: 

[CSS Tricks Almanac](https://css-tricks.com/almanac/ )

[CoDrops Reference](https://tympanus.net/codrops/css_reference/  )

[Prefix Reference](http://shouldiprefix.com/#transforms  )

[Negative Margins ](https://www.smashingmagazine.com/2009/07/the-definitive-guide-to-using-negative-margins/ )
[CSS Tricks Almanac](https://css-tricks.com/almanac/ )

 *** 

# Viewport
- **vh**
- **vw**
- **vmin**
- **vmax**

**Percentage vs Viewport Units**
> Viewport units are always a percentage of the total size of the viewport, while a percentage value applied on an element is a percentage of the element’s parent, not necessarily the whole viewport.

>For example, that our viewport is 1440px wide and 800px tall, if we set element to have a width of 50vmin, it’ll be 50% of the height (400px), and if instead we set the element to have a width of 50vmax, it’ll be 50% of the width (720px).  If the viewport was instead 800px width and 1440px tall, we’d get the exact opposite result.

 *** 

**Autoprefixer** 
> This will use the data based on current browser popularity and property support to apply prefixes for you. (example: moz and web-kit) 

 *** 

**CSS calc()** 
> allows functions on specific CSS properties. Used commonly for positioning an object with a margin or to auto size form fields to fit a container.

```
    width : calc(100% - 80px); (property is width, expression is the subtraction)
```

 *** 


# Pseudo Selectors 

>Defines a special state of the element.

**::before & ::after** 
> applies to all tags/elements before and/or after. Will insert content “after” every p tag for example.

**Single pseudo selector:** 
>focus, required, target, nth-child, in/valid

**Link pseudo selectors:** 
>link, visited, hover & active.

**a:hover** 
> MUST come after a:link and a:visited

**a:active** 
> MUST come after a:hover
 
***

# BEM 

> BEM (Block Element Module)CSS Naming Convention


> Example syntax:  *block--element__module*

```
// Block
.scenery {
//Elements
  &__sky {
    fill: screen;
}
  // Modifiers
  &--dusk {
    background: dusk;
    .sky__clouds {
      type: distant;
    }
  }
}

```

###### Note: Disadvantages to BEM: 

-	Classname selection became a tedious task
-	Markup became bloated with all those long class names
-	You needed to explicitly extend every ui component whenever you wanted to reuse
-	Markup became unnecessarily semantic

 *** 

# Display Inline vs Block Elements: 

block
> Will force a line break after a block element (ex: p, form, section, div, main, head, ul, nav)
inline: Can NOT have width and height set. Respects left/right padding/margin but NOT top/bottom (ex: a, button, span, img, br & form fields)

inline-block
> Allows other elements to sit left/right. Respects top/bottom margin padding AND height/width

inline: 
> default

*** 

# Media Queries/Responsive Design: 

CSS Media Queries
>  the @media rule is used to define different style rules for different media types/devices. Media queries look at the capability of the device, and can be used to check:

-width and height of the viewport

-width and height of the device

-orientation (is the tablet/phone in landscape or portrait mode)

-resolution

Sample media query: 
```
@media screen and (min-width: 480px) {
// code to be applies to query when the min screen width is 480px or less
}
```

 *** 


# CSS Variables

Declaration(at top): 
``` 
root: {
--black:#00000;
--yellow: #ff38da;
}
```

Invoking:
```color: var(--yellow);```

 ***

#Box Shadow Properties

_will update_


*** 

# CSS Specificity 

> 1 inline 

> 2 id 

> 3 class

> 4 tag 

> !important, tag will override 


If its a points in a tie the lowest will win (cascading) 
Css engines read specificity from **RIGHT TO LEFT**.

*** 

# Positioning 

Static 
>  default

Sticky 
> stuck when scrolling 

Absolute 
>  breaks flow needs the parent to be “relative” 
>  gives you x y coordinates “position this absolute...relative to the parent container” 

Relative  
> reference for absolute positioning

Fixed 
>  breaks flow of things, can go under

*** 

# Vertical Align (via Flexbox)
>  centers the cross and main axis of the items in the container.

```
.container {
    display: flex;
    justify-content: center; (aligns on the main axis)
    align-items/content: center;  (aligns on the cross axis)
}
```

> place-items: center center; 

> Note: will do justify content and align items in a single CSS Property

*** 

Normalize vs Reset

*** 

Box-Sizing Fix & Box Model 

 *** 

Clearfix 
  
 *** 

Vertical Aligment 
  
 *** 

# CSS Frameworks

> Bootstrap, Foundation, Materialize, Bourbon.io, Bumla, Semantic UI (will update) 



# Reset/Normalize 
[Normalize](https://necolas.github.io/normalize.css/)
[Eric Meyer Reset 2.0](https://cssreset.com/scripts/eric-meyer-reset-css/)

# Border Box and Box Sizing 

```
html {
  box-sizing: border-box;
}
*, *:before, *:after {
  box-sizing: inherit;
}
```


# Combinator Selectors 

These selectors are used to select child elements and siblings. 

> general child selector (space) ex: A B 

> direct child selector ex: A > B 

> adjacent sibling selector ex:  A + B 
Selects the element that immediately follows A. 

This would only make the element FOLLOWING the fist child red. 
```
table tbody tr:first-child + tr {
  color: red;
}
```

> general sibling selector ex: A ~ B
Selects ALL siblings of element B that follow A. 

This would select ALL elements after the forth row. 
```
table tbody tr:nth-child(4) ~ tr {
    color: blue;
}
```
# Attribute Selectors 
A[attr^=val] — Attribute begins with value.
A[attr|=val] — Attribute begins with value OR is first in a dash separated list.
A[attr$=val] — Attribute ends with value.
A[attr*=val] — Value occurs anywhere in attribute.
A[attr~=val] — Value matches attribute in space separated list.

#Interface selectors 

> :enabled 

> :disabled 

> :checked 

> :default 
