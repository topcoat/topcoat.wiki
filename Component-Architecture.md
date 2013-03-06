Component Architecture
======================

Table of contents
-----------------
1. [Approach](#approach)
2. [Overview](#overview)
3. [Base Controls](#base-controls)
4. [Themes](#themes)
5. [Variables](#variables)
6. [Style Overrides](#style-overrides)

---

<a name="approach"></a>
Approach
--------

This architecture is based off of many years of learnings  _*Read failures_.
The goals of this approach are to supply performant, testable, customizable and toolable
CSS components. This is a living document and we welcome contributions. The better the
input the better the output. Feel free to help us get it right.

---

<a name="overview"></a>
Overview
--------
TopCoat is made up of base controls, platform specific styles, themes and a build
script to stitch them all together.

---

<a name="base-controls"></a>
Base controls
-------------

These are css selectors that reset and normalize browser defaults to enable
easy overriding of styles. These controls are basically a clean slate for you to
style on top of. They strive to be as close to the metal as we can get them so that
they can double as our baseline test cases.

```css

%button {
    position: relative;
    display: inline-block;
    padding: 0 0.75em;
    margin: 0;
    overflow: hidden;
    font: inherit;
    color: inherit;
    text-align: center;
    text-decoration: none;
    text-overflow: ellipsis;
    white-space: nowrap;
    vertical-align: middle;
    cursor: pointer;
    background: transparent;
    border: none;
    box-sizing: border-box;
    background-clip: padding-box;
    user-select: none;
}

```

---

<a name="themes"></a>
Themes
------

Themes are comprised of style overrides, variables, transitions and layouts for
acheiving your custom look and feel. Themes are interchangable and customizable.
Meaning you can either change the values of the default topcoat-theme or make your
own style overrides.

---

<a name="variables"></a>
Variables
---------

Variables expose the customizable parts of a theme. The topcoat-theme exposes multiple
levels of customization.
* Global level
    - variables that effect all style overrides
* Theme level
    - variables for defining alternate versions of a theme such as dark and light
* Component level
    - variables for a specific component

```css

/* Global Variables */
:root {
    var-font-size = 16px
    var-line-height = 48px
    var-letter-spacing = 1px
    var-vertical-align = top
    var-font-size--large = 1.3rem
    var-line-height--large = 3.9000000000000004rem
}

```

```css

/* Theme variables */
:root {
    var-color = #c6c8c8
    var-text-shadow = 0 -1px rgba(0, 0, 0, 0.69)
    var-background-color = #595b5b
    var-background-color--down = #595b5b
    var-border = 1px solid rgba(0, 0, 0, 0.36)
    var-box-shadow = inset 0 1px rgba(255, 255, 255, 0.12)
    var-box-shadow--down = inset 0 1px rgba(0, 0, 0, 0.18)
}

```

---

<a name="style-overrides"></a>
Style overrides
---------------

Style overrides use variables to apply the look of your theme to the base reset components.

```css

.topcoat-button {
    %button
    height 48px
    padding 0 20px
    margin 5px 5px
    font-size var-font-size
    line-height var-line-height
    letter-spacing var-letter-spacing
    color var-color
    text-shadow var-text-shadow
    vertical-align var-vertical-align
    background-color var-background-color
    border var-border
    border-radius 6px
}

```

---
