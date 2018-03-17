### Average time complexity - O(2n^2)
### Best-Case time complexity - Ω(4n)
### Worst-Case time complexity - O(3n^2)
### Worst-case space complexity - Ω(n^2)

**Gravity Sort**, also known as **Bead Sort**, is a sorting algorithm based on the [abacus](https://en.wikipedia.org/wiki/Abacus). It is theoretically fast because you would only drop the beads into their positions, but in practice it is quite slow because it is implemented on a single thread and it consumes a lot of memory.

The algorithm is quite complicated. It creates a two-dimensional grid of the items, and then lets items 'fall' into place.

Take the following array:

> 4, 1, 5, 2, 3

Gravity Sort creates a two-dimensional abacus from this:

> * 4 4 4 4
> * 1
> * 5 5 5 5 5
> * 2 2
> * 3 3 3

It then lets the beads 'fall' into place.
Let's go through it from bottom to top.

First the two third and fourth **5**s on the third row fall down to the bottom:
> * 4 4 4 4
> * 1
> * 5 5 5
> * 2 2
> * 3 3 3 **5** **5**

Next the third **5** falls down one level to the second row from the bottom.
> * 4 4 4 4
> * 1
> * 5 5
> * 2 2 **5**
> * 3 3 3 5 5

Next the fourth **4** falls down to the second from the bottom row.
> * 4 4 4
> * 1
> * 5 5
> * 2 2 5 **4**
> * 3 3 3 5 5

Next the third **4** falls down two rows to the middle row.
> * 4 4
> * 1
> * 5 5 **4**
> * 2 2 5 4
> * 3 3 3 5 5

Next the second **4** falls down one row.
> * 4
> * 1 **4**
> * 5 5 4
> * 2 2 5 4
> * 3 3 3 5 5

The abacus is now complete.
The algorithm now counts the number of elements in each row.

The first row has one element. The second row has two elements. The third row has three elements. The fourth row has four elements. The fifth row has five elements.

> **1**, **2**, **3**, **4**, **5**

This abucus works in all situations with the set of natural numbers.