## GUI
The program uses JavaFX
The alert dialog heights are calculated using a mathematical formula I created. It is a the natural log of the size of the content needed to be displayed times the square root of the content needed to be displayed plus one-fifth the height of the screen resolution. However, it has lower bound of one-fifth the screen resolution and upper bound 80% of the screen resolution.
The formula is the following:

`double windowHeight = Math.max((Screen.getPrimary().getVisualBounds().getHeight() / 5) + Math.sqrt(content.length()) * Math.log1p(content.length()), Screen.getPrimary().getVisualBounds().getHeight() / 5), Screen.getPrimary().getVisualBounds().getHeight() * 0.8);`

## Threads
There is a class that implements runnable (namely **Fork**) that has a switch block that calls the selected sorting method on the array. It also does most of the exception handling for the sorting functions.
Threads are created based on the **Input Size** / **block size**. For example,

> **Input Size** = 20, **Block Size** = 9

would create 3 threads. The first two would each sort arrays of size 9, the last would have an array of size 2 (the leftover elements).

## Initiating and Completing Sorting
The **Sort** class is a superclass for all the sorting subclasses, and contains many commonly used methods.
Also, it has the methods to generate the arrays, and start sorting the arrays.
It also handles merging the sorted blocks back into the original array. It waits until _allI threads are completed before merging.