

CSS
===

Table of Contents
-----------------
1. [Approach](#approach)
2. [Whitespace](#whitespace)
3. [Selectors](#selectors)

<a name="#approach"></a>
1. Approach
-----------

This styleguide is based off of listening to some of the smartest people in the industry.
It focuses on making performant, consistent, scalable and maintainable CSS.
We all have our opinions and preferences, but have tried our best to put those aside
to benefit the greater good with the current data at hand. This is a living document
and we welcome contribution. The better the input the better the output. Feel free to
help us get it right.

<a name="#whitespace"></a>
2. Whitespace
-------------
* Separate selector from bracket with one space
* Soft tabs of four spaces
* Separate property from value with one space after the `:`

```css
    .btn {
        background: #fff;
    }
```


<a name="#selectors"></a>
3. Selectors
------------

TopCoat is designed to be modular and component focused. The styles are created to be
as portable as possibe while keeping performance as the top goal.

* Do not use IDs, ever ( portability )
```css

    // NO
    #header {
        position: absolute;
    }

```

* Do not use tag selectors, ever ( reserve this for user defined resets )
```css
    // NO
    ul li {
        color: blue;
    }
```

* Do not overqualify
```css
    // NO
    ul li.button.large.blue {
        background: salmon;
    }
```

* Use class names
```css
    // YES
    .list-item {
        border: 1px solid #666;
    }
```

* Use a component based naming convention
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

Research by importance of inclusion:
* [Github CSS performance](https://vimeo.com/54990931)
* [Idiomatic CSS](https://github.com/necolas/idiomatic-css)
* [SUIT CSS component methodology](https://github.com/necolas/suit)
* [KSS style comments](https://github.com/kneath/kss)
* [CSS Wizardy](https://github.com/csswizardry/CSS-Guidelines)
* [CSS Property Order](http://css-tricks.com/poll-results-how-do-you-order-your-css-properties/)
* [CSSLint](https://github.com/stubbornella/csslint)
* [RECESS](http://twitter.github.com/recess/)
* [Styleguide Reference list](http://css-tricks.com/css-style-guides/)
