Component Architecture
======================

Table of contents
-----------------
1. [Approach](#approach)
2. [Overview](#overview)

---

<a name="approach"></a>
Approach
========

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

### Base controls

These are css selectors that reset and normalize browser defaults to enable
easy overriding of styles. These controls are basically a clean slate for you to
style on top of. They strive to be as close to the metal as we can get them so that
they can double as our baseline test cases.

```css

.button {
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

### Themes

Themes are comprised of style overrides, variables, transitions and layout classes
for acheiving your custom look and feel. Theme files for each component you include
in your project are applied when you build your final css. Themes are interchangable
and customizable. Meaning you can either change the values of the default topcoat-theme
or make your own style overrides.

```css
/*
 * Variables
 */



---
