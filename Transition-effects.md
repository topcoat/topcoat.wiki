# Page transitions, scrolling, animations, swiping

### w/ CSS3 transforms & animations 

#### CSS animations
* http://caniuse.com/#feat=css-animation
* Android 2.1+ & iOS 3.2+ 

#### CSS transforms
* http://caniuse.com/#search=transform
* Android 2.1+ & iOS 3.2+

#### Demo
* website navigation hidden in the left
* works on ios & android
* http://db.tt/Fy3CCxpk

##### Observations
* fallback libraries https://github.com/bebraw/jswiki/wiki/Touch
* remove android link outline on click / focus `-webkit-tap-highlight-color: rgba(0, 0, 0, 0);`
* remove page flicker effect in android (seen in 2.2) when using css transforms `-webkit-backface-visibility: hidden;`
* android touch event misbehaviour :( `e.pageX || e.touches[0].pageX` 