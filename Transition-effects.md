---
# Slide Menu
* facebook-like sliding menu using translateX to move the content
* libraries used: normalize.css, modernizr.js , fastclick.js , classList.js (fallback for browsers that do not support the classList API)
```html
<meta name=viewport content=width=device-width,user-scalable=no,initial-scale=1,maximum-scale=1>
```

### Tested on
* Nexus One with Android 2.2
* iPhone 4 (w/ ios 5.1.1)
* iPod (w/ ios 4.2.1)
* iPad 2

### Issues resolved
*  Android 2.2 doesn't have `animation-fill-mode` which stops the animation at the last frame. Detected this with modernizr using 
`Modernizr.csstransforms3d` android 2.2 returns false (this might need some tweaking as testing continues). Fallback using CSS:  when detecting the device after the animation ends the slideing div gets a CSS class with position absolute to keep the content to the right.
* Link highlight in Android remained active in the same position although the content slided to the right. Removed this with
`-webkit-tap-highlight-color: rgba(0, 0, 0, 0)`
* Ocasional flickering of the div that slides to the right; solved with `-webkit-backface-visibility: hidden` and `-webkit-transform:translateZ(0)` 
* Fixed scrolling on iOS, you shouldn't place a fixed positioned element inside a div that is supposed to scroll. **Bug:** Scrolling on Android currenly works better. I've tried to add `webkit-overflow-scrolling: touch` w/ `overflow: scroll` to enable native scrolling on iOS but that breaks the `z-index` of the menu hidden behind the content. This needs fixing.

### Known issues
* Windows phone doesn't have animation-duration, and the demo is broken
* Trackball navigation on Nexus doesn't work (just scrolling up and down but no menu selection)

### Other
* Observation: `position:absolute` slows down scrolling on iOS, should be avoided
* `-webkit-transform:translateZ(0);` on a scrolling div is a bad idea, it causes lag in the scroll experience
* classList can be removed, I added to simplify the code and it's only 1k 63 lines (uncompressed)
* On Android fastclick.js propagates to the next pages causing an unwanted click event to happen


# Swipe
* gallery swipeing using translateX to move the content
* libraries used: normalize.css
```html
<meta name=viewport content=width=device-width,user-scalable=no,initial-scale=1,maximum-scale=1>
```

### Tested on 
* Nexus One with Android 2.2
* iPhone 4 with iOS 5.1
* iPod 3rd gen
* iPad 2

### Issues resolved
* Android touch event coordinates are different than on iOS, in order to get the X coordinate for example you would have to do `coordinatesX = e.pageX || e.touches[0].pageX`
* **Android 4.0.4** using touchmove && transition duration on the same element introduces a lot of jank (animation is slow, laggy, bad ux). To solve this set transitionDuration to 0 on `touchStart` and set it back on your preferred value on `touchEnd`.

### Known issues
* Windows phone doesn't recognise touchstart/move/end events
* Slides do not move on `touchmove` events
* The swipe needs to give a more proper feedback to the user when he has reached the end of the gallery

### Other
* Overall smoothness is greatly improved if all the pictures have their width/height properly set

# Scroll
* combo.html
* added a demo with a side scrolling menu

### Tested on 
* Nexus One with Android 2.2 && Chrome on Android 4.0 
* iPhone 4 with iOS 5.1
* iPod 3rd gen
* iPad 2

### Known issues
* Android 2.2 interprets overflow:scroll as overflow hidden. What I did was to set height to `auto` and set any other elements to `overflow:hidden height:100%` when the menu is visible. This way you can scroll on the page only as much as the height of the menu. It works but it's not true scrolling.
* On iOS you have overflow:scroll. If you add `webkit-overflow-scrolling: touch` (which is supposed to simulate native scrolling and inertia) it makes the interface feel broken because you can drag the menu in any direction even if the overflow of the div is on the X axis. It works but it lacks native scrolling.



### Using media queries in javascript
```js
var result = window.matchMedia('(min-width: 500px)');
result.matches // true if width > 500px

function onOrientationChange(mql) {
	var isLandscape = mql.matches;
}
var mql = window.matchMedia("(orientation: landscape)");
mql.addListener(onOrientationChange)
```