*More on [CSS Review](https://www.freecodecamp.org/learn/responsive-web-design-v9/review-css/review-css)*


- [Absolute and relative units](#absolute-and-relative-units)
- [Selectors](#selectors)
- [Properties](#properties)
  - [Borders](#borders)
  - [Font](#font)
  - [Alignment](#alignment)
  - [Margins](#margins)
  - [Paddings](#paddings)
  - [Lists](#lists)
  - [Display \& Layout](#display--layout)
  - [Flexbox](#flexbox)
  - [Transitions \& Transforms](#transitions--transforms)
  - [Interaction \& Effects](#interaction--effects)
- [Calculating Specificity Values](#calculating-specificity-values)


```html
<!-- link to stiles.css in html -->
<link rel="stylesheet" href="styles.css">
```

```css
selector {
  property: value;
}
```

```css
/* comment */
```

> **`color`** HEX, rgb(), rgba()  
> `linear-gradient(to direction, color1, color-stop2, ...);`  
> `radial-gradient(shape size at position, color1, color2, ...)`

## Absolute and relative units

> `px` `%`
> 
> ---
> **viewport-relative** 1vh = 1% of the viewport's  
> - `hv` (viewport height)  
> - `hw` (viewport width) 
>   
> ---
> **`em`s** good cases in modular components like buttons or cards  
> - `rem` (relative to the font size of the root element)  `1rem = 20px`
> - `em` (relative to the font size of the element)
> ---
> **Other types of absolute units:**
> - `in` (inches) unit `= 96px`
> - `cm` (centimeters) `= 25.2/64 of an inch`
> - `mm` (millimeters) `= 1/10th of a centimeter`
> - `q` (quarter-millimeters) `= 1/40th of a centimeter`
> - `pc` (picas) `= 1/6th of an inch`
> - `pt` (points) `= 1/72th of an inch`
> 
>   
> `calc(expression)` function

## Selectors

| selector | value | description |
| -- | -- | -- |
| `html element` |  |  |
| `.class-name` |  |  |
| `#id-name` |  |  |

| pseudo-selector/class | selector |  |
| -- | -- | -- |
| `:visited` | a |  |
| `:hover` | a |  |
| `:active` |  |  |
| `:link` |  |  |
| `:focus` |  |  |


| combinator | description |
| -- | -- |
| `space` | **2nd** element inside 1st |
| `, ` | additional selector |
| `>` | select elements that are direct children of a specified parent element |
| `+` | selects an element that immediately follows a specified sibling element |
| `~` | selects all siblings of a specified element that come after it |

## Properties

```css
  property: value;
```

| property | value | description |
| -- | -- | -- |
| color |  |  |
background | all next
background-color |  |  |
background-image | `url()` |  |
background-size | `contain` `cover`
background-repeat | `no-repeat` `repeat-x/y`
background-position | `top` `bottom` `left` `right` `center`
background-attachment | `scroll` (default),  `fixed`

| property | value | description |
| -- | -- | -- |
| width | `px` |  |
| height | `px` |  |
| min-width | `px` |  |
| min-height | `px` |  |
| max-width | `px` |  |
| max-height | `px` |  |

### Borders

| property | value | description |
| -- | -- | -- |
| border | `px` `style` `color` |  |
| border-top | `px` `style` `color` | set border to top |
| border-right | `px` `style` `color` | set border to right |
| border-bottom | `px` `style` `color` | set border to bottom |
| border-left | `px` `style` `color` | set border to left |
| border-style | `none`, `solid`, `dashed`, `dotted`, `double`, `groove`, `ridge`, `inset`, `outset` |  |
| border-color | `color` | set border's color |
| border-radius | `px` | set border's radius |
| outline | `px` `style` `color` | no dimensions |


### Font

| property | value | description |
| -- | -- | -- |
| font-family |  |  |
| font-style | `bold` `italic` `normal` |  |
| font-size | px |  |
| text-decoration | `underline` `none` |

### Alignment

| align property | value | description |
| -- | -- | -- |
| text-align | left/center/right |  |
align-items | center |  |

### Margins

| Margin | value | description |
| -- | -- | -- |
| margin | `px/auto` | `2 values`: 1st `top bottom`, 2nd `left right` |
| margin-top | `px/auto` | `3 values`: 1st `top`, 2nd `left right`, 3rd `bottom` |
| margin-right | `px/auto` | `4 values`: `top right bottom left` |
| margin-bottom | `px/auto` |  |
| margin-left | `px/auto` |  |

> ***margins** is **outside** - create space between the border of an element and its neighboring elements*


### Paddings

| Padding | value | description |
| -- | -- | -- |
| padding | `px/auto` | `2 values`: 1st `top bottom`, 2nd `left right` |
| padding-top | `px/auto` | `3 values`: 1st `top`, 2nd `left right`, 3rd `bottom` |
| padding-right | `px/auto` | `4 values`: `top right bottom left` |
| padding-bottom | `px/auto` |  |
| padding-left | `px/auto` |  |

> ***padding** is **inside** - create space between the content of an element and its border*

### Lists

| property | value | description |
| -- | -- | -- |
| line-height |  | for `li` element |
| list-style |  |  |
| list-style-type |square |change bullet in unordered | list| 
| list-style-position |  |  |
| list-style-image |  |  |

Here’s a completed and sorted CSS guide for the properties you listed. Missing descriptions are filled in, and related properties are grouped together.

### Display & Layout

| Property | Common values | Description |
| --- | --- | --- |
| `display` | `block`, `inline`, `inline-block` | Sets how an element is rendered in the document flow. |
| `display: block` | — | Element takes full width, starts on a new line; respects width/height/margins. |
| `display: inline` | — | Element flows within text; width/height and vertical margins have no effect. |
| `display: inline-block` | — | Flows inline like text but accepts width, height, margins, and padding. |

### Flexbox

| Property | Common values | Description |
| --- | --- | --- |
| `flex-direction` | `row`, `column`, `row-reverse`, `column-reverse` | Sets the main axis direction of flex items. |
| `flex-wrap` | `nowrap`, `wrap`, `wrap-reverse` | Allows flex items to wrap onto multiple lines. |
| `justify-content` | `flex-start`, `center`, `space-between`, `space-around`, `space-evenly` | Aligns flex items along the main axis. |
| `gap` | `px`, `rem`, `%` | Sets spacing between flex/grid items (row and column gap). |

### Transitions & Transforms

| Property | Common values | Description |
| --- | --- | --- |
| `transition` | `property duration timing-function delay` | Animates changes to CSS properties smoothly. Example: `background 0.3s ease`. |
| `transform` | `translate()`, `translateY()`, `scale()`, `rotate()` | Moves, scales, or rotates an element without affecting layout. Example: `translateY(-50%)` centers vertically. |

### Interaction & Effects

| Property | Common values | Description |
| --- | --- | --- |
| `cursor` | `pointer`, `default`, `text`, `not-allowed` | Changes the mouse cursor when hovering over an element. `pointer` = clickable. |
| `box-shadow` | `offset-x offset-y blur spread color` | Adds a shadow around an element’s box. Example: `0 4px 8px rgba(0,0,0,0.2)`. |


## Calculating Specificity Values 

| Specificity Values | `(a, b, c, d)` | 0 or 1 |
| -- | -- | -- |
| `a` | Inline styles | have the highest weight, contributing a value of 1 to the first part of the specificity value |
| `b` | ID selectors | carry the next highest weight, with each ID contributing 1 to the second part of the specificity value |
| `c` | Class selectors, attribute selectors, and pseudo-classes | carry moderate weight, with each contributing 1 to the third part of the specificity value |
| `d` | Type selectors and pseudo-elements | have the lowest weight, with each contributing 1 to the fourth part of the specificity value |
| `*` | Universal selector | contributes 0 to the specificity calculation and does not affect specificity |

*Сравнение идёт слева направо — больше значение в `a` важнее, чем любые суммы в `b`, `c`, `d` и т. д.*

| keyword | `property: value !keyword` |
| -- | -- |
| `!important` | used to give a style rule the highest priority |