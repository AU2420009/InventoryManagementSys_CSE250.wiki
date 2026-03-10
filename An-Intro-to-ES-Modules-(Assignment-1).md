# ES Modules
## 1. Introduction
* ES Modules (ECMAScript Modules) are the official standard module system in JavaScript used to organize code into separate reusable files. A module is simply a JavaScript file that contains variables, functions, or classes which can be shared with other files. 
* ES Modules allow developers to package functionality (functions, `var`, `let` and `const` statements, and classes) into individual files, and use them elsewhere; the `export` and `import` keywords are used to share functionality.
* Before ES Modules, JavaScript applications were written in a single file or used multiple `<script>` tags inlined into HTML, which made large applications difficult to maintain. ES Modules solve this problem by allowing developers to structure applications into smaller components, making code easier to manage, maintain, and reuse. 
* Modules are widely used in modern web development and are supported in modern browsers and Node.js environments. They are also used in many popular frameworks such as React, Angular, and Vue.js.
## 2. History and Background
JavaScript was created in 1995 by Brendan Eich at Netscape. It was later standardized as ECMAScript by ECMA International in 1997. For many years, JavaScript lacked a built-in module system. All scripts were executed in the global scope, which often caused naming conflicts and made large projects difficult to manage. Before ES Modules were introduced, developers used different module systems for large projects:
1. CommonJS (2009)
* CommonJS was mainly used in Node.js for server-side JavaScript. It allowed developers to import modules using the `require()` function and export them using `module.exports`. Although it worked well in server environments, it was not designed for browsers.
2. AMD (Asynchronous Module Definition)
* AMD was developed for browser environments and allowed asynchronous loading of modules. Libraries like `RequireJS` used this system. However, it was complex and lacked a universal standard.
3. ES Modules (2015)
* In 2015, ECMAScript 6 (ES6) introduced ES Modules as the official module system in JavaScript. It introduced new keywords such as `import` and `export`, allowing developers to organise and manage code efficiently. ES Modules are now the modern standard for modular JavaScript development.
## 3. CommonJS vs ES Modules

| Feature | CommonJS | ES Modules |
|--------|-----------|------------|
| File Extension | `.js` (default) | `.mjs` (or `.js` with proper config) |
| Import Syntax | `require()` | `import` |
| Export Syntax | `module.exports` / `exports` | `export` / `export default` |
| Import Timing | Dynamic (runtime) | Static (parsed before execution) |
| Top-level Await | Not supported | Supported |
| File URL in Imports | Not required | Required for local files |

## 4. How do ES modules work?
ES modules use a declarative syntax to define and export functionality. Here’s an example of a simple ES module:
```javascript
// math.js
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```
In this module, we define two functions, `add` and `subtract`, and export them using the `export` keyword. We can then import these functions into another module using the `import` keyword, like this:
```javascript
// app.js
import { add, subtract } from './math.js';

console.log(add(2, 3)); // Output: 5
console.log(subtract(5, 2)); // Output: 3
```
In this module, we import the `add` and `subtract` functions from the `math.js` module using the `import` keyword. We can then use these functions in our code as if they were defined locally. While this toy example may not make the utility of ES modules immediately apparent, large and complex applications with several layers and code handling separate concerns benefit from this modularity.

ES modules support a range of import and export syntaxes, including named exports as seen above, default exports (`export default funcFoo;`) and dynamic loading.

**Dynamic loading** allows modules to be loaded in at the time when they are needed, instead of consuming time and resources loading them before usage. Syntactically, this system uses JavaScript's Promises API:
```javascript
import("./fooModule.js").then((module) => { // Will resolve to a module object at load time
  // Code that uses module
});
```

ES modules can also be loaded **asynchronously** via top-level `await`, which makes them well-suited for use in large, complex web applications. Modules using this functionality are declared like so:

```javascript
export default await module;
```

This has the effect of delaying the execution of all code (modules or otherwise) that depends on this module until it is loaded, while allowing other code (most notably, other modules) to be loaded in the meantime. For a large, complex application, this means time is not wasted waiting for a dependency to be loaded.


## 5. Advantages of ES Modules
* Better Code Organization: Large applications can be divided into smaller modules, making code easier to manage.
* Code Reusability: Functions and components can be reused across different files and projects.
* Improved Maintainability: Modular code is easier to debug, update, and maintain.
* Avoids Global Scope Variables: Variables inside modules are isolated and do not interfere with other files, thus effectively allowing for multiple namespaces.
* Standardized System: ES Modules are the official JavaScript standard, ensuring compatibility across browsers and platforms.
* Supports Static Analysis: Tools and compilers can analyze module dependencies before execution, improving performance and optimization.

## 6. esbuild and other bundlers
ES modules are loaded statically, unlike CommonJS modules. This fact allows syntax tree analysis to be done simply, which makes an important optimization performed by esbuild and similar bundling tools possible: **tree-shaking**. With tree-shaking, only code which is actually utilized by the program is loaded. 'Dead' code (code which cannot possibly be run on any execution path) is stripped out. This makes programs that use large, heavy libraries much smaller in size, as only the limited subset of the library actually used is loaded. ES modules thus allow JS bundling tools like esbuild to make much greater optimizations.

## 7. Vite and ES Modules
The Vite development server makes use of the ES Modules system to enable much faster edit-test cycles. Vite provides an API for Hot Module Replacement (HMR) on top of the native ES Module System, which essentially allows modules in whose sources changes have been made to be reloaded live in memory, rather than having to redeploy the entire application with the changes made. For example, if an application consists of modules A, B, C and D, a small change in A will result in only that module being replaced in memory and consequent changes instantly taking effect on reload. Without HMR, the entire application would have to be deployed again, causing A, B C and D to all be re-loaded from disk into memory. Thus ES Modules enable Vite to deliver a massive speedup within the development cycle.

## Conclusion
* ES Modules are an essential part of modern JavaScript development. They provide a standardized way to organize code into reusable and manageable components. 
* By using the `import` and `export` syntax, developers can build large and scalable applications more efficiently. 
* The ability to be loaded and used asynchronously makes ES modules even more powerful.
* Despite some limitations, ES Modules have become the preferred module system for both browser and server-side JavaScript development.
* Several pieces of tooling within the JavaScript ecosystem, such as the Vite dev-server and the esbuild bundler, make use of the system of modules to improve efficiency and speed within the development process.

## References
* [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
* [Article on ES Modules - Ravikumar Padmanabhan via Medium](https://medium.com/@padmanabanravikumar/a-deep-dive-into-ecmascript-modules-and-their-role-in-modern-web-development-53f1e971c041)
* [GeeksForGeeks](https://www.geeksforgeeks.org/javascript/javascript-modules)
* [w3schools](https://www.w3schools.com/nodejs/nodejs_modules_esm.asp)
