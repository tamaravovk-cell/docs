---
Title: 'Map'
Description: 'A Map is a built-in JavaScript object that stores key-value pairs in their original insertion order.'
Subjects:
  - 'Web Development'
  - 'Computer Science'
Tags:
  - 'Map'
  - 'Data Structure'
CatalogContent:
  - 'introduction-to-javascript'
  - 'paths/front-end-engineer-career-path'
---

A `Map` is a built-in JavaScript object that stores key-value pairs in their original insertion order.

- Values mapped to existing keys can be overwritten.
- Keys and values can be of any data type, including objects.
- Maps are directly iterable, while plain objects are not.

## Syntax

A `Map` can be created using the `new` keyword:

```js
const map = new Map();

const hogwartsStudents = new Map([
  ['Gryffindor', 'Harry Potter'],
  ['Slytherin', 'Draco Malfoy'],
  ['Hufflepuff', 'Cedric Diggory']
]);

console.log(hogwartsStudents);