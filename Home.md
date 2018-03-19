Hi.

# Inputs
## Input Type
How items in the array are generated.

### Already Sorted
Generates an array of numbers increasing in size, starting from **Smallest Number** and ending at **Largest Number**.
The generator attempts to have a balanced amount of each number based on the **input size**.

### Reverse Order
Generates an array of numbers decreasing in size from **Largest Number** to **Smallest Number**.
Balances the number of appearances of each number based on the **Input Size**.

### Random
Generates an array of a bunch of randomized numbers in the range between **Smallest Number** and **Largest Number**.

## Input Parameters
The text fields for user input. The generator will generate integers between **Smallest Number** and **Largest Number**. The number of generated items is based on the **Input Size**.
If a non-random **Input Type** is selected, then the generator will try to create an equal number of each generated integer.
For example, if the user inputs
> **Input Size** = 10, **Smallest Number** = -2, and **Largest Number** = 2, **Input Type** = _Already Sorted_

then the generated array will be

> -2, -2, -1, -1, 0, 0, 1, 1, 2, 2.

If the user inputs

> **Input Size** = 6, **Smallest Number** = 0, and **Largest Number** = 12, **Input Type** = _Reverse order_

then the generated array will be

> 12, 10, 8, 6, 4, 2.

### Input Size
The number of generated items.

### Smallest Number
The lowest value integer in the generated array.

### Largest Number
The highest value integer in the array.

### Block Size
The number of array items in each thread.
The program splits the sorting into multiple concurrent threads based on the **Input Size** / **Block Size**. At the end, the individually sorted arrays are merged via _Merge Sort_.