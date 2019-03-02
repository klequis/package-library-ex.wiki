## `useBuiltIns: 'usage'`

With this option, @babel/env will only polyfill features your code is actually using
- For a library use with [@babel/plugin-transform-runtime](https://babeljs.io/docs/en/babel-plugin-transform-runtime)
- For an app use with [@babel/polyfill](https://babeljs.io/docs/en/babel-polyfill)

### Usage
```
module.exports = {
  presets: [
    [
      '@babel/env',
      {
        targets: {
          node: 6,
          useBuiltIns: 'usage',
        },
      },
    ],
  ],
};
```
