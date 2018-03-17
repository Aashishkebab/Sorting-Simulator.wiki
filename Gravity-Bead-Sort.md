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
Let's go through it from right to left, bottom to top.

First the **5** at the far right on the third row falls down to the bottom:
> * 4 4 4 4
> * 1
> * 5 5 5 5
> * 2 2
> * 3 3 3   **5**

> * 4
> * 1 **4**
> * 5 5 **4**
> * 2 2 **5** **4**
> * 3 3 3 **5** **5**