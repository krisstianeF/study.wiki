*More on [CSS Review](https://www.freecodecamp.org/learn/responsive-web-design-v9/review-css/review-css)*

```html
<link rel="stylesheet" href="styles.css">
```

```css
/* comment */
```

- [Units](#units)
- [Functions](#functions)
- [Selectors](#selectors)
  - [Combinators](#combinators)
  - [Attribute Selectors](#attribute-selectors)
- [Pseudo](#pseudo)
  - [Action / interaction](#action--interaction)
  - [Input / form states](#input--form-states)
  - [Location / links](#location--links)
  - [Tree-structural](#tree-structural)
  - [Functional](#functional)
  - [Pseudo-elements](#pseudo-elements)
- [Calculating Specificity Values](#calculating-specificity-values)
- [Properties](#properties)
  - [Window](#window)
  - [Color \& Background](#color--background)
  - [Sizing](#sizing)
  - [Box Model](#box-model)
  - [Borders](#borders)
  - [Margins \& Paddings](#margins--paddings)
  - [Font \& Text](#font--text)
  - [Alignment](#alignment)
  - [Lists](#lists)
  - [Display \& Layout](#display--layout)
  - [Grid](#grid)
  - [Flexbox](#flexbox)
  - [Position \& Float](#position--float)
  - [Owerflow](#owerflow)
  - [Items](#items)
  - [Image](#image)
  - [Filter](#filter)
  - [Transitions \& Transforms](#transitions--transforms)
  - [Animation](#animation)
  - [Interaction \& Effects](#interaction--effects)
  - [Generated Content](#generated-content)
- [Custom Properties](#custom-properties)
- [Typography](#typography)
  - [System Fonts](#system-fonts)
  - [Specific fonts](#specific-fonts)
  - [Font families](#font-families)
  - [External Fonts](#external-fonts)
- [Color](#color)
- [Gradients](#gradients)
- [AT-Rules](#at-rules)
  - [@font-face](#font-face)
  - [@import](#import)
  - [@media](#media)
    - [Mediatypes](#mediatypes)
    - [Media Features](#media-features)
    - [Media Breakpoints](#media-breakpoints)
  - [@property](#property)
  - [@keyframes](#keyframes)


## Units

> `px` `%`
> 
> **viewport-relative**   
> 1vh = 1% of the viewport's  
> - `vh` (viewport height)  
> - `vw` (viewport width)  
>
> **`em`s** good cases in modular components like buttons or cards
> - `rem` (relative to the **root** element’s font size) — `1rem = root font size` (browser default **16px**, not a fixed 20px)
> - `em` (relative to the font size of the element; for `font-size` itself — relative to the **parent’s** font size)
>
> **Other types of absolute units:**
> - `in` (inches) unit `= 96px`
> - `cm` (centimeters) `= 25.2/64 of an inch`
> - `mm` (millimeters) `= 1/10th of a centimeter`
> - `q` (quarter-millimeters) `= 1/40th of a centimeter`
> - `pc` (picas) `= 1/6th of an inch`
> - `pt` (points) `= 1/72th of an inch`
>
> **Angle in gradients** = direction/starting point  
> Units: `deg`, `grad`, `rad`, `turn`.
> 
> | Unit | Meaning | Full circle | Example |
> | --- | --- | --- | --- |
> | `deg` | Degrees | `360deg` | `45deg` |
> | `grad` | Gradians | `400grad` | `100grad` = `90deg` |
> | `rad` | Radians | `2π rad` ≈ `6.283rad` | `1.57rad` ≈ `90deg` |
> | `turn` | Full rotations | `1turn` | `0.25turn` = `90deg` |
>
> *Conversion:* `1turn = 360deg = 400grad = 2π rad`  
> *Short rule:* use `deg` normally; use `turn` for simple fractions like `0.25turn`.
>
> **Fractional unit**: `fr`
> 
> **Time**
> Miliseconds: `ms`
> Seconds: `s`


## Functions

- `calc(expression)` calculating fungtion 
- `minmax(min, max)` sets a minimum size and a maximum size for the grid track.
- `min(val, val)` sets minimum of values
- `max(val, val)` sets maximum of values


## Selectors

```css
selector {
  property: value;
}
``` 
Selector can be: `html element`, class `.class-name`, id `#id-name`, `*` targets all elements

### Combinators

| combinator | simple description |
| --- | --- |
| `space` | Selects any element **inside** another element, at any depth |
| `>` | Selects **direct children** only |
| `+` | Selects the **very next sibling** |
| `~` | Selects **all later siblings** of the same parent |

Comma `,` groups selectors: applies the same styles to **several selectors**

### Attribute Selectors

```css
selector[attr] {
  ...
}

selector[attr1][attr2] { /* contains both attr1 amd attr2 */
  ...
}
```
`[attr~=value]` target elements where the class attribute **contains value**  
`[attr^=value]` target elements where value **prefixed by a substring**, like `[href^="https://"]`   
`[attr$=value]` target elements where value **ends with a substring**, like `[href^=".com"]`  
`[href*="https"]` match values that **contain a substring anywhere**  



## Pseudo

**Pseudo-class** = selects an element in a certain **state**. Syntax: `selector:pseudo-class`  
**Pseudo-element** = styles a **part** of an element. Syntax: `selector::pseudo-element`  

### Action / interaction

| Pseudo-class | Applies to | Description |
| --- | --- | --- |
| `:hover` | any element | While mouse is over it |
| `:active` | any element | While being activated (e.g. clicked) |
| `:focus` | `input`, `a`, `button`, etc. | While it has focus |
| `:focus-within` | any element | When it or a descendant has focus |
| `:enabled` | form controls | Enabled form controls |
| `:disabled` | form controls | Disabled form controls |
| `:target` | any element | Element whose ID matches the URL fragment (`#id`) |


### Input / form states

| Pseudo-class | Applies to | Description |
| --- | --- | --- |
| `:checked` | checkbox, radio, `option` | Checked/selected controls |
| `:required` | `input`, `select`, `textarea` | Fields with `required` |
| `:optional` | form fields | Fields without `required` |
| `:valid` / `:invalid` | `input` | Meets / does not meet validation rules |
| `:in-range` / `:out-of-range` | form fields | Value is inside / outside `min`/`max` range |
| `:autofill` | `input` | Browser autofilled the field |

### Location / links

| Pseudo-class | Description |
| --- | --- |
| `:link` | Unvisited links |
| `:visited` | Visited links |
| `:any-link` | Any link with `href` |
| `:local-link` | Link to the same document |
| `:target` | Element targeted by URL fragment |

**Link order:** `:link` → `:visited` → `:hover` → `:active` (LVHA)

### Tree-structural

| Pseudo-class | Description |
| --- | --- |
| `:root` | Document root element |
| `:empty` | Element with no children/content |
| `:first-child` / `:last-child` | First / last child of parent |
| `:only-child` | Only child of parent |
| `:nth-child(n)` | Child by position; `odd` / `even` allowed |
| `:nth-last-child(n)` | Child by position from the end |
| `:first-of-type` / `:last-of-type` | First / last sibling of its type |
| `:only-of-type` | Only sibling of its type |
| `:nth-of-type(n)` | Sibling of a type by position |

### Functional

| Pseudo-class | Description |
| --- | --- |
| `:is()` | Matches any selector in the list |
| `:where()` | Like `:is()` but zero specificity |
| `:has()` | Matches if it contains a matching descendant/relative |
| `:not()` | Matches if it does **not** match the selector |

### Pseudo-elements

| Pseudo-element | Description |
| --- | --- |
| `::before` / `::after` | Insert generated content before/after element content |
| `::first-letter` | First letter of a block |
| `::marker` | List item marker |
| `::placeholder` | Placeholder text of an input |
| `::selection` | Text selected by the user |
| `::spelling-error` | Text flagged as misspelled |

```css
a:hover { color: red; }
input:focus { outline: 2px solid blue; }
p::first-letter { font-size: 2em; }
```


## Calculating Specificity Values 

| Specificity Value | `(a, b, c, d)` | 0 or 1 |
| -- | -- | -- |
| `a` | **Inline styles** | have the highest weight, contributing a value of 1 to the first part of the specificity value |
| `b` | **ID selectors** | carry the next highest weight, with each ID contributing 1 to the second part of the specificity value |
| `c` | **Class selectors** <br> **Attribute** <br> **Selectors** <br> **Pseudo-classes** | carry moderate weight, with each contributing 1 to the third part of the specificity value |
| `d` | **Type selectors** <br> **Pseudo-elements** | have the lowest weight, with each contributing 1 to the fourth part of the specificity value |
| `*` | **Universal selector** | contributes 0 to the specificity calculation and does not affect specificity |

*Сравнение идёт слева направо — больше значение в `a` важнее, чем любые суммы в `b`, `c`, `d` и т. д.*

| keyword | `property: value !keyword` |
| -- | -- |
| `!important` | used to give a style rule the highest priority |


## Properties

### Window

| Property / Feature | Values | Description |
| --- | --- | --- |
| `scroll-behavior` | `auto` (default), `smooth` | `smooth` animates scrolls inside a scroll container or the page |
| `overscroll-behavior` | `auto`, `contain`, `none` | Stops scroll chaining (prevents scroll from leaking to the page) |
| `prefers-reduced-motion` | `no-preference`, `reduce` | Media feature — detects if the user asked the OS to reduce animations |

```css
html { scroll-behavior: smooth; }

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
}
```


### Color & Background

| Property | Values | Description |
| --- | --- | --- |
| `color` | `color`, `hex`, `rgb()`, `hsl()` | Text color. |
| `background` | shorthand | Sets all background properties at once |
| `background-color` | `color` | Background color |
| `background-image` | `url()` | Sets a background image |
| `background-size` | `contain`, `cover`, `px`, `%` | Scales image to fit (`contain`) or fill (`cover`) the container |
| `background-repeat` | `no-repeat`, `repeat-x`, `repeat-y`, `repeat` | Controls image tiling |
| `background-position` | `top`, `bottom`, `left`, `right`, `center` | Positions the background image |
| `background-attachment` | `scroll` (default), `fixed` | Image scrolls with page (`scroll`) or stays fixed (`fixed`) |

### Sizing

| Property | Values | Description |
| --- | --- | --- |
| `width` / `height` | `px`, `%`, `vw/vh`, `auto`, `unset`, `max/min(px, px)` | Element dimensions |
| `min-width` / `min-height` | `px`, `%` | Minimum dimensions |
| `max-width` / `max-height` | `px`, `%` | Maximum dimensions |

max/min(px, px) function returns the largest/less of a set of comma-separated values

### Box Model

![Box model in CSS](https://raw.githubusercontent.com/krisstianef/study/main/full-stack-development/web-design/assets/css-box-model.png)

| Property | Values | Description |
| --- | --- | --- |
| `box-sizing` | `content-box` (def) | `width`/`height` = content only; padding & border are **added outside** |
|  | `border-box` | `width`/`height` **include** padding & border (easier sizing) |


### Borders

| Property | Values | Description |
| --- | --- | --- |
| `border` | `none` \| `<width> <style> <color>` | Shorthand: width + style + color (does **not** take 4 values) |
| `border-top` / `-right` / `-bottom` / `-left` | `<width> <style> <color>` | Sets one side of the border |
| `border-style` | `none`, `solid`, `dashed`, `dotted`, `double`, `groove`, `ridge`, `inset`, `outset` | Line style of the border |
| `border-color` | `color` | Border color |
| `border-radius` | `px`, `%` | **1 val**: `all` four corners <br> **2 vals**: `top-left/bottom-right`, `top-right/bottom-left` <br> **3 vals**: `top-left`, `top-right/bottom-left`, `bottom-right` <br> **4 vals**: clockwise `from top-left` |
| `border-collapse` | `collapse` | allow cell borders to collapse into a single border |
| `outline` | `<width> <style> <color>` | Line outside the border; does **not** affect layout (no dimensions) |

### Margins & Paddings

> **Margin** = space **outside** the border (between element and neighbors)  
> **Padding** = space **inside** the border (between content and border)

| Property | Values | Description |
| --- | --- | --- |
| `margin` | `px`, `auto` | Outer spacing. <br>`2 values`: top/bottom, left/right <br> `3 values`: top, left/right, bottom <br> `4 values`: top right bottom left |
| `margin-top` / `-right` / `-bottom` / `-left` | `px`, `auto` | One side margin |
| `padding` | `px` | Inner spacing (same value rules as `margin`) |
| `padding-top` / `-right` / `-bottom` / `-left` | `px` | One side padding |

### Font & Text

| Property | Values | Description |
| --- | --- | --- |
| `font-family` | `"Arial", sans-serif` | Sets the font |
| `font-style` | `normal`, `italic`, `oblique` | Text slant style |
| `font-weight` | `normal`, `bold`, `lighter`, `bolder`, `100–900` | Text thickness |
| `font-size` | `px`, `rem`, `em` | Text size |
| `text-decoration` | `underline`, `none`, `line-through` | Underline/line on text |
| `line-height` | `px`, `number`, `%` | Line spacing (also used for `li`) |
| `text-transform` | `uppercase`, `lowercase`, `capitalize`, `none` | Changes letter case |
| `text-shadow` | `x` `y` `blur` `color` | also can add multiple shadows separated by comma |
| `letter-spacing` | `px` |  |
| `text-indent` | `px` | sets the indentation of the first line of text in a block element |
| `white-space` | `normal` (def), `nowrap`, `pre`, `pre-wrap`, `pre-line`, `break-spaces` | How whitespace and line breaks are handled; |

### Alignment

| Property | Values | Description |
| --- | --- | --- |
| `text-align` | `left`, `center`, `right`, `justify` | Horizontal alignment of inline content |
| `align-items` | `center`, `flex-start`, `flex-end`, `stretch` | Aligns flex/grid items on the cross axis |
| `vertical-align` | `baseline`, `middle`, `top`, `bottom` | Aligns inline/inline-block elements vertically |

> **Note:** there is **no** `horizontal-align` property in CSS — use `text-align` for inline content, or `justify-content` / `justify-items` / `justify-self` for flex/grid.


### Lists

| Property | Values | Description |
| --- | --- | --- |
| `list-style` | shorthand | Sets type, position, and image at once |
| `list-style-type` | `disc`, `square`, `circle`, `none`, `decimal` | Bullet / number style |
| `list-style-position` | `inside`, `outside` | Bullet inside or outside the content box |
| `list-style-image` | `url()` | Uses an image as the bullet |

### Display & Layout

| Property | Values | Description |
| --- | --- | --- |
| `display` | `block`, `inline`, `inline-block`, `flex`, `grid`, `none` | How the element is rendered in flow |
|  | `block` | Full width, starts on new line; respects width/height/margins |
|  | `inline` | Flows with text; width/height and vertical margins ignored |
|  | `inline-block` | Flows inline but accepts width/height/margins/padding |
|  | `none` | Hides the element (removed from layout) |
| `appearance` | `none`, `auto` | `none` removes default browser styling (common for form controls) |
| `visibility` | `hidden` |  |
| `clip` | `rect(top, right, bottom, left)`, `auto` | Clips an absolutely positioned element; deprecated — prefer clip-path. Classic clip: rect(0,0,0,0) is part of the visually-hidden pattern |
| `clip-path` | `circle()`, `ellipse()`, `polygon()`, `inset()` | Cuts the element into a shape (e.g., circular avatars). |

### Grid

[Grid Review](https://www.freecodecamp.org/learn/responsive-web-design-v9/review-css-grid/review-css-grid)

| `display: grid` | Values | Description |
| --- | --- | --- |
| `grid-template-columns` | `1fr`, `repeat(3, 1fr)`, `200px 1fr`, `auto` | Defines column tracks |
| `grid-template-rows` | same syntax | Defines row tracks |
| `grid-template-areas` | `"header header" "main aside"` | Named layout areas |
| `gap` / `row-gap` / `column-gap` | `px`, `rem`, `%` | Space between tracks (gap can define both row- & column- gap by one val or two) |
| `grid-auto-flow` | `row` (def), `column`, `dense` | How auto-placed items fill the grid |
| `grid-auto-columns` / `grid-auto-rows` | `1fr`, `100px` | Size of implicitly created tracks |
| `grid-template` | `<rows> / <columns>` | Shorthand for rows + columns (+ areas) |
| `grid` | shorthand | Sets the whole grid definition at once |
| `justify-items` | `start`, `center`, `end`, `stretch` | Aligns items inside their cell (inline axis) |
| `align-items` | `start`, `center`, `end`, `stretch` | Aligns items inside their cell (block axis) |
| `place-items` | `<align-items> <justify-items>` | Shorthand for both |
| `justify-content` | `start`, `center`, `end`, `space-between`, `space-around`, `space-evenly` | Aligns the whole grid inside the container (inline axis) |
| `align-content` | same values | Aligns the whole grid (block axis) |
| `place-content` | `<align-content> <justify-content>` | Shorthand for both |
| `grid-column` | `<start-line> / <end-line>`, `span 2`, `auto` | Column start / end (on grid items), `span` keyword to tell the grid item which row and column to span across |
| `grid-row` | `<start-line> / <end-line>`, `span 3` | Row start / end (on grid items) |
| `grid-area` | `header` or `1 / 1 / 3 / 3` | Named area or `row-start / col-start / row-end / col-end` |
| `justify-self` | `start`, `center`, `end`, `stretch` | Overrides `justify-items` for one item |
| `align-self` | same values | Overrides `align-items` for one item |

> `1fr` = **1 fraction** of the free space; 
> `repeat(3, 1fr)` = three equal columns; 
> `auto` = size of content.

```css
/* 3 by 3 grid container */
selector {
  display: grid;
  grid-template-areas:
    'header header header'
    'left-sidebar main right-sidebar'
    'footer footer footer';
}
 ```


### Flexbox

[Flexbox Review](https://www.freecodecamp.org/learn/responsive-web-design-v9/review-css-flexbox/review-css-flexbox)

`display: flex`  
`display: inline-flex;`

| Property | Values | Description |
| --- | --- | --- |
| `flex-direction` | `row` (def), `column`, `row-reverse`, `column-reverse` | Main axis direction ((row = horizontal, column = vertical)) |
| `flex-wrap` | `nowrap` (def), `wrap`, `wrap-reverse` | Allow items to wrap onto multiple lines. |
| `flex-flow` | `<direction> <wrap>` | Shorthand for `flex-direction` + `flex-wrap` above |

| Alignment | Values | Description |
| --- | --- | --- |
| `justify-content` | `flex-start/end`, `center`, `space-between`, `space-around`, `space-evenly` | Aligns items along the **main** axis |
| `align-items` | `stretch` (def), `center`, `flex-start`, `flex-end`, `baseline` | Aligns items along the **cross** axis |
| `align-content` | `stretch`, `flex-start`, `flex-end`, `center`, `space-between`, `space-around` | Aligns **wrapped lines** along the cross axis (only when there are multiple lines). |
| `place-content` | `<align-content> <justify-content>` | Shorthand for both |

| Spacing | Values | Description |
| --- | --- | --- |
| `gap` | `px`, `rem`, `%` | Space between flex items (rows and columns) |
| `row-gap` | `px`, `rem`, `%` | Vertical space between rows (wrapped lines) |
| `column-gap` | `px`, `rem`, `%` | Horizontal space between columns (items on the main axis) |


### Position & Float


| Property | Values | Description |
| --- | --- | --- |
| `position` | `static` (default), `relative`, `absolute`, `fixed`, `sticky` | Positioning scheme |
|  | `relative` | Offset from its normal position; stays in flow |
|  | `absolute` | removed from flow, positioned against nearest positioned ancestor (or initial containing block) |
|  | `fixed` | removed from flow, positioned against the viewport; stays on scroll |
|  | `sticky` | stays in flow, then sticks after a scroll threshold |
| `top` / `right` / `bottom` / `left` | `px`, `%`, `auto` | Offsets — only apply when `position` ≠ `static` |
| `z-index` | `auto` (default), integer | Stacking order (higher = on top); *needs a positioned element* |
| `float` | `none` (default), `left`, `right` | Pushes element to one side; text wraps around it |
| `clear` | `none` (default), `left`, `right`, `both` | Prevents floats from wrapping around this element |



### Owerflow

| Property | Values | Description |
| --- | --- | --- |
| `overflow` / `overflow-x` / `overflow-y` | `visible` (default) | Content spills out of the box |
|  | `hidden` | Clips overflow; no scrollbar |
|  | `scroll` | Always shows scrollbar (even if not needed) |
|  | `auto` | Scrollbar only if needed |


### Items 

Order & cross-axis override

| Property | Values | Description |
| --- | --- | --- |
| `order` | integer (default `0`) | Changes visual order of items; lower = earlier. |
| `align-self` | `auto`, `flex-start`, `flex-end`, `center`, `stretch`, `baseline` | Overrides `align-items` for **one item** on the cross axis. |

| Property | Values | Description |
| --- | --- | --- |
| `flex-grow` | number (default `0`) | How much an item **grows** to fill free space. |
| `flex-shrink` | number (default `1`) | How much an item **shrinks** when there isn’t enough space. |
| `flex-basis` | `auto` (default), `px`, `%`, `content` | Initial **base size** of the item before grow/shrink. |
| `flex` | `grow` `shrink` `basis` | Shorthand for the three above |


### Image

| Property | Values | Description |
| --- | --- | --- |
| `object-fit` | `fill` (default), `cover`, `contain`, `none`, `scale-down` | determine how **images** should behave |
| `object-position` | `center` (default), `top`, `bottom`, `left`, `right`, `px`, `%` | Positions the image inside its box when `object-fit` crops or leaves space. |
| `aspect-ratio` | `16 / 9`, `1 / 1`, `auto` | Sets a preferred width-to-height ratio for the element (helps avoid distortion). |
| `image-rendering` | `auto`, `crisp-edges`, `pixelated` | Controls scaling quality; `pixelated` keeps pixel art sharp. |
| `clip-path` | `circle()`, `ellipse()`, `polygon()`, `inset()` | Cuts the element into a shape (e.g., circular avatars). |
| `border-radius` | `px`, `%` | Rounds the image box corners (e.g., `50%` = circle). |

*`overflow`: Clips content outside the box (often needed with `object-fit: cover` inside rounded containers).*


### Filter

`filter: function(amount);`  
You may combine functions

| function | amount | description |
| --- | --- | --- |
| `blur` | `px` | Gaussian blur |
| `brightness` | `%` | Increase / decrease brightness |
| `grayscale` | `%` | Convert to grayscale |
| `sepia` | `%` | Sepia tone |
| `hue-rotate` | `deg` | Rotate hue |
| `contrast` | `%` | Increase / decrease contrast |
| `invert` | `%` | Invert colors |
| `saturate` | `%` | Increase / decrease saturation |

### Transitions & Transforms

| Property | Values | Description |
| --- | --- | --- |
| `transition` | `property duration timing delay` | Animates property changes. Example: `background 0.3s ease` |
| `transform` | `translate()`, `translateY()`, `translateY()`, `scale()`, `rotate()` | Move/scale/rotate: `translate(x, y)` `translateX/Y(-50%)` `rotate(deg)` `scale(x, y)` `skew(deg, deg)` |
| `transform-origin` |  | used to set the point around which a CSS transformation is applied |


### Animation

[Animations Review](https://www.freecodecamp.org/learn/responsive-web-design-v9/review-css-animations/review-css-animations)

| Property | Values | Description |
| --- | --- | --- |
| `animation` | shorthand | Sets all animation properties at once (`name duration timing delay iteration-count direction fill-mode play-state`) |
| `animation-name` | custom name, `none` | Specifies the [@keyframes](#keyframes) rule to use |
| `animation-duration` | `s`, `ms` | Sets how long the animation should take to complete |
| `animation-timing-function` | `ease` (def), `linear`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier()`, `steps()` | Defines how the animation progresses over time |
| `animation-delay` | `s`, `ms`, negative values allowed | Specifies a delay before the animation starts |
| `animation-iteration-count` | number (def `1`), `infinite` | Sets how many times the animation should repeat |
| `animation-direction` | `normal` (def), `reverse`, `alternate`, `alternate-reverse` | Determines whether the animation plays forwards, backwards, or alternates |
| `animation-fill-mode` | `none` (def), `forwards`, `backwards`, `both` | Specifies how the element is styled before and after the animation |
| `animation-play-state` | `running` (def), `paused` | Allows you to pause and resume the animation |


### Interaction & Effects

| Property | Values | Description |
| --- | --- | --- |
| `cursor` | `pointer`, `default`, `text`, `not-allowed` | Mouse cursor style. `pointer` = clickable |
| `box-shadow` | `x y blur spread color` | Shadow around the element’s box <br> Example: `box-shadow: 0 4px 8px gray` |
| `opacity` | `0-1` `%` | Transparency of the element |


### Generated Content

| Property | Values | Description |
| --- | --- | --- |
| `content` | `"text"`, `url()`, `attr()` | Inserts content; used with `::before` / `::after` |

```css
.box::before {
  content: "★";
  position: absolute;
  top: 0;
  left: 0;
}
```


## Custom Properties

```css
:root { /* declare global custom properties */
  --custom-property: value;
  --other-custom-property: --custom-property; /* reference to other custom properties */
}

.theme-name { /* to use it in html file you should define class="theme-name" */
  --custom-property: value;
}

selector {
  property: var(--custom-property)
}
```

*The `:root` pseudo-class is commonly used to declare global custom properties, as it represents the highest-level parent in the DOM tree*  


## Typography

`Serif` typeface — classical style with small lines at the end of characters
`Sans Serif` typeface — modern look, without the small lines at the end of characters

|  |  |  |
|--|--|--|
| ![alt](https://raw.githubusercontent.com/krisstianef/study/main/full-stack-development/web-design/assets/image.png) | ![alt](https://raw.githubusercontent.com/krisstianef/study/main/full-stack-development/web-design/assets/image-1.png) | ![alt](https://raw.githubusercontent.com/krisstianef/study/main/full-stack-development/web-design/assets/image-2.png) |

|  |  |
|--|--|
| ![exaltample](https://raw.githubusercontent.com/krisstianef/study/main/full-stack-development/web-design/assets/image-3.png) | ![alt](https://raw.githubusercontent.com/krisstianef/study/main/full-stack-development/web-design/assets/image-4.png) |

| Kerning | Tracking | Leading |
|--|--|--|
| ![kerning](https://raw.githubusercontent.com/krisstianef/study/main/full-stack-development/web-design/assets/image-5.png) | ![tracking](https://raw.githubusercontent.com/krisstianef/study/main/full-stack-development/web-design/assets/image-7.png) | ![leading](https://raw.githubusercontent.com/krisstianef/study/main/full-stack-development/web-design/assets/image-6.png) |


### System Fonts

### Specific fonts

| Font | Type | Usually available on |
| --- | --- | --- |
| `"Arial"` | sans-serif | Windows, macOS |
| `"Helvetica"` | sans-serif | macOS |
| `"Verdana"` | sans-serif | Windows, macOS |
| `"Tahoma"` | sans-serif | Windows |
| `"Trebuchet MS"` | sans-serif | Windows, macOS |
| `"Segoe UI"` | sans-serif | Windows |
| `"Roboto"` | sans-serif | Android, ChromeOS |
| `"Times New Roman"` | serif | Windows, macOS |
| `"Georgia"` | serif | Windows, macOS |
| `"Garamond"` | serif | Often available, not guaranteed |
| `"Courier New"` | monospace | Windows, macOS |
| `"Consolas"` | monospace | Windows |
| `"Menlo"` | monospace | macOS |
| `"Monaco"` | monospace | macOS |
| `"Lucida Console"` | monospace | Windows |

### Font families

| Family | Meaning |
| --- | --- |
| `system-ui` | The OS default UI font |
| `sans-serif` | Any font without serifs |
| `serif` | Any font with serifs |
| `monospace` | Any fixed-width font |
| `cursive` | Any handwriting-style font |
| `fantasy` | Any decorative font |

<details open>
<summary> <b>Recommended safe stacks</b> </summary>

```css
/* Modern UI */
font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
```
```css
/* Classic sans-serif */
font-family: Arial, Helvetica, sans-serif;
```
```css
/* Readable serif */
font-family: Georgia, "Times New Roman", serif;
```
```css
/* Code */
font-family: Consolas, Menlo, Monaco, "Courier New", monospace;
```

</details>

### External Fonts

**Using `link` element**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900&display=swap" rel="stylesheet">
```
```css
.roboto-thin {
  font-family: "Roboto", sans-serif;
  font-weight: 100;
  font-style: normal;
}
```

**Using `@import`**
```css
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900&display=swap');
```


## Color

| Format | Example | Description |
| --- | --- | --- |
| Named color | `red` | One of 148 predefined names (below). |
| Hex | `#ff0000`, `#f00` | RGB in hexadecimal. |
| `rgb()` / `rgba()` | `rgb(255,0,0)`, `rgba(255,0,0,0.5)` | Red, green, blue (+ alpha). |
| `hsl()` / `hsla()` | `hsl(0,100%,50%)` | Hue, saturation, lightness (+ alpha). |
| `transparent` | `transparent` | Fully transparent (= `rgba(0,0,0,0)`). |
| `currentColor` | `currentColor` | Inherits the element’s `color`. |

## Gradients

Gradients are **images**  
Usage in `background` or `background-image` - **not** in `background-color`

| Type | Syntax | Description |
| --- | --- | --- |
| `linear-gradient()` | `linear-gradient(angle \| to side, color-stop...)` | Gradient along a straight line |
| `radial-gradient()` | `radial-gradient(shape size at position, color-stop...)` | Gradient radiating from a center point |
| `conic-gradient()` | `conic-gradient(from angle at position, color-stop...)` | Gradient rotated around a center point |
| `repeating-linear-gradient()` | same as linear, but repeats | Repeating linear stripes |
| `repeating-radial-gradient()` | same as radial, but repeats | Repeating radial rings |
| `repeating-conic-gradient()` | same as conic, but repeats | Repeating conic sectors |


## AT-Rules

Statements that provide instructions to the browser

### @font-face

```css
@font-face { 
  /* Descriptors */ 
}
```

| descriptor | usage |
|--|--|
| `font-family` | `font-family: "MyCustomFont";` |
| `src` | `src: url("path/to/font") format() tech(color-COLRv1);`<br> format: `collection`, `embedded-opentype`, `opentype`, `svg`, `truetype`, `woff`, `woff2` <br> tech (of the font resource): `tech(color-COLRv1)` |
|  |  |

### @import

```css
@import url()
```

### @media

```css
@media mediatype and (feature: value) {
  /* CSS rules go here */
}
```


#### Mediatypes

| Type | Description |
| --- | --- |
| `all` | Suitable for all devices. Default if no media type is specified. |
| `print` | Intended for paged material and documents viewed in print preview mode. |
| `screen` | Intended primarily for screens. |


#### Media Features

| Feature | Values | Description |
| --- | --- | --- |
| `aspect-ratio` | `<ratio>` e.g. `16/9`; also `min-aspect-ratio`, `max-aspect-ratio` | Ratio between the viewport's width and height |
| `orientation` | `portrait`, `landscape` | Whether the viewport is taller (`portrait`) or wider (`landscape`) |
| `resolution` | `dpi`, `dpcm`, `dppx`; also `min-resolution`, `max-resolution` | Pixel density of the output device (dots per inch / cm / px) |
| `hover` | `none`, `hover` | Whether the **primary** input mechanism can hover over elements |
| `any-hover` | `none`, `hover` | Whether **any** available input mechanism can hover |
| `pointer` | `none`, `coarse`, `fine` | Accuracy of the **primary** pointing device |
| `any-pointer` | `none`, `coarse`, `fine` | Accuracy of **any** available pointing device |
| `prefers-color-scheme` | `light`, `dark` | Detects whether the user requested a light or dark color theme |
| `prefers-reduced-motion` | `no-preference`, `reduce` | Detects whether the user asked the OS to minimize animation |
| `width` / `min-width` / `max-width` | length (`px`, `em`, …) | Viewport width |
| `height` / `min-height` / `max-height` | length (`px`, `em`, …) | Viewport height |
| `display-mode` | `browser`, `minimal-ui`, `standalone`, `fullscreen` | How the app is displayed (useful for PWAs) |

**Logical Operators in @media:**  
- `and` operator combines multiple media features  
- `not` and `only` negate a query  
- `only` isolate a query  

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

#### Media Breakpoints

`@media screen and (min-width: 768px)`

A popular set of breakpoints corresponds to common device categories:
- Small devices (smartphones): `up` to `640px`
- Medium devices (tablets): `641px` to `1024px`
- Large devices (desktops): `1025px` and `larger`

More granular approach, using breakpoints like:
- Extra small devices: `up` to `576px`
- Small devices: `577px` to `768px`
- Medium devices: `769px` to `992px`
- Large devices: `993px` to `1200px`
- Extra large devices: `1201px` and `larger`

Some other common examples for breakpoints:
- Extra small device: `under 576px`
- Small device: `more than or equal to 576px`
- Medium device: `more than or equal to 768px`
- Large device: `more than or equal to 992px`
- Extra large device: `more than or equal to 1200px`
- Extra extra large device: `more than or equal to 1400px`


### @property

```css
@property --property-name {
  syntax: '<type>';
  inherits: true | false;
  initial-value: <value>;
}
```

- `<type>`: `<color>`, `<length>`, `<number>`, `<percentage>`, `angle` or more complex types
- `inherits` specifies whether the property should inherit its value from its parent element
- `initial-value` sets the default value of the property


### @keyframes

```css
@keyframes animation-name {
  0% {
    property: value;
  }
  100% {
    property: value;
  }
}
```

