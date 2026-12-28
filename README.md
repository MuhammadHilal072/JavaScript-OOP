# JavaScript OOP

Practice notes and small examples on Object-Oriented Programming (OOP) in JavaScript, written while learning the language.

## Overview

This repository collects commented JavaScript examples that explore how objects, prototypes, and classes work in JavaScript. All examples live in a single file, `app.js`, and `index.html` loads that file in the browser so the output can be viewed in the developer console.

It is a learning repository, not a library or a finished application.

## Topics Covered

- Object prototypes and the prototype chain (`__proto__`, `Array.prototype`, `String.prototype`)
- Adding methods to individual objects, and how that differs from methods shared through a prototype
- Factory functions that create and return objects (`personMaker`)
- Constructor functions and the `new` operator (`Person`)
- ES6 classes with a `constructor` and methods (`class Person`)
- Inheritance with `extends` and `super` (`Student` and `Teacher` extending `Person`)

## Tech Stack

| Technology | Purpose |
| --- | --- |
| JavaScript (ES6+) | OOP examples and console output |
| HTML5 | Minimal page (`index.html`) that loads `app.js` in the browser |

No frameworks, libraries, or build tools are used.

## Project Structure

```text
JavaScript-OOP/
├── index.html   # Loads app.js in the browser
├── app.js       # All OOP notes and examples
├── README.md
└── .gitignore
```

## Prerequisites

- A modern web browser, **or**
- [Node.js](https://nodejs.org/) if you want to run the examples from a terminal

No packages need to be installed.

## Getting Started / How to Run

Clone the repository:

```bash
git clone https://github.com/MuhammadHilal072/JavaScript-OOP.git
cd JavaScript-OOP
```

**In the browser:** open `index.html`, then press `F12` and open the **Console** tab to see the output.

**With Node.js:**

```bash
node app.js
```

> **Please read the note below first** — `app.js` does not run cleanly from start to finish in its current form. The most reliable way to try an example today is to copy one topic section at a time into a separate file or the browser console and run that section on its own.

## Notes & Limitations

- This is a set of learning notes, not production code, and some comments are written in the author's own words while studying.
- `app.js` currently contains several learning stages side by side in one file, including more than one declaration of `Person` (a constructor function and later classes with the same name) and an invalid prototype assignment line (`Person.prototype.talk() = ...`). Because of this, running the whole file as-is throws a syntax error instead of printing every example.
- A few example instantiations are commented out in the file.
- One early example reassigns `arr1.__proto__.push`, which modifies the shared array prototype. This is shown for learning purposes only and should not be done in real projects.

## Future Improvements

- Split each topic into its own file (for example `prototypes.js`, `factory-functions.js`, `classes.js`, `inheritance.js`) so every example runs independently
- Fix the duplicate `Person` declarations and the invalid prototype assignment line
- Add expected console output under each example

## Author

**Muhammad Hilal**

- GitHub: [github.com/MuhammadHilal072](https://github.com/MuhammadHilal072)
- LinkedIn: [linkedin.com/in/muhammad-hilal-376197359](https://www.linkedin.com/in/muhammad-hilal-376197359/)
