I've leveraged some layouts from [**every layout**](https://every-layout.dev/) & combined with my own grid based styling. The idea is to create powerful CSS that is scalable and fast to write.

## HTML
Pages are built upon the idea of rows, the styling establishes an outer grid: ``.grid-row``, and a inner ``.grid``. The outer ``.grid-row`` has  26 columns, the first and last are gutter columns, and can spread as far as needed, whereas the 24 inner columns have a maximum width. The inner ``.grid`` is placed on the 26 column grid row to create columns of varying widths. 

## ``.grid-row``
The CSS grid applied to `.grid-row` is a 26 column grid, 24 have a maximum width, 
```scss
  .grid-row {
    align-items: stretch;
    display: grid;
    grid-auto-flow: dense;
    grid-auto-rows: minmax(min-content, max-content);
    grid-template-columns: [full-start] minmax(calc(calc(100% - 1500px) / 2), 1fr) [main-start] repeat(12, [col-start] 1fr) [main-end] minmax(calc(calc(100% - 1500px) / 2), 1fr) [full-end];
    grid-template-rows: auto;
    margin: 0 auto var(--gridsize) auto;
    max-width: calc(var(--measure) * 5);
    position: relative;
  }
```

`.grid-row` is a wrapper for as many `.grid` elements as you want. Each `.grid` element can be set to a different widths: `xxx-narrow`, `xx-narrow`, `x-narrow`, `narrow`, `standard`, `wide`, `x-wide` , `xx-wide` & `xxx-wide`.

In this image you can see the different widths: the top row is `.xxx-wide`, the second row is `.xx-wide` and the bottom row is aligned to the `.standard` width

The two outermost spread to as large a possible. This is used control the `.grid` width options:
```scss
.grid-row{
  .grid{
    &.xxx-narrow {
      grid-column-start: 9;
      grid-column-end: 19;
     }
    &.xx-narrow {
      grid-column-start: 8;
      grid-column-end: 20;
    }
    &.x-narrow { 
      grid-column-start: 7;
      grid-column-end: 21;
    }
    &.narrow { 
      grid-column-start: 6;
      grid-column-end: 22;
    }

    grid-column-start: 5;
    grid-column-end: 23;

    &.wide{ 
      grid-column-start: 4;
      grid-column-end: 24;
    }
    &.x-wide {
      grid-column-start: 3;
      grid-column-end: 25;
    }
    &.xx-wide{
      grid-column-start: 2;
      grid-column-end: 26;
    }
    &.xxx-wide{
      grid-column-start: 1;
      grid-column-end: 27;
    }
  }
}

```
This approach allows flexibility when building up pages with combinations of coloured backgrounds and different margins.
````html
<article class="grid-row">
    <section class="grid"><!-- automatic column number -->
        <div><!-- --></div>
        <div><!-- --></div>
        <div><!-- --></div>
    </section>
</article>
````
Any HTML elements can be used with the same class set up
````html
<header class="grid-row">
    <nav class="grid">
        <address><!-- --></address>
        <video><!-- --></video>
        <div><!-- --></div>
    </nav>
</header>
````
Successive rows can be used to create whole pages
```html
<article class="grid-row">
    <section id="title" class="grid"> <!-- One Column -->
        <div><!-- --></div>
    </section>
    <section id="text" class="grid"> <!-- Two Columns -->
        <figure><!-- --></figure>
        <div><!-- --></div>
    </section>
    <section id="gallery" class="grid"> <!-- Four Columns -->
        <figure><!-- --></figure>
        <figure><!-- --></figure>
        <figure><!-- --></figure>
        <figure><!-- --></figure>
    </section>
</article>
```

By default, they are set to the `standard` width, which doesn't need to be declared
```html
<article class="grid-row">
    <section class="grid">
        <div><!-- --></div>
        <div><!-- --></div>
        <div><!-- --></div>
    </section>
    <section class="grid align-wide">
        <div><!-- --></div>
        <div><!-- --></div>
        <div><!-- --></div>
    </section>
    <section class="grid align-full">
        <div><!-- --></div>
        <div><!-- --></div>
        <div><!-- --></div>
    </section>
</article>
```
`.grid-row`'s can be separated out to allow for further separation when wanting to apply different background colours or images that should span full width
```html
<article>
    <section class="grid-row bg-primary-main">
        <div class="grid align-wide">
            <div><!-- --></div>
            <div><!-- --></div>
        </div>
    </section>
    <section class="grid-row">
        <div class="grid">
            <div><!-- --></div>
            <div><!-- --></div>
        </div>
    </section>
    <section class="grid-row bg-primary-main">
        <div class="grid align-wide">
            <div><!-- --></div>
            <div><!-- --></div>
        </div>
    </section>
</article>
```
---
## ``.grid``
The `.grid` inside of the `.grid-row` by default automatically sets the column number for it's contents to match the number of child elements with a minimum width of 250px
````scss
grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
````
```html
<article class="grid-row">
    <section class="grid">
        <div><!-- --></div>
        <div><!-- --></div>
    </section>
</article>
```
These classes can be used to alter the minimum block width like below, the default is ``250px``
```scss
.tiny-blocks / 10px;
.small-blocks / 200px;
.default-blocks / 250px; // the default, no need to declare
.medium-blocks / 350px;
.large-blocks / 450px;
```

These classes can be used to enforce column structures like below
```scss
.has-one-column
.has-two-columns
.has-three-columns
.has-four-columns
.has-five-columns
.has-six-columns
```
```html
<article class="grid-row">
    <section class="grid has-two-columns">
        <div><!-- --></div>
        <div><!-- --></div>
    </section>
</article>
```
Some of these layouts have modifier classes to adjust the ratios of the column structure
```html
<article class="grid-row">
    <section class="grid has-two-columns">
        <div><!-- --></div>
        <div><!-- --></div>
    </section>
    <section class="grid has-two-columns left-wide">
        <div><!-- --></div>
        <div><!-- --></div>
    </section>
    <section class="grid has-two-columns right-wide">
        <div><!-- --></div>
        <div><!-- --></div>
    </section>
</article>
```
It will enforce the column layout regardless of the number of child elements.
```html
<article class="grid-row">
    <section class="grid has-three-columns">  <!-- Still three columns -->
        <div><!-- --></div>
        <div><!-- --></div>
        <div><!-- --></div>
        <div><!-- --></div>
        <div><!-- --></div>
        <div><!-- --></div>
    </section>
</article>
```