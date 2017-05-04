WebGLMath uses Travis as a CI tool. This is where we run static code analysis, unit tests, and test bundling and minifying.

The state of the build can be found here: https://travis-ci.org/martonbognar/WebGLMath.

## Configuration

The settings for Travis are in the file `.travis.yml`. At the time of writing, these are the contents of this file, with added comments for clarity.

```yaml
sudo: required                                    # we want Travis to run these commands as root
dist: trusty                                      # we want Travis to use Ubuntu 14.04 LTS
install:                                          # these are the dependencies for the build and tests
 - npm install                                    # node dependencies
 - pip3 install coala-bears                       # the static analysis framework
script:                                           # these are the scripts that are run, as defined by package.json
 - npm run analyze                                # run the static analysis tool
 - npm run build                                  # run the bundling and minifying tool (webpack)
 - npm run test                                   # run the testing tool
```

More information about the scripts can be found in the article [Static Code Analysis](https://github.com/martonbognar/WebGLMath/wiki/Static-Code-Analysis) and [Webpack](https://github.com/martonbognar/WebGLMath/wiki/Webpack).