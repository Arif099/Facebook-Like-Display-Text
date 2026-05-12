Objective:
In this coding exercise, you will create a JavaScript function that takes an array of names of people who like an item and returns the text that should be displayed next to it, following the given format.

For example, after implementing the function, you should be able to produce the following output:

```js
likes([])                              -->  "no one likes this"
likes(["Peter"])                       -->  "Peter likes this"
likes(["Jacob", "Alex"])               -->  "Jacob and Alex like this"
likes(["Max", "John", "Mark"])         -->  "Max, John and Mark like this"
likes(["Alex", "Jacob", "Mark", "Max"])-->  "Alex, Jacob and 2 others like this"
```

<details>
<summary>Hints</summary>

1. Create a function `likes(names)` that accepts an array of names as an argument.
2. Use a switch statement or an if-else structure to determine the appropriate display text based on the length of the input `names` array.
    - If the length is 0, return "no one likes this".
    - If the length is 1, return the first name followed by " likes this".
    - If the length is 2, return the two names separated by " and " followed by " like this".
    - If the length is 3, return the first two names separated by a comma and the third name with " and " followed by " like this".
    - If the length is 4 or more, return the first two names separated by a comma, "and", the remaining count of names as "others", and " like this".
3. Call the function with different input arrays and log the result using template literals.
</details>