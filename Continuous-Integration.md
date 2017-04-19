WebGLMath uses Travis as a CI tool. This is where we run static code analysis (ESLint), unit tests, and test bundling and minifying. (Some of these features are in progress.)

The state of the build can be found here: https://travis-ci.org/martonbognar/WebGLMath.

## Configuration

The settings for Travis are in the file `.travis.yml`. At the time of writing, these are the contents of this file, with added comments for clarity.

```yaml
sudo: required                                    # we want Travis to run these commands as root
dist: trusty                                      # we want Travis to use Ubuntu 14.04 LTS
install:                                          # these are the dependencies for the build and tests
 - pip3 install coala-bears                       # the static analysis framework
 - npm install -g eslint                          # one (and currently the only) static analysis tool that Coala uses
script:                                           # here are the commands that run the tests
 - coala --ci --files=js/*.js --bears=ESLintBear  # Coala checks all the .js source files using ESLint
```

More information about the scripts can be found in the article [Static Code Analysis](https://github.com/martonbognar/WebGLMath/wiki/Static-Code-Analysis).