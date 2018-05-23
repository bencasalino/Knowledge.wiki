
CSS Preprocessing 
>  SASS: a style sheet language that extends CSS by way of pre-processing.

CLI: 
>  sudo gem install sass

SASS Watch command: 
> sass --watch input.scss:output.css

Variables:
```
$color1: red;
div {
    color: $color1;
} 
```

Mixins:
```
@mixin test {
// some code }

.box {
@include test }
```

Nesting:
```
nav {
      ul {
           // some code 
          }
    }
``` 

Partials:
```
reset.scss
 ul {
 text-decoration: none;
}
bare.scss
@import ‘reset’;

```
