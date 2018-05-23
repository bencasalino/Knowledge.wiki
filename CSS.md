Quick Reference Links: 

[CSS Tricks Almanac](https://css-tricks.com/almanac/ )

[CoDrops Reference](https://tympanus.net/codrops/css_reference/  )

[Prefix Reference](http://shouldiprefix.com/#transforms  )

[Negative Margins ](https://www.smashingmagazine.com/2009/07/the-definitive-guide-to-using-negative-margins/ )
[CSS Tricks Almanac](https://css-tricks.com/almanac/ )



# Viewport
- **vh**
- **vw**
- **vmin**
- **vmax**

** Percentage vs Viewport Units**
Since viewport units are a percentage of the size of the viewport, it can seem at first glance that specifying sizes as percentage values would be equivalent. The difference is that viewport units are always a percentage of the total size of the viewport, while a percentage value applied on an element is a percentage of the element’s parent, not necessarily the whole viewport.

Say, for example, that our viewport is 1440px wide and 800px tall, if we set element to have a width of 50vmin, it’ll be 50% of the height (400px), and if instead we set the element to have a width of 50vmax, it’ll be 50% of the width (720px). If the viewport was instead 800px width and 1440px tall, we’d get the exact opposite result.

