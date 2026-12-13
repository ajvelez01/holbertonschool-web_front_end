# CSS_advanced

## 0. Images

- `images/`: 10 high resolution images from Unsplash, plus `favicon.jpg`, `logo-black.png` and `logo-white.png`.

## 1. Effortless transitions when scrolling

- `styles/1-style.css`: smooth scrolling on the `html` element with `scroll-behavior: smooth`.

## 2. Do you know your color values?

- `styles/2-style.css`: `body` and `a` with color `#161616`, `.visually-hidden` with `display: none`, and `.card-category` and `.section-tagline` with color `#D73953`.

## 3. Reuse and repeat. A programmer's life should be simple with variables

- `styles/3-style.css`: custom properties in `:root` for the color palette, `--text-color` for `body` and anchors, and `--color-primary` for `.card-category` and `.section-tagline`.

## 4. Variables for storing certain font types

- `styles/4-style.css`: `--font-family-base` for `body` and `--font-family-title` for all heading levels, both with the same font list.

## 5. Variables for the font size

- `styles/5-style.css`: `font-size-*` variables in `:root`, `html` at `62.5%` and `body` with `font-size-medium`.

## 6. Variables for the font-weight

- `styles/6-style.css`: `--font-weight-regular` and `--font-weight-bold` in `:root`, `body` with regular weight and headings with bold weight.

## 7. Integrating Google Fonts into the CSS file

- `styles/7-style.css`: `Open Sans` as first choice for `--font-family-base` and `Raleway` as first choice for `--font-family-title`.

## 8. Defining line heights

- `styles/8-style.css`: `--line-height-small`, `--line-height-base` and `--line-height-big` in `:root`, and `body` with `line-height-base`.

## 9. Links are decorated by default, time to remove them

- `styles/9-style.css`: `text-decoration: none` on anchor elements.

## 10. Centering the section titles

- `styles/10-style.css`: `--section-header-align` set to `center` in `:root`, and `.section-header` with `text-align` using that variable.

## 11. Add more styles to the section tagline

- `styles/11-style.css`: `--section-tagline-transform` set to `uppercase` in `:root`, and `.section-tagline` with `font-family-title`, that transform and `font-weight-bold`.

## 12. Adding more styling to the section title

- `styles/12-style.css`: `--section-title-margin` and `--section-title-color` in `:root`, and `.section-title` with `font-family-title`, `font-size-xx-large`, `font-weight-bold`, margin and color from those variables.

## 13. Pseudo Classes

- `styles/13-style.css`: `a[href]` with `:visited` in italic, `:hover` underlined and `:active` with the light grey background.

## 14. Resetting the CSS stylesheet for browser consistency

- `styles/14-style.css`: normalize.css at the top of the file, followed by the rules from task 13.

## 14. Resetting the CSS stylesheet for browser consistency

- `styles/14-style.css`: normalize.css v8.0.1 at the top of the file, followed by the rules from task 13.

## 15. Add universal box-sizing

- `styles/15-style.css`: `box-sizing: border-box` for all elements and their `::before` and `::after`, placed before the `html` rule.

## 16. Styling the container

- `styles/16-style.css`: `.container` with `width: 960px` and equal `auto` left and right margins, placed after `.section-tagline`.

## 17. Section and footer padding

- `styles/17-style.css`: section, section-header, section-body, section-footer and footer padding from `:root` variables, with `section-footer` centered.

## 18. Customizing the navbar

- `styles/18-style.css`: `.navbar-menu` floated right, `.nav` without spacing or list style, `.nav .nav-item` and `.nav .nav-link` styled from `nav-item-*` variables, and a primary color on hover.

## 19. Grid styling and custom variables

- `styles/19-style.css`: `--section-tagline-margin` in `:root`, `.section-tagline` with that margin, `ul.row` without spacing or list style, `.col-1-3` and `.col-1-2` floated left with widths and padding, `.footer-copyright` styled, and `.footer ul` aligned right.

## 20. Clear the grid

- `styles/20-style.css`: `.row::after` with empty content, `display: table` and `clear: both`.

## 21. Simplify the col- selector

- `styles/21-style.css`: `[class^="col-"]` with `float: left` and `padding: 0.5rem`, and `.col-1-3` and `.col-1-2` keeping only their widths.

## 22. Add a dark theme to sections

- `styles/22-style.css`: `[data-section-theme="dark"]` redefines `--text-color` and `--section-title-color` as white, with a black background.

## 23. Fix issues for dark theme

- `styles/23-style.css`: `.footer-address` with `--text-color`, `.social-link` as a block, and `.social-link svg` filled with `--text-color`.

## 24. Add background and hover state to services

- `styles/24-style.css`: `.card-services .card-title` without margin, `.card-services a` as a block with `2rem` padding and light grey background, and a primary background with white text and no decoration on hover.

## 25. Add border to the button

- `styles/25-style.css`: `button-*` variables in `:root`, `.button` with padding, border, font size and color, its hover state, and `--button-color` white in the dark theme.

## 26. Add border radius to images

- `styles/26-style.css`: `.card-testimonial` centered, `.card-avatar` inside it as a 50% radius circle of 10rem, and the `cite` inside `.card-quote` as a block with top padding 1rem and the primary color.

## 27. Styling the section hero

- `styles/27-style.css`: `.section-hero` with a 2-value background size (90rem auto), its `.section-title` with a bottom margin of 5rem, and its `.section-inner` with padding 10rem 40rem 2rem 0.

## 28. Fixing the header and menu navigation bar

- `styles/28-style.css`: six `header-*` variables in `:root`, `.header` padded with `--header-padding`, `.header-logo` positioned with `--header-logo-position`, and its link (`.header-logo a`) positioned with the display, position, top and left variables.

## 29. Styling and custom properties for the nav

- `styles/29-style.css`: `--nav-item-link-hover` set to `--color-white`, `.nav .nav-link::before` as an absolute empty bar with zero width and white background, and on `.nav .nav-item:hover` the bar turns primary and expands to 100% width.

## 29. Styling and custom properties for the nav

- `styles/29-style.css`: `--nav-item-link-hover` set to `--color-white`, `.nav .nav-link::before` as an absolute empty bar with zero width, 0.2rem height and white background, and on `.nav .nav-item:hover` the bar turns primary and expands to 100% width.

## 30. Fix the works section

- `styles/30-style.css`: `.card-work` outer container relative with hidden overflow, image in `card-image` at 30rem height with object-fit cover, `card-inner` absolutely positioned over the card with a hover background, and `card-title` text centered, transparent by default and fully visible on hover, with its link as a block padded 45% and a full-cover `::after` layer.

## 31. Add quotes decoration on testimonials

- `styles/31-style.css`: `.card-testimonial .card-quote` set to relative, and its `::before` as an absolute opening quote (\201C) at -4.5rem top and -1rem left, color #efeded, font size 10rem and z-index -1.

## 31. Add quotes decoration on testimonials

- `styles/31-style.css`: `.card-testimonial > .card-quote` set to relative, and its `::before` as an absolute opening quote (\201C) at -4.5rem top and -1rem left, color #efeded, font size 10rem and z-index -1.

## 32. Incorporating transitions

- `styles/32-style.css`: variables `--transition-duration` and `--transition-cubic-bezier` in `:root`, transform scale on hover for `card-image` (1.2) and `card-outer` (0.95), transitions on the nav bar, the button hover state (color and background-color) and the card image and inner layers.
