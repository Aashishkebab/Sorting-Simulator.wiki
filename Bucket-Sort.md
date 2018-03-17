### Average time complexity - Θ(n)
### Best-Case time complexity - Ω(n)
### Worst-Case time complexity - O(n^2)
### Worst-case space complexity - O(n)

**Bucket Sort** is most likely the fastest sorting algorithm for numbers. It only works on the set of positive numbers, and negative numbers would cause it to fail (though an implementation _could_ be made to work with negatives, it would be slower).

It splits elements into "buckets" based on their most significant digits and then performs [Insertion Sort](https://github.com/Aashishkebab/Sorting-Simulator/wiki/Insertion-Sort) on each bucket.

Let's say we have the following array:

> 45, 41, 67, 33, 62

Bucket sort would create three buckets for this, in order of most significant digit (or possibly ten buckets, but only fill three).

> 33

> 45, 41

> 67, 62

It then calls Insertion Sort on each of these buckets. It could potentially use a different algorithm as well.

> 33

> **41**, **45**

> **62**, **67**

Now it combines these back together.

> 33, 41, 45, 62, 67