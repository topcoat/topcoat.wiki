# Getting started quickly

1. Click the download link at [topcoat.io](http://topcoat.io) or [clone the repo](https://github.com/topcoat/topcoat)
2. Reference the `/css`
```css
<link rel="stylesheet" type="text/css" href="css/topcoat-mobile-light.min.css">
```
    
    *Open the [styleguide](http://topcoat.io/topcoat/) for usage examples

3. Holy smokes there is no step three!

## Custom builds for web hackers

1. Fork http://github.com/Topcoat/Topcoat
2. Install Node and run `npm install -g grunt-cli && npm install .`
3. Modify `package.json` to point to only the controls you need
4. Run `grunt` to generate your custom build
5. Fork (or write your own) controls and modify `package.json` point to them

## Theming for the web craftsman

1. Fork http://github.com/Topcoat/theme
2. Modify various variables files (we are going to simplify this further!)
3. Modify `./topcoat-X.X.X/package.json` to point to your theme and run `grunt`
````

      "theme": {
        "YOUR_GITHUB_ACCOUNT/theme": "TAG_VERSION"
      }
````
    - make sure you fork the theme repo and push a new tag when you make modifications