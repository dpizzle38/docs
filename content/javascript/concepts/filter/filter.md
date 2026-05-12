---
Title: 'filter()'
Description: 'Returns a new array containing elements that pass a test.'
Subjects:
  - 'Computer Science'
  - 'Web Development'
Tags:
  - 'JavaScript'
  - 'Arrays'
  - 'Functions'
CatalogContent:
  - 'learn-javascript'
---

The `.filter()` method creates a new array containing only the elements that pass a specified condition.

## Syntax

```js
array.filter(callbackFunction)
```

The `callbackFunction` is executed on each element in the array.

## Example

```js
const numbers = [1, 2, 3, 4, 5];

const evenNumbers = numbers.filter(num => num % 2 === 0);

console.log(evenNumbers);
```

## Output

```plaintext
[2, 4]
```

## Explanation

The `.filter()` method checks each element in the array.

- If the condition returns `true`, the element is added to the new array.
- If the condition returns `false`, the element is skipped.

In this example, only even numbers are returned.