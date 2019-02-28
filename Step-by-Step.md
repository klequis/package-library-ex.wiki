# Overview
1. one
1. two

# Directory Structure
- dist - build files that will be distributed
- src - source files that are compiled to dist
  - .babelrc - babel config for the library
  - main.js - math functions
- .gitignore - files git should ignore
- .npmignore - files that should not go into /dist
- package.json
- rollup.config.js


# `rollup.config.js`



import json from "rollup-plugin-json"
import resolve from "rollup-plugin-node-resolve"
import babel from 'rollup-plugin-babel'

export default {
  input: ["src/main.js"],
  output: {
    dir: "dist",
    format: "cjs"
  },
  plugins: [
    json(),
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
  external: [ 'lodash' ]
}



