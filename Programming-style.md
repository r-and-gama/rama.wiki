In order to ease the reading of every body's code, please all use this [style](https://style.tidyverse.org).

Below I list important points:
* do not use `return()` calls, unless necessary. By default, any function returns the last instance of its body. Thus,
```
f <- function(...) {
  ...
  ...
  return(x)
}
```
is equivalent to
```
f <- function(...) {
  ...
  ...
  x
}
```
The second option is preferred because it's faster to run (explicitly including `return()` adds an extra function call).