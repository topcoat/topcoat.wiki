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

# Infinite scrolling
* Tested on Android 4.2 and iOS
* It detects when the user scrolled all the way down to the bottom of the list and loads up more elements
* It detects when the users swipes down for updates (only in android for now)

### Issues resolved
* `overflow:scroll` works on both devices, calculating when the user scrolled all the way to to bottom is done 
by computing the sum between 

    var pageHeight = document.documentElement.clientHeight;

    var scrollPosition = content.pageYOffset || content.offsetTop;

Which has to equal to the document height.
* There is no elastic scrolling on android. To achieve the "pull to update" effect I have added event listeners for `touchstart` and `touchmove` and checked to see if the Y scroll position is 0 => user wants to pull for updates and not scroll.
* using overflow scroll on a div has better performance than scrolling the entire viewport (tested using frame view in chrome for android developer tools).

### Known issues
* On android there are performance issues with scrolling very fast through the list especially if this is the first time the elements get rendered. Disabling images in the lists does not improve performance. There needs to be a small, fixed number of elements that get replaced(cycled) as the users scrolls through to assure a smooth experience.
* On android 2.2 appending a lot of elements very fast makes the document height increase to numbers greater than they actually are. A delay is necessary.
* On android 4.x appending a lot of elements to the DOM (in my case 12 `li` elements with images) makes rendering them for the first time slow. Scrolling is greatly improved if fewer elements are added more often. This is best to optimise with Chrome dev tools for android in the `frame view`
* On android there is no native way to implement native pull to refresh behaviour (e.g. on iOS using `webkit-overflow-scrolling: touch` would make it possible to return negative scrolling amounts and therefor you can capture these events.)

### Install for android only as a PhoneGap Build
![Install QR Code](https://chart.googleapis.com/chart?chs=116x116&cht=qr&chl=http://build.phonegap.com/apps/277311/install/?qr_key=P7f9pfYpCEHqXsyqvRfx&chld=L|1&choe=UTF-8)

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