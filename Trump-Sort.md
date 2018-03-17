### Average time complexity - O(n^3)
### Best-Case time complexity - Θ(n^2)
### Worst-Case time complexity - Ω(n^3)
### Worst-case space complexity - O(3)

* This is satire. Please interpret it as such.
- I myself am an immigrant. I have nothing against immigrants, or any group of people.


**Trump Sort** is going to make sorting great again! It will build a _wall_ and keep all the _illegals_ out!.

This is very similar to [drop sort](https://github.com/Aashishkebab/Sorting-Simulator/wiki/Drop-Sort), except much faster, because it rounds up all of the **immigrants** and puts them in a **registry of terrorists**. This is very smart. Trump Sort was invented by a *stable genius* after all!
This is a slightly modified version of [Gant Laborde's idea[(https://medium.com/@gantlaborde/trump-sort-a-new-sorting-algorithm-b37b1133356a).

Take the following list of citizens for example:

> 4|, 1, 5, 2, 3

Trump Sort first builds a wall at element **4**.
Trump Sort compares the first two items, **4** and **1**. **1** is smaller, so it adds it to the registry of terrorists.

> 4, _1_, 5, 2, 3

Trump Sort then compares the wall **4** with **5**. **5** is greater, so it moves the wall to **5**.

> 4, _1_, 5| 2, 3

Next it compares the wall **5** with the next element, **2**. **2** is smaller, so it adds it to the registry.

> 4, _1_, 5| _2_, 3

Finally it compares the wall **5** with **3**. **3** is smaller, so that is added to the registry as well.

> 4, _1_, 5| _2_, _3_

Now it deports all the citizens in the registry.

> 4, 5|

Now the items inside the wall are sorted, and all the illegals have been deported.