Note: largest_value = Value of greatest integer in array.

### Time complexity - O(2n + largest_value)
### Space complexity - O(largest_value + 1)

This version of **Counting Sort** is most likely the fastest possible sorting algorithm for numbers. It only works on the set of natural numbers, and negative integers would cause it to fail.

This implementation of Counting Sort is one that completely prioritizes speed over memory usage. The size of the counts array is equal to the largest integer in the array. Its time complexity varies greatly depending on the value of the greatest element in the array.

The largest_value could be 10. Or it could be Integer.MAX_VALUE. We don't know up front.

It basically counts how many of each value exists, and places that count in an array of counts. The index in the array of counts _is_ the element's **value**.

Let's say we have the following array:

> 4, 1, 5, 1, 9

Counting sort would create ten slots for this (because **9** is the greatest value).
It would then count the number of each value, and place them at the index of that value, in a counts array.
It starts the counts array at all 0s.

> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0

There is one **4** in the array. So it increments index 4 (the **fifth** element) in the counts array.

> Original array: _4_, 1, 5, 1, 9

> Counts Array: 0, 0, 0, 0, **1**, 0, 0, 0, 0, 0

Then the next item in the original array is **1**. So it increments index 1 (the **second** element).

> Original array: 4, _1_, 5, 1, 9

> Counts Array: 0, **1**, 0, 0, 1, 0, 0, 0, 0, 0

Then the next item in the original array is **5**. So it increments index 5 (the **sixth** element).

> Original array: 4, 1, _5_, 1, 9

> Counts Array: 0, 1, 0, 0, 1, **1**, 0, 0, 0, 0

Then the next item in the original array is **1**. So it increments index 1 (the **second** element).

> Original array: 4, 1, 5, _1_, 9

> Counts Array: 0, **2**, 0, 0, 1, 1, 0, 0, 0, 0

Then the next item in the original array is **9**. So it increments index 9 (the **tenth** element).

> Original array: 4, 1, 5, 1, _9_

> Counts Array: 0, 2, 0, 0, 1, 1, 0, 0, 0, **1**

The **counts array** has been completed. Now it places items back into a new array based on their indices.
Index **0** has no items. Index **1** (the **second** element) has two items. Since it is index **1**, it places the value **1** into the new array twice, starting at the left.

_Note: In the actual implementation the original array is directly overwritten, but I used a new blank array in this to visualize changes to it easier._

> New array: **1**, **1**, -, -, -

> Counts Array: 0, 2, 0, 0, 1, 1, 0, 0, 0, 1

Next, it keeps going. It finds that at index **4** there is a **1** in the Counts Array, so it places one **4** in the array at the next index.

> New array: 1, 1, **4**, -, -

> Counts Array: 0, 2, 0, 0, 1, 1, 0, 0, 0, 1

Next, it finds a **1** at index **5**, so it places one **5** next in the new array, immediately after the element it just placed.

> New array: 1, 1, 4, **5**, -

> Counts Array: 0, 2, 0, 0, 1, 1, 0, 0, 0, 1

Finally, it sees the **1** in the Counts Array at index **9**. So it places a **9** into the new array.

> New array: 1, 1, 4, 5, **9**

The array is now sorted.