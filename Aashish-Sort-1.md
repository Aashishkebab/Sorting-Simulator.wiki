### Time complexity - O(Total number of _digits_ in array = n * average_number_of_digits)
### Worst-case space complexity - O(largest number % 10 = "maximum number of digits")

**Aashish Sort 1** is an original sorting algorithm I invented. It is based on the idea behind **Bucket Sort** and **Radix Sort**, but it is recursive.

**Aashish Sort 1** separates items by their most significant digits, then recursively calls itself, ignoring the first most significant digit, then the second most significant digit, then the third, etc.

Take the following array as an example:

> 58, 47, 1, 43, 47, 106

First the algorithm would start off by finding the largest number in the array, which is **106**.
It counts the number of digits, **3**, which is in the hundreds place. It then separates all the arrays into ten **buckets** based on their **third** digit from the right, the **hundreds place**. The buckets would be the numbers **0** through **9**. I have labelled them **000** through **999** to make it easier to understand.

In this case, there is only one number whose hundreds place is non-zero. Here is the result of this operation:

>Original array: 58, 47, 1, 43, 47, 106

> Bucket **0**xx: 58, 47, 1, 43, 47

> Bucket **1**xx: 106

> Buckets **2**xx through **9**xx are empty.

Next, the algorithm recursively calls itself on each of the above buckets, but ignores the _hundreds_ place and moves on to the _tens_ place.
It first calls itself on Bucket **0**00.
It separates these numbers into nine buckets based on their _tens_ place. Like so:

>Original Bucket **0**xx: 58, 47, 1, 43, 47

> Bucket 0**0**x: 1

> Buckets 0**1**x through 0**3**0 are empty.

> Bucket 0**4**x: 47, 43, 47

> Bucket 0**5**x: 58

> Buckets 0**6**x through 0**9**x are empty.

Now it recursively calls itself on each of the above buckets. Bucket 0**0**0 has only one item, so it ignores it.

It calls itself on _Bucket 40_, ignoring the _ten's_ place and moving on to the _ones place_.

>Original Bucket 0**4**0: 47, 43, 47

> Buckets 04**0** through 04**9** are empty.

> Bucket 04**3**: 43

> Buckets 04**4** through 04**6** are empty.

> Bucket 04**7**: 47, 47

> Buckets 04**8** and 04**9** are empty.

Now it is done with Bucket 0**4**x, so it returns:

>Original Bucket **0**xx: 58, 47, 1, 43, 47

> Bucket 0**0**x: 1

> Buckets 0**1**x through 0**3**x are empty.

> Bucket 0**4**x: **43**, **47**, **47**

> Bucket 0**5**x: 58

> Buckets 0**6**x through 0**9**0 are empty.

Now it calls itself on bucket 0**5**x. It only has one item, so it returns.

Finally, it merges everything back into the original array start at the first bucket, going from left to right, then moving on to the next bucket.

> **1**, **43** **47**, **47**, **58**.

Time complexity is extremely unstable. If the array is filled with _500_ one-digit numbers (numbers between **0** and **9**), then it will take roughly 500 cycles. However, if it is an array filled with _50_ ten-digit numbers (numbers between **10000000000** and **9999999999**) it will also take roughly 500 cycles.
In other words, this algorithm is unsuitable for arrays with very large numbers. However, while slower than **Counting Sort** and **Pigeonhole Sort**, it uses less space than both of those, so it can be seen as a compromise between those and the traditional algorithms.