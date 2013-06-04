TopCoat release notes

# 0.4.1 June 4th, 2013
* Updated grunt-styleguide to fix critical bug which would cause building of styleguide to fail

# 0.4.0 June 3rd, 2013
* Updated grunt-topcoat to fix critical bug due to a github api change
* Added support to util for inline-block based containers to keep their contents from wrapping
* Fixed bug due to inline block containers in navigation bar
* Added initial variables for Desktop theme

# 0.3.0 April 25th, 2013
* Added search input
* Updated build to use shallow clones for development
* Cleaned up docs
* Bug fixes
  * Navigation bar alignment issue due to not using box-sizing
  * Svg icons added to avoid need for media query
  * Icon button alignment issues

# 0.2.5 April 18th, 2013
* Added build system
  * Enables a user to define what components to add to css
  * Enables individual fixing and versioning of components
* Added initial set of base components ( Reset components to style )
  * Button Base
  * List Base
  * Input Base
* Added initial set of components
  * Button
      * standard
      * quiet
      * large
      * quiet large
      * call to action
  * Icon Button
  * Navigation Bar
  * List
  * Text Input
* Added theme architecture
* Added style guide generation from css comments

# 0.2.0 March 25th, 2013
* Cleaned up repo to prepare for new architecture
* Moved static css to docs to be in line with where guides will be generated
* Added mobile css file to release folder *Class naming API will be changing in 0.3.0 release to match coding guidelines
* Added [CSS Coding guidelines](https://github.com/topcoat/topcoat/wiki/Coding-Guidelines)
* Added first pass at [component architecture document](https://github.com/topcoat/topcoat/wiki/Component-Architecture)
* Updated the CSS styles to match the desktop design kit PSD.
* Added a mobile design kit PSD that matches the current set of mobile styles. 

# 0.1.0 Feb 27th, 2013
* Initial set of TopCoat components and style guide adapted for desktop web apps
* Known issue: component and bower installs not working properly. You have to manually download from /release folder