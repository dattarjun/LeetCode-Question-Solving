

## My Notes & Takeaways

### 1. Array Length & Indexing Mistakes
* **Getting array length:** In Java, arrays use `.length` (without parentheses), NOT `.length()`.
  * Array: `nums.length`
  * String: `str.length()`
  * ArrayList / HashMap: `list.size()`
* **Loop bounds (`<` vs `<=`):** Arrays are 0-indexed (`0` to `nums.length - 1`). Writing `i <= nums.length` goes out of bounds and throws an `ArrayIndexOutOfBoundsException`. Always use `< nums.length`.
* **Values vs. Indexes:** `i` and `j` are just the index positions. To add the actual numbers from the array, I have to write `nums[i] + nums[j]`, not `i + j`.
* **`if` syntax:** Wrap the whole condition in parentheses `if (nums[i] + nums[j] == target)` and never put a semicolon `;` right after `if (...)`—that ends the `if` check immediately.

---

### 2. Returning an Array from a Method
* **Why return an array?** A Java method can only return one thing. Since Two Sum needs two indices, we pack them into a single `int[]` container and return that.
* **How memory works here:** Arrays are objects stored in **Heap memory**. When I do `new int[] { i, j }`, Java creates the array on the Heap and returns its memory reference (address) back to the caller. Because it's on the Heap, it stays alive even after `twoSum()` finishes running.
* **Anonymous array syntax:**
  * Instead of creating a separate variable (`int[] res = new int[2]; ... return res;`), I can create and return it in one line:
    ```java
    return new int[] { i, j };
    ```
  * **Rule:** Never put a number inside `[]` when using `{ }` (write `new int[] { i, j }`, NOT `new int[2] { i, j }`). Java automatically counts the elements inside `{ }` to set the size.
  * You can also pass math expressions inside `{ }`, like `new int[] { i + 1, j * 2 }` (handy for 1-based index problems).
  * `return { i, j };` alone won't compile—Java needs `new int[]` to know what type of array object to create.

---

### 3. How `return` Works Inside Nested `for` Loops & `if` (Exit 1 vs. Exit 2)

```java
public int[] twoSum(int[] nums, int target) {
    for (int i = 0; i < nums.length; i++) {
        for (int j = i + 1; j < nums.length; j++) {
            if (nums[i] + nums[j] == target) {
                return new int[] { i, j }; // Exit 1: Immediate exit
            }
        }
    }
    return new int[] {}; // Exit 2: Fallback exit for the compiler
}
```

* **`return` vs. `break`:** `break` only jumps out of the innermost loop, whereas `return` acts like an emergency exit for the **entire method** no matter how many nested loops or `if` blocks it's inside.
* **Does `new int[]` allocate memory twice?** No! Once the `if` condition is true, **Exit 1** runs, allocates the array once, sends it back, and terminates `twoSum()` immediately. **Exit 2** is never reached when a match is found.
* **Why Exit 2 is mandatory:** The Java compiler checks all possible code paths before running. It thinks: *"What if the `if` condition is never true and both loops finish?"* Without `return new int[] {};` at the bottom, Java throws a `missing return statement` compile error because the method promised to return an `int[]`.
