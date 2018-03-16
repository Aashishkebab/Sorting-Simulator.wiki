### Average time complexity - O(n * log(n))
### Best-Case time complexity - O(n * log(n))
### Worst-Case time complexity - O(n^2)
### Worst-case space complexity - O(n)

**Quick Sort** is an intuitive algorithm that works by choosing pivots.
It chooses a pivot element, then moves every element _smaller_ than the pivot to its _left_, and every element _greater_ to its _right_. It then recursively calls itself on each of those "piles". My implementation uses the **last** element in the array as the pivot point.

Say we have this array (this is different from the arrays in the other pages):

> 5, 1, 4, 2, 3

Quick Sort would use the **last** item, in this case **3**, and use that as its pivot. It would move all elements _lower_ than **3** to its left. These are **1** and **2**, and they are in this order in the array itself. It would then move all elements _greater_ than **3** to its right, which are **5** and **4**.

> 1, 2 - _3_ - **5**, **4**

It then recursively calls itself on the first half, using **2** as a pivot (because **2** is the last element). It moves all elements _less_ than 2 to its left, and all elements _greater_ to its right.

> 1, - _2_ -

The items were already in order. It can't recurse any further, so it returns.

> 1, 2 - _3_ - 5, 4

Now the algorithm calls itself on the right side of the pivot.

> 5, 4

It chooses **4** as the pivot because it is the last element. It moves all elements _less_ than 4 to its left and all _greater_ to its right.

> - _4_ - **5**

Since there are only two elements, it cannot recurse any further, so it returns.

> 1, 2 - _3_ - **4**, **5**

All recursive calls have completed, so sorting is complete.