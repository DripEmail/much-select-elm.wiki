The build is a little odd. I tried to follow the advise in [this article on publishing web components to NPM](https://justinfagnani.com/2019/11/01/how-to-publish-web-components-to-npm/).

It is a 3 part process.
1. We use [elm-esm](https://github.com/ChristophP/elm-esm) to compile the Elm code (in `src`) into a javascript asset (in `dist`). I want to ship [modern "ESM" code](https://caniuse.com/es6-module).
2. Copy all the javascript files (from `src` to `dist`), they're already es6 modules.
3. Do a simple search and replace in `dist/much-select.js` to use the newly made javascript file (not the Elm file). When we're doing development and building the site we use [parcel](https://parceljs.org/), because it just works, but it does not do what I want, when it comes to making the modules to be consumed via NPM.
