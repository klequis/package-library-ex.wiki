# Present

Hands-on vs demo
- value in getting all the way through - you get the bigger picture
- something to take home - the code is in github

The focus of this session is creating npm packages. However, we are going to cover a lot of ground, well more or less depending on the audience.

A good number of things will only be mentioned with references to more information

## What is npm?
https://docs.npmjs.com/about-the-public-npm-registry


## Packages & Modules
https://docs.npmjs.com/about-packages-and-modules
### What's a Package
### What's a Module

## Public & Private Packages
You need a paid account to create a private package

## Scopes
Mine is @klequis

When you sign up for an npm user account or create an Org, you are granted a scope that matches your user or Org name. You can use this scope as a namespace for related packages.

**A scope allows you to create a package with the same name as a package created by another user or Org without conflict.**

When listed as a dependent in a package.json file, scoped packages are preceded by their scope name. The scope name is everything between the @ and the slash:


## Scope & Visibility
- Unscoped packages are always public.
- Private packages are always scoped.
- Scoped packages are private by default; you must pass a command-line flag when publishing to make them public.
- We will be creating a scoped public package

## Testing
You should test 2 ways
- Write test automated scripts
- Create a project that uses your package
- We will do both
### Test Framework - Mocha
### Assertion Library - Chai
### Assertion Style - Expect

## Documentation
- JSDoc & dashdoc template

## Config
- .editorconfig
- .gitignore
- babel.config.js
- jsconfig.json
- jsdoc.json

# Hands-on

## package.json
- Lists the packages your project depends on
- Secifies versions of a package that your project can use using semantic versioning rules
- Makes your build reproducible, and therefore easier to share with other developers

### Required fields
- name
- version

### Semantic Versioning
https://docs.npmjs.com/about-semantic-versioning


### Review package.json for project

### 01. Create package.json
`cd` to a location you want to put your package
```js
mkdir npm-math-ex
npm init -y --scope=@klequis
```
Without `-y` you'll be asked a series of questions. It is easier to just edit the resulting file so we will do that.

### 02. Edit package.json
Open the project in your code editor
Open package.json
1. Change the version to 0.0.1
1. Fill in a description
1. Copy in the scripts from the code below
1. add the section for "nyc"

```json
"name": "@klequis/npm-math-ex",
"version": "0.0.1"
"description": "example of create an npm package",
"main": "index.js"
"scripts": {
  "build": "./node_modules/.bin/babel src --out-dir lib",
  "test": "nyc mocha --require @babel/register",
  "doc": "jsdoc -c jsdoc.json -d docs -r README.md -t docstemplate/docdash"
},
"author": "your name"
"nyc": {
  "reporter": [
    "lcov",
    "text"
  ]
}
```

### 03 Add packages
```js
npm install --save-dev @babel/cli @babel/core @babel/preset-env @types/mocha @babel/register chai docdash mocha nyc
npm install --save @babel/polyfill
```

### About Packages
#### Babel
- [Babel](https://babeljs.io/)
- Makes your modern JavaScript compatible with older browsers by compiling it to older JavaScript.
#### Mocha & @types/mocha
- Testing
- [Mocha](https://mochajs.org/)
- [DefinitelyTyped](http://definitelytyped.org/)
- VS Code - yes, other - ?
#### Chai
- Testing
- [Chai](https://www.chaijs.com/)
#### Docdash
- https://www.npmjs.com/package/docdash
#### nyc
- https://www.npmjs.com/package/nyc
#### @babel/polyfill

```js
mkdir srccd 
```

### 04 create add
### 04.a add documentation
### 05 write tests
### 05.a add documentation
### 06 create subtract
### 07 write tests

### ?? export functions from index.js

### 08 publish
```js
npm publish --access public
```

### 09 reate project to use



# Additional

Setting the versio
```js
npm version 0.5.0-alpha1
npm publish --tag alpha
```
consume via
```js
<your package name>@alpha
```