## Feature detection

Not pretty but a necessity since lack of feature might break an app. I will keep track of such features that need to be detected.

### Android **2.x**
* `overflow:scroll`
   * interpreted as `overflow:hidden` hides the content in that area.
   * my fix was to test for 3dtransforms that are not supported in android. I can come up with a better solution 

I'll keep adding to the list.