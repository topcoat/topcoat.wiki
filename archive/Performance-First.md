One of the core beliefs of TopCoat is that perceived performance of an application is the baseline for a good user experience.

Web applications today are often perceived to be slower than native applications giving the impression of a poorer user experience. There are two main reasons for this: limitations of the web platform and its implementation on various devices, and poor programming practices. While there's little TopCoat can do for the former, it can certainly address the latter through the components and patterns it provides. 

# Performance issues that TopCoat plans to address

* Reactiveness to touch/interaction 
* Accurate gesture mapping 
* State transitions
* Scrolling as smooth as native
* Scrolling parts of the application across devices (e.g. on Android 2.2)
* Sliding menus (smooth transition effects)
* Animations should be fast and use easing to smooth them out (Penner equations in CSS? http://matthewlein.com/ceaser/)
* Transitions between pages
* Swipe effect
* Gallery views load pattern
* Infinite list scrolling
* Display redraw (orientation change?)
* Complex/rich TableViews don’t glitch or lag on scroll
* Prefetched pagination
* Avoidance of FOUC (Webfonts http://www.typotheque.com/webfonts/FOUC)
* Transition/clipping glitch workarounds (http://tumble.sneak.co.nz/post/928998513/fixing-the-background-bleed  AND http://stackoverflow.com/questions/11924986/animating-a-div-with-javascript-renders-artifacts-on-chrome/12023155#12023155)

# Performance issues that TopCoat might try to address (at least partially)

* Resource loading
* Perceived page load time / application start-up time

# Performance issues out of scope for TopCoat

# Measuring performance

Measuring performance will be at the core of TopCoat engineering efforts. We'll have a framework to run performance tests in place, a way to store performance results "in the cloud", and we'll try to measure everything than can be measured on each platform.