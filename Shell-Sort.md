### Average time complexity - O(n^2)
### Best-Case time complexity - O(n^2)
### Worst-Case time complexity - O(n * (log(n))^2)
### Worst-case space complexity - O(1)

**Shell Sort** is a mixture of **Insertion Sort** and **Comb Sort**/**Bubble Sort**.
It compares items by a varying distance from each other in the array. Every pass, it shrinks the gap by a **shrink factor**. In the case of this particular program, I used a shrink factor of **2**, so I'll use that in the example.

Let's say you have the following array:

> 4, 1, 5, 2, 3

The gap size starts at array size _divided by **2**_, which is 2.5, which rounds down to **2**. This is because it is stored as an integer, which loses all information after the decimal point.

It compares the **first** and **third** elements (because the third element is 2 away from the first, and 2 is the gap size). They are in order, so it ignores them.
Same goes for the **second** and **fourth** elements, which are in order.

> 4, 1, 5, 2, 3