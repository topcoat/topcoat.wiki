

CSS
===

Table of Contents
-----------------
1. [Approach](#approach)
2. [Whitespace](#whitespace)
3. [Selectors](#selectors)
4. [Comments](#comments)
4. [Research](#research)

---

<a name="#approach"></a>
1. Approach
-----------

This coding guide is based off of listening to some of the smartest people in the industry.
It focuses on making performant, consistent, scalable and maintainable CSS.
We all have our opinions and preferences, but have tried our best to put those aside
to benefit the greater good with the current data at hand. This is a living document
and we welcome contribution. The better the input the better the output. Feel free to
help us get it right.

---

<a name="#whitespace"></a>
2. Whitespace
-------------

Use [consistent](#2) whitespace.

* Separate selector from bracket with one space
* Soft tabs of four spaces
* Separate property from value with one space after the `:`

```css
    .btn {
        background: #fff;
    }
```

---

<a name="#selectors"></a>
3. Selectors
------------

TopCoat is designed to be modular and component focused. The styles are created to be
as portable as possibe while keeping performance as the top goal.

* Do not use IDs, ever ( portability )
```css
    /* NO */
    #header {
        position: absolute;
    }

```

* Do not use tag selectors, ever ( reserve this for user defined resets )
```css
    /* NO */
    header {
        color: blue;
    }
```

* Do not overqualify for [performance](#1)
```css
    /* NO */
    ul li.button.large.blue {
        background: salmon;
    }
```

* Use class names
```css
    /* YES */
    .list-item {
        border: 1px solid #666;
    }
```

* Use [SUIT](#3) style OOCSS naming convention
```css

    /*
     * Base reset components
     */

    /* Component */
    .button-group

    /* Component Modifier */
    .button-group--large

    /* Subcomponent */
    .button-group_button

    /* Subcomponent Modifier */
    .button-group_button--quite

    /*
     * Themed components
     */

    /* Component */
    .topcoat-button-group

    /* Component Modifier */
    .topcoat-button-group--large

    /* Subcomponent */
    .topcoat-button-group_button

    /* Subcomponent Modifier */
    .topcoat-button-group_button--cta

```

---

<a name="#comments"></a>
Comments
--------

We depend on [kss](#4) comments in order to generate a style guide from the css.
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

<a name="#research"></a>
Research
--------

By importance of inclusion:

<a name="#1"></a>
* [1][Github CSS performance](https://vimeo.com/54990931)
<a name="2"></a>
* [2][Idiomatic CSS](https://github.com/necolas/idiomatic-css)
<a name="#3"></a>
* [3][SUIT CSS component methodology](https://github.com/necolas/suit)
<a name="#4"></a>
* [4][KSS style comments](https://github.com/kneath/kss)
<a name="#5"></a>
* [5][CSS Wizardy](https://github.com/csswizardry/CSS-Guidelines)
<a name="#6"></a>
* [6][CSS Property Order](http://css-tricks.com/poll-results-how-do-you-order-your-css-properties/)
<a name="#7"></a>
* [7][CSSLint](https://github.com/stubbornella/csslint)
<a name="#8"></a>
* [8][RECESS](http://twitter.github.com/recess/)
<a name="#9"></a>
* [9][Styleguide Reference list](http://css-tricks.com/css-style-guides/)
