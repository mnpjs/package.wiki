Here is some information for developers working with this package.


## Source Code

The source code has been written in ES6 modules.

## Testing

Testing is performed with _Zoroaster_ context-testing framework that allows to reuse testing infrastructure across files. It also has mask tests, where inputs are mapped to the outputs easily.

## Documentation

The documentation is compiled from multiple files with examples and their output using _Documentary_.

There are some JSX extensions found in the `.documentary` folder, such as `<footer/>` that are referenced in markdown files, and compiled into the _README_ file.

## Wiki

The wiki submodule has been created for convenient access to the wiki git. The documentation from `documentary-wiki` folder will be compiled into the `wiki` dir, after which changes must be pushed into both places. _Documentary_ can automatically watch updates to the source files, add them to the submodule, and push changes:

```sh
yarn wiki -p 'commit message'
```

## Binary

A binary file is created to execute the package from command line.

There are two entries in the `bin` property of _package.json_: the standard path to the executable, and the `mnp-dev` file which points to the source location. This is here so that it is possible to run the binary locally when developing, without having to build it first.

## Compilation

The project has been compiled with _Depack_ which requires _Closure Compiler_ installed locally. The best way to do it is to install it in the home directory as a `node_modules` dependency:

```
cd ~
yarn init
yarn add google-closure-compiler-java
```

_Depack_ will perform compilation in advanced mode, merging all dependencies together and optimising the code.

## Building

The package is built with a 0-dependency regex-based _ÀLaMode_ transpiler that only updates imports and export statements into require calls and `module.exports` assignments keeping the rest of code as it is.

## Stdlib

To flatten the dependency trees, a standard library is created from the main dependencies of this package. The `.alamoderc.json` file contains the following configuration:

```json
{
  "import": {
    "stdlib": {
      "path": "stdlib",
      "packages": ["erte"]
    }
  }
}
```

This means that the transpiler will rename all imports from packages specified in the `packages` field to point to the `stdlib` path.

```js
import { c } from 'erte' // becomes
const { c } = require('../stdlib');
```

The stdlib itself is compiled using _Depack_ by importing all required modules and assigning them to the `module.exports`:

```js
import { c } from 'erte'

module.exports = {
  'c': c,
}
```

Therefore, dependencies that were placed in the `stdlib` don't have to be specified in the package's dependencies list and can be moved into `devDependencies`.