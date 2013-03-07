Component Architecture
======================

Table of contents
-----------------
1. [Approach](#approach)
2. [Overview](#overview)
3. [Button Tutorial](#button-tutorial)
4. [Base Controls](#base-controls)
5. [Themes](#themes)
6. [Variables](#variables)
7. [Style Overrides](#style-overrides)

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

<a name="button-tutorial"></a>
Button Tutorial
---------------

Best way to illustrate this is to walk through how we make a simple button.

1. We make a base button placeholder that looks like this.

    ```css

    %button-base {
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

    This placeholder contains all of the reset styles needed to make a completely unstyled
    control ready to be themed.


2. Use this placeholder to create a simple button like so:

    ```css

    .button {
        extend: %button-base;
    }

    ```

    This is used as a baseline for testing performance. This can also be used during
    development while designs are being completed.

3. Create a style override class that extends the base component.
    Below is an example of the topcoat-button which uses variables to expose the
    customizable aspects of the component.

    ```css

    .topcoat-button {
        extend: %button-base;
        height: 48px padding: 0 20px;
        margin: 5px 5px;
        font-size: var(var-font-size);
        line-height: var(var-line-height);
        letter-spacing: var(var-letter-spacing);
        color: var(var-color);
        text-shadow: var(var-text-shadow);
        vertical-align: var(var-vertical-align);
        background-color: var(var-background-color);
        border: var(var-border);
        border-radius: 6px;
    }

    ```

    Notice there are no prefixed properties included in any classes. These will be added
    at build time based off of the platforms you tell us you are targetting. We figure
    you don't want -moz prefixes added to your iOS project, so why add them?

4. Add your components, desired theme and target platforms to the topcoat section
    of the package.json included in the topcoat repo.

    ```json

    {
        "topcoat": {
            "dependencies": {
                // Follows format git-url: version
                "github.com/topcoat/button.git": "0.1",
                "github.com/topcoat/button-group.git": "0.1"
            },
            "theme": {
                "github.com/topcoat/theme.git": "0.1"
            },
            "platforms": {
                "iOS": "5",
                "iOS": "6",
                "Android": "2.3",
                "Android": "2.2",
                "Blackberry": "10"
            }
        }
    }

    ```

    This allows you to specify:
    * Only the components you want to include in your project
    * An optional theme to use
    * The different platforms you are targetting so that a platform specific css file
    can be crafted only including the styles you need.

    _*Current implementation is a proof of concept we will be finalizing the approach_

---

<a name="base-controls"></a>
Base controls
-------------

These are css selectors that reset and normalize browser defaults to enable
easy overriding of styles. These controls are basically a clean slate for you to
style on top of. They strive to be as close to the metal as we can get them so that
they can double as our baseline test cases.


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
    extend: %button;
    height: 48px padding: 0 20px;
    margin: 5px 5px;
    font-size: var(var-font-size);
    line-height: var(var-line-height);
    letter-spacing: var(var-letter-spacing);
    color: var(var-color);
    text-shadow: var(var-text-shadow);
    vertical-align: var(var-vertical-align);
    background-color: var(var-background-color);
    border: var(var-border);
    border-radius: 6px;
}

```

---
