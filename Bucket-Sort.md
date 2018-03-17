### Average time complexity - Θ(n)
### Best-Case time complexity - Ω(n)
### Worst-Case time complexity - O(n^2)
### Worst-case space complexity - O(Integer.MAX_VALUE)

**Bucket Sort** is most likely the fastest sorting algorithm for numbers. It only works on the set of natural numbers, and negative integers would cause it to fail.

It splits elements into "buckets" based on their values.

Let's say we have the following array:

> 4, 1, 5, 1, 9

Bucket sort would create ten buckets for this (because **9** is the greatest value).
It would then count the number of each value, and place them at the index of that value, in a bucket array.
It starts the buckets array at all 0s.

> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0

There is one **4** in the array. So it increments index 4 (the **fifth** element) in the buckets array.

> Original array: _4_, 1, 5, 1, 9

> Bucket Array: 0, 0, 0, 0, **1**, 0, 0, 0, 0, 0

Then the next item in the original array is **1**. So it increments index 1 (the **second** element).

> Original array: 4, _1_, 5, 1, 9

> Bucket Array: 0, **1**, 0, 0, 1, 0, 0, 0, 0, 0

Then the next item in the original array is **5**. So it increments index 5 (the **sixth** element).

> Original array: 4, 1, _5_, 1, 9

> Bucket Array: 0, 1, 0, 0, 1, **1**, 0, 0, 0, 0

Then the next item in the original array is **1**. So it increments index 1 (the **second** element).

> Original array: 4, 1, 5, _1_, 9

> Bucket Array: 0, **2**, 0, 0, 1, 1, 0, 0, 0, 0

Then the next item in the original array is **9**. So it increments index 9 (the **tenth** element).

> Original array: 4, 1, 5, 1, _9_

> Bucket Array: 0, 2, 0, 0, 1, 1, 0, 0, 0, **1**

The **bucket array** has been completed. Now it places items back into the original array based on their indices.
Index **0** has no items. Index **1** (the **second** element) has two items. Since it is index **1**, it places the value **1** into the original array twice, starting at the left.

> Original array: **1**, **1**, 5, 1, 9

> Bucket Array: 0, 2, 0, 0, 1, 1, 0, 0, 0, 1

Next, it keeps going. It finds that at index **4** there is a **1** in the Bucket Array, so it places one **4** in the array at the next index.

> Original array: 1, 1, **4**, 1, 9

> Bucket Array: 0, 2, 0, 0, 1, 1, 0, 0, 0, 1

Next, it finds a **1** at index **5**, so it places one **5** next in the original array, immediately after the element it just placed.

> Original array: 1, 1, 4, **5**, 9

> Bucket Array: 0, 2, 0, 0, 1, 1, 0, 0, 0, 1

Finally, it sees the **1** in the Bucket Array at index **9**. So it places a **9** into the original array.

> Original array: 1, 1, 4, 5, **9**

The array is now sorted.