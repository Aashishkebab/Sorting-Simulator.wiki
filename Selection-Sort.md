### Average time complexity - O(n^2)
### Best-Case time complexity - O(n^2)
### Worst-Case time complexity - O(n^2)
### Worst-case space complexity - O(1)

**Selection Sort** is one of the most simple algorithms to understand.
It starts at the first index and then iterates through the array from left to right. It starts by find the location of smallest element in the array, and then swaps it with the item at the first index. It then proceeds to the second index, finds the location of second smallest item in the array (ignoring first item because it already knows it is sorted), and swaps that with the second index. It then proceeds to the third, and on and on.

For example, let's say you have array:

> 4, 1, 5, 2, 3

Selection Sort would find the smallest item '1', which is located in the second index. It would then swap the first element with that one. Array would now look like this:

> **1**, **4**, 5, 2, 3

Then it would move on to the second element, and find that the next smallest item in the array (not including the first item), which is a '2', in the fourth position. It would then swap that with whatever is in the second position (a '4').

> 1, **2**, 5, **4**, 3

Then it moves on to the third element, finds the next smallest item (a **3**), and performs the swap.

> 1, 2, **3**, 4, **5**

Now the array is sorted, but the algorithm still iterates through the last two elements (**4** and **5**). It doesn't actually perform a swap when the element is in the correct place (that would be a waste).