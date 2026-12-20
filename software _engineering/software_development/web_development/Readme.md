#

```
Load HTML --> parse HTML -------------------------------------------------------------------> Document Object Model(DOM) -------
                |                                                                                                               |
                |                                                                                                               |
              Load CSS -----> Parse CSS ----------------------------------------------------> CSS Object Model(CSSOM)-----------|
                              1. Resolve conflict CSS declarations(cascade)                                                     |
                              2. Process final CSS values                                                                       |
                                                                                                                                |
                                                                                                                                |
                                  Website rendering <--------------------------------------------   Render Tree <---------------|
```

**Parse CSS** -

1. _Resolve conflict CSS declarations(cascade)_ - Cascade is the process of combining different stylesheets and resolving conflicts between different CSS rules and declarations, when more than one rule applies to certain element.

importance > specificity > source order

- `importance`:-
  1. User !important declarations.
  2. Author!important declarations.
  3. Author declarations
  4. User declarations.
  5. Default browser declarations.

- `Specificity` -
  1. Inline styles
  2. IDs
  3. classes, pseudo-classes, attribute.
  4. Elements, peudo-elemnts.

- `source order` - The last declaration in the code will override all other declarations and will be applied.

2. _Process final values_ : -

Declared value(author declarations) -> Cascaded value(after cascade) -> specified value(default) -> Computed value(convert relative values to obsolete) -> used value(final calculations,based on layout)

Converting units from relative to absolute(px) -

%(fonts) - 150% - (x% \* parent's computed font-size) ---- 24px
%(lengths) - 10% - (x% \* parent's computed width) - 100px
em(font) - 3em - (x \* parent's computed font-size) - 72px(3 \* 24)
em(font) - 3em - (x \* parent's computed lenght) - 48px
rem(font) - 10rem - (x \* root computed font-size) - 160px
vh - 90vh - x \* 1% of viewport width - 90% of current viewport height
vw - 80vw - x \* 1% of viewport width - 80% of current viewport width

Eah value has an initial value, used if nothing is declared(and if there is no inheritance).
Brwosers specify a root font-size for each page(usually 16px).
percentage and relative are usually converted to pixels.

## Pillars of Good website

1. Responsive design - Fluid layouts, Media queries, Responsive images, correct units, desktop-first vs mobile-first.
2. Maintainable and scalable code - clean, reusable,organize files,name classes, structure HTML.
3. Web performance - Less HTTP requests, less code, comptress code, use CSS preprocessor, less images, compress images.

Responsive websites
Layout grid systems
Frontend design frameworks - Material UI,Semantic UI, Ant design
SSO & JWT
SEO principles
Frontend tooling - JEST, Enzyme
user-friendly & accessible web apps
automated tests & toling - jest, cypress, playwright jasmine
use web dev tools to investigate errors, network requests, performance issues, app failures
sematic HTML, CSS & modern web dev
SCSS & preprocessing approaches
content management systems - drupal, wordpress
