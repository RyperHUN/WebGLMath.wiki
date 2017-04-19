## [Coala](https://coala.io/)

We use Coala as a static analysis framework. It runs the following plugins to check the code.

## [ESLint](http://eslint.org/)

A linting utility that finds problematic patterns in the code.

`.eslintrc.json` config file: use the recommended rules and ECMAScript 6.
```json
{
  "extends": "eslint:recommended",
  "env": {
    "es6": true
  }
}
```