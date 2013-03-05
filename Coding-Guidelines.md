CSS
===

Table of Contents
-----------------
1. [Approach](#approach)
2. [Whitespace](#whitespace)
3. [Format](#format)
4. [Selectors](#selectors)
5. [Comments](#comments)
6. [Property Order](#property-order)
7. [Layout](#layout)
8. [Research](#research)

---

<a name="approach"></a>
1. Approach
-----------

This coding guide is based off of [listening](#research) to some of the smartest people in the industry.
It focuses on making performant, consistent, scalable and maintainable CSS.
We all have our opinions and preferences, but have tried our best to put those aside
to benefit the greater good with the current data at hand. This is a living document
and we welcome contribution. The better the input the better the output. Feel free to
help us get it right.

---

<a name="whitespace"></a>
2. Whitespace
-------------

Use [2][consistent](#2) whitespace.

* Soft tabs of four spaces

```css
    .btn {
        background: #fff;
    }
```

---

<a name="format"></a>
3. Format
---------
Use consistent formatting in order to increase understanding and [2][legibility](#2)

* One selector per line
* Use one space between selector and first bracket
* Use one space between property and value after `:`
* Always add a semicolon after property value
* Use double quotes
* Do not specify units for a zero value
* Include a space after each comma in a comma separated property list
* Separate each ruleset by an empty line

```css

selector-1,
.selector-2 {
    -webkit-box-sizing: border-box;
    -moz-box-sizing: border-box;
    box-sizing: border-box;
    display: block;
    font-family: helvetica, arial, sans-serif;
    color: #333;
    background: #fff;
    background: linear-gradient(#fff, rgba(0, 0, 0, 0.8));
}

.selector-a,
.selector-b {
    padding: 10px;
}

```

---

<a name="selectors"></a>
4. Selectors
------------

TopCoat is designed to be modular and component focused. The styles are created to be
as portable as possibe while keeping performance as the top goal.

* Do not use IDs, ever to increase [5][portability](#5)
```css
    /* NO */
    #header {
        position: absolute;
    }

```

* Do not use tag selectors, ever to increase [5][portability](#5) and it can impact [1][performance](#1) _*see over qualified_
```css
    /* NO */
    header {
        color: blue;
    }
```

* Do not over qualify selectors because it impacts [1][performance](#1)
```css
    /* NO */
    ul li.button.large.blue {
        background: salmon;
    }
```

* Use class names for specificity to increase [1][performance](#1)
```css
    /* YES */
    .list-item {
        border: 1px solid #666;
    }
```

* Use component oriented naming [3][conventions](#3)
```css

    /*
     * Base reset components
     * Use the naming convention:
     * {component}-{name}__{subcomponent}--{modifier}
     * 
     */

    /* Component */
    .button-group

    /* Component Modifier */
    .button-group--large

    /* Subcomponent */
    .button-group__button

    /* Subcomponent Modifier */
    .button-group__button--quite

    /*
     * Themed components
     * Use the naming convention:
     * {theme}-{component}-{name}__{subcomponent}--{modifier}
     */

    /* Component */
    .topcoat-button-group

    /* Component Modifier */
    .topcoat-button-group--large

    /* Subcomponent */
    .topcoat-button-group__button

    /* Subcomponent Modifier */
    .topcoat-button-group__button--cta

```

---

<a name="comments"></a>
5. Comments
--------

We depend on [4][kss](#4) comments in order to generate a style guide from the css.
```css


    /* =========================
        Buttons
        ==========================*/

    /*
    * 1.0 TopCoat Button
    *
    * TopCoat button is a basic themed button
    *
    * :active - button when active
    * :disabled - button when disabled
    * .is-disabled - the same as :disabled used to set a button disabled with js
    *
    * Examples:
    *
    *         <a class="topcoat-button {{modifier}}">Button</a>
    *
    */

    .topcoat-button {
       background-color: #595b5b;
    }

    .topcoat-button:active {
        background-color: #404141;
    }


    /*
    * 1.1 TopCoat Button Group
    *
    * TopCoat button is a basic themed button group
    *
    * :disabled - button when disabled
    * .is-disabled - the same as :disabled used to set a button disabled with js
    *
    * Examples:
    *
    *       <div class="topcoat-button-group {{modifier}}">
    *           <a class="topcoat-button">First</a>
    *           <a class="topcoat-button">Second</a>
    *           <a class="topcoat-button">Third</a>
    *       </div>
    *
    */

    .topcoat-button-group {
        border: 1px solid #666;
    }

```

---

<a name="property-order"></a>
6. Property Order
-----------------

Property order should be in [2][structural](#2) order of importance.

```css

.selector {
    /* Positioning */
    position: absolute;
    z-index: 10;

    /* Display & Box Model */
    display: inline-block;
    overflow: hidden;
    box-sizing: border-box;
    width: 100px;
    height: 100px;
    padding: 10px;
    border: 10px solid #333;
    margin: 10px;

    /* Visual styles */
    background: #000;
    color: #fff;
    font-family: sans-serif;
    font-size: 16px;
    text-align: right;

    /* Vendor prefixed styles */
    -webkit-user-select: none;
}

```

---


<a name="layout"></a>
7. Layout
------
Layout should be handled by a layout specific class. You should not mix layout and
visual styling in one class definition.

```css
.topcoat-header--dark {
    background: #c6c8c8;
}

/* ... Layout section */

.span-3 {
    width: 33.333%
}

```

```html
    <header class="topcoat-header--dark span-3"></header>
```

---

<a name="research"></a>
8. Research
--------

By importance of inclusion:

* [<a name="1">1</a>][Github CSS performance](https://vimeo.com/54990931)
* [<a name="2">2</a>][Idiomatic CSS](https://github.com/necolas/idiomatic-css)
* [<a name="3">3</a>][SUIT CSS component methodology](https://github.com/necolas/suit)
* [<a name="4">4</a>][KSS style comments](https://github.com/kneath/kss)
* [<a name="5">5</a>][CSS Wizardy](https://github.com/csswizardry/CSS-Guidelines)
* [<a name="6">6</a>][CSS Property Order](http://css-tricks.com/poll-results-how-do-you-order-your-css-properties/)
* [<a name="7">7</a>][CSSLint](https://github.com/stubbornella/csslint)
* [<a name="8">8</a>][RECESS](http://twitter.github.com/recess/)
* [<a name="9">9</a>][Styleguide Reference list](http://css-tricks.com/css-style-guides/)