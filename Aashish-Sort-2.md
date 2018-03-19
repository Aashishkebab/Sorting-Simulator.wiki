### Average time complexity - O(2n^3)
### Best-Case time complexity - Ω(n^2)
### Worst-Case time complexity - Θ(2n^3)
### Worst-case space complexity - O(2n + 1)

**Aashish Sort 2** is a piece of crap sorting algorithm created by the one and only idjit **Aashish**.
It copies the _index of_ the lowest value in the array into the first index of a new array. This array is also treated as an "exceptions" array, to know which elements to ignore. The exceptions/indices array is pre-filled with -1, which is an index that will never exist. It can be any negative value technically.

The program then iterates through the array again and finds the next lowest item that is also _not_ also already in the indices array.

Here's a basic rundown.

It sets each element of a new "indices" array to the "got excluded minimum _index_" of the original array. The "not excluded minimum index" is a function that that checks each value of the original array, and if it is less than the previous value, it is the new minimum. However, it also checks if the current index is _not_ in the indices array already, and it does so by iterating through the exclusions array to see if index is in there.

At the end, it has an array of all the indexes to the elements in the original array in sorted order. It now has to figure out what is at those indices, kind of like dereferencing the array, if you want to think of it that way.

So it iterates through and copies into another new array the values at the indices held by the indices array. It then returns this new array.

This pass through the indices array (to check whether an element already exists in it) occurs every time it tries to find the minimum, and it tries to find the minimum for every index. This is a triply nested loop. Plus it calls a doubly nested loop inside (which causes that to be a triply nested loop itself).
The time complexity is effectively 2n^3 + 2n.

Let's say you have:

> 4, 1, 5, 2, 3

The algorithm would find the first minimum, which is **1**, and place its index (2) into an index array.

> Original Array: 4, **1**, 5, 2, 3

> Indices Array: **1**, -, -, -, -

On the next pass, the algorithm will again find the **1** as the second element, which is index **1**. However, it will go through the indices array to see if the 2 is already in there. Sure enough, it is, so it doesn't set that as the minimum. The next one it finds is the value **2** at index **3**.

> Original Array: 4, 1, 5, **2**, 3

> Indices Array: 1, **3**, -, -, -

Then it does this again. It encounters the **1**, iterates through the indices array, finds it, and then ignores it. It then stumbles upon the **2**, iterates through the indices array, finds it, and ignores that value.
Next, it finds the value **3** in the original array (at index **4**), which it does not find in the indices array, so it sets that into the indices array.

> Original Array: 4, 1, 5, 2, **3**

> Indices Array: 1, 3, **4**, -, -

Next it finds the **4**, but it ignores all the smaller values after it because their indices are already existent in the indices array, so it pushes the index of the 4, whic is **0**.

> Original Array: **4**, 1, 5, 2, 3

> Indices Array: 1, 3, 4, **0**, -

And finally, it finds the 5, has to ignore everything else, and pushes its index (**2**) into the indices array.

> Original Array: 4, 1, **5**, 2, 3

> Indices Array: 1, 3, 4, 0, **2**


Now that it has finished getting all the indices, it proceeds to place into a new array the values at those indices one at a time. It starts with the first in the indices array, a **1**, and finds that the value at index **1** in the original array is actually **1**. It pushes this as the first element in a new array.

> Original Array: 4, **1**, 5, 2, 3

> Indices Array: **1**, 3, 4, 0, 2

> New Array: **1**, -, -, -, -

Then it does the next element.

> Original Array: 4, 1, 5, **2**, 3

> Indices Array: 1, **3**, -, -, -

> New Array: 1, **2**, -, -, -

Then the next;.

> Original Array: 4, 1, 5, 2, **3**

> Indices Array: 1, 3, **4**, -, -

> New Array: 1, 2, **3**, -, -

Then the next.

> Original Array: **4**, 1, 5, 2, 3

> Indices Array: 1, 3, 4, **0**, -

> New Array: 1, 2, 3, **4**, -

Then the last.

> Original Array: 4, 1, **5**, 2, 3

> Indices Array: 1, 3, 4, 0, **2**

> New Array: 1, 2, 3, 4, **5**

Finally, it is done. Horrible.
It returns the new array.