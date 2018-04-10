### Average time complexity - O(n log n)
### Best-Case time complexity - O(n log n)
### Worst-Case time complexity - O(n * (log(n))^2)
### Worst-case space complexity - O(1)

**Shell Sort** is a mixture of **Insertion Sort** and **Comb Sort**/**Bubble Sort**.
It compares items by a varying distance from each other in the array. Every pass, it shrinks the gap by a **shrink factor**. In the case of this particular program, I used a shrink factor of **1.3**, so I'll use that in the example. 1.3 is supposedly the most optimal size.
If it swaps two items, it goes into insertion mode, where it compares the lower switched element with the one to its left (using the gap to figure out which element to compare against).

Let's say you have the following array:

> 4, 1, 5, 2, 3

The gap size starts at array size _divided by **1.3**_, which is 3.8, which rounds down to **3**. This is because it is stored as an integer, which loses all information after the decimal point.

It compares the **first** and **fourth** elements (because the fourth element is 3 away from the first, and 3 is the gap size). They are not in order, so it swaps them.

> **2**, 1, 5, **4**, 3

Now it does the **second** and **fifth** elements. These are in the right order. Pass one is complete.
Now it divides the gap by 1.3, which is 2.3, which rounds down to **2**.

It compares the **first** and **third**, which are correct. The **second** and **fourth** are also correct.
The **third** and **fifth** are not correct, however, so it swaps them.

> 2, 1, **3**, 4, **5**

With Comb Sort, it would have finished the pass here. But with Shell Sort, it is like Insertion Sort, in that it now compares the smaller value **3** with the one before it. So, it compares the **third** and **first** elements, which happen to be in the right order, so it does nothing.

Now it divides the gap by 1.3 again, resulting in 1.5, which rounds down to **1**.
Now it just performs normal Insertion Sort. It compares the **first** and **second**, which are out of order, so it swaps them.

> **1**, **2**, 3, 4, 5

It then iterates through, finds nothing else to swap, and exits, with the array being successfully sorted.