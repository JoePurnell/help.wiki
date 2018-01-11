The ~ allows control of one element if a condition is met of another.

For example:

input[type=checkbox]:checked ~ div {
   background: red;
}

In this case, the CSS file check whether the checkbox is check, and if so, styles the div as shown.

See more at `https://css-tricks.com/the-checkbox-hack/`. This page is aimed at the checkbox hack.