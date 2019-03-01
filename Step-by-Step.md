# Overview
This is an example of creating a library and packaging it with [npm](https://www.npmjs.com/). The example is [scoped](https://docs.npmjs.com/misc/scope) and [public](https://docs.npmjs.com/about-public-packages). Since it is public you can use a free npm account.

## Technology
1. [Rollup](https://rollupjs.org/guide/en)
1. [Babel 7](https://babeljs.io/)
1. [Mocha](https://mochajs.org/)
1. [Chai](https://www.chaijs.com/)

> Note: While the example is complete it doesn't not provide much detail or explanation. Instead, relevant topics are linked so you can dive in and understand how things work.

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



