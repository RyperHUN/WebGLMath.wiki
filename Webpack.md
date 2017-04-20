[webpack](https://webpack.github.io/) is a module bundler we use to create a bundled and minified version of the library for easier inclusion.

## Configuration

webpack's settings can be configured in the file `webpack.config.js`. Our current configuration looks like this:

```js
var glob = require("glob");

module.exports = {
  entry: glob.sync("./js/*.js"),
  output: {
    filename: 'bundle.js'
  }
};
```

We bundle all the source files in the `js` directory, and create the minified `bundle.js` (minification can be toggled with the `-p` flag, this is set in the `package.json` script.