# Page transitions, scrolling, animations, swiping

### w/ CSS3 transforms & animations 

#### CSS animations
* http://caniuse.com/#feat=css-animation
* Android 2.1+ & iOS 3.2+ 

#### CSS transforms
* http://caniuse.com/#search=transform
* Android 2.1+ & iOS 3.2+

***

#### Demos
* can be found in the /test/ folder
* `slide-menu.html` website navigation hidden in the left (like facebook mobile but with transitions)
* `swipe.html` swipe effect between different slides (like in a gallery)
* I went with CSS transforms since they are supported on all the platforms
* tested on iPhone 4, Android 2.2, iPod 3 (not on any win devices yet)
* tl/dr the effects can be achieved with no library req; they work well, animations are smooth even on android 2.2
* Effects can be achieved without dependencies (I included fastclick.js, Modernizr, and a pollyfil for classList for convenience)

##### iPhone 4 (w/ ios 5.1.1)
* has native scrolling so that's a plus
* everything works just as expected (like on dekstop)

##### Nexus one (w/ android 2.2)
* doesn't have animation-fill-mode (used to stop animation at last frame) so I had to include an extra class to keep that effect permanent
* can't enable native scrolling with css (will have to choose a library)
* flickering due to using css transforms this is fixable as I've noted in observations but while testing I saw that it still happens but it's not constant

##### iPod (w/ ios 4.2.1)
* same as iphone all good except no native scrollin

***

##### Observations
* fallback libraries https://github.com/bebraw/jswiki/wiki/Touch
* remove android link outline on click / focus `-webkit-tap-highlight-color: rgba(0, 0, 0, 0);`
* remove page flicker effect in android (seen in 2.2) when using css transforms `-webkit-backface-visibility: hidden;`
* android touch event misbehaviour :( `e.pageX || e.touches[0].pageX` 
* `webkit-overflow-scrolling: touch` w/ `overflow: scroll` on a div to enable native scrolling