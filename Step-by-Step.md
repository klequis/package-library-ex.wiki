# Prerequisites
- **NodeJs** - The example is using v10.15.1
- **npm account** - free or paid
- Basic knowledge of JavaScript & npm

# Directory Structure
Create this directory structure except for the package.json file which will be generated below.
```
|- dist // build files that will be distributed
|- src - source files that are compiled to dist
|--| .babelrc - babel config for the library (*1)
|--| main.js - math functions
|- .gitignore - files git should ignore
|- .npmignore - files that should not go into /dist
|- package.json (*2)
|- rollup.config.js
```

> *1 Putting .babelrc here instead of project root leave open having a different build process for things such as running tests.

> *2 Generate using method below

# Create `package.json`
```js
npm init -y
```

**package.json**
`package.json` describes your project. You can read more about it [here](https://docs.npmjs.com/files/package.json).

Below we are using the minimum configuration for our purpose. There are additional fields that 'should' be included as part of good package authoring which we will add later.

```json
{
  "name": "@klequis/rollup-math-ex",
  "version": "0.0.8",
  "main": "dist/main.js",
  "scripts": {
    "build": "rollup -c"
  },
  "devDependencies": {
    "@babel/core": "^7.3.4",
    "@babel/preset-env": "^7.3.4",
    "rollup-plugin-babel": "^4.3.2",
    "rollup-plugin-node-resolve": "^4.0.1"
  },
}

```

You can find details of the properties used [here](https://docs.npmjs.com/files/package.json). Let's go through them in brief

## name
- The @ sign indicates this is a [scoped](https://docs.npmjs.com/misc/scope) package
- klequis is the name of my npm account
- rollup-math-ex is the name of the package within the @klequis scope
## version
- [Semantic versioning](https://docs.npmjs.com/about-semantic-versioning) is used
## main
- Indicates where Rollup will look for the project entry point
## scripts.build
- `-c` indicates the default configuration file (rollup.config.js) is used
## devDependencies
- 4 other packages are being relied upon


# rollup.config.js

- `input`: Entry point. Rollup will start with this file when inspecting the code
- `output.dir`: The directory to output the bundled code to
- `output.format`: The format of the code to output. There are a variety of options such as `cjs`, & `esm`. We are using `cjs` (CommonJS)
- `plugins`: An array of plugins to use.
  - `babel`: An options object is being passed to `rollup-plugin-babel`
    - `exclude: `node_modules/**` specifies that node_modules and all sub files and folders should not be transcompiled by Babel.


```js
import resolve from "rollup-plugin-node-resolve"
import babel from 'rollup-plugin-babel'

export default {
  input: ["src/main.js"],
  output: {
    dir: "dist",
    format: "cjs"
  },
  plugins: [
    resolve({
      // pass custom options to the resolve plugin
      customResolveOptions: {
        moduleDirectory: "node_modules"
      }
    }),
    babel({
      exclude: 'node_modules/**'
    })
  ],
}
```

# [.gitignore](https://git-scm.com/docs/gitignore)
- Files we don't want to keep in Git

# [.npmignore](https://docs.npmjs.com/misc/developers#keeping-files-out-of-your-package)
- Specify files that should not be distributed in the package
- In our case, that is /node_modules, source code in /src and the rollup config file.
- .gitignore & .npmignore are automatically ignored

# Writing Tests
Now let's add Mocha & Chai for writing tests
```
$ npm i -D mocha chai @types/mocha @babel/register
```
> I don't know how @types/mocha works in editors other than VS Code. It may not be helpful to you. However, in VS Code, you will get a warning when you use 'describe' and other methods from Mocha.

An oddity is that even after adding @types/mocha VS Code will flag `describe` as not found. Adding an empty mocharc.js file solves that.
```js
// from project root
touch .mocharc.js
```

Add a test script to package.json
```json
"test": "mocha ./test/*.js --require @babel/register"
```

In project root, add a test directory and a file for the first test
```
$ mkdir test
$ cd test
$ touch add.test.js
```

**add.test.js**
```js
"use strict"

const expect = require('chai').expect
const add = require('../dist/main').add


describe('add()', () => {
  it('add(1,3) should return 4', () => {
    expect(add(1,3)).to.equal(4)
  })
  it('add(1.5,2.2) should return 3.7', () => {
    expect(add(1,3)).to.equal(4)
  })

})
```

Run the test
```
$ npm run test
```

Adding a test for `subtract` is much the same as we did for add. The example repo includes this test.

The output should be something like
<img src="test-output.png", alt="test output">


# Publishing

You need to be logged into npm from the console to publish.
```
$ npm login
```

The command for the first and subsequent publishes differs sightly
**First publish**
```
$ npm publish --access public
```

For subsequent publishes
```
$ npm publish
```

# Add test coverage reporting
```
// from project root
$ npm i -D nyc
```
Oddly, nyc picks-up the .mocharc.js file and shows zero coverage for it. To exclude it, add this to package.json
```json
"nyc": {
    "exclude": [
      ".*"
    ]
  }
```

# Testing by Using
Next, create a project that makes use of rollup-math-ex
Create a new project named rollup-math-ex-test
```
$ mkdir rollup-math-ex-test
$ cd rollup-math-ex-test
$ npm init -y
$ npm i -S @klequis/rollup-math-ex
$ touch index.js
```

**index.js**
```js
const add = require('@klequis/rollup-math-ex').add
const subtract = require('@klequis/rollup-math-ex').subtract

console.log('add(1,3) =>', add(1,3))

console.log('subtract(4,2) =>', subtract(4,2))
```

```
$ node index.s
```

Output should be
```
add(1,3) => 4
subtract(4,2) => 2
```

# Add documentation using JSDoc




