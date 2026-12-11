---
tags: 
- Algorithms
MOC: Programming
Course: "https://www.boot.dev/courses/learn-data-structures-and-algorithms-python"
---
[[_0000 Home|Home]] | [[_0006 Programming MOC|Back to Programming MOC]] | [[PG Alogrithms index|Back to index]]
# Big O Notation

There are _a lot_ of existing algorithms; some are fast and some are slow. Some use lots of memory. It can be hard to decide which algorithm is the best to solve a particular problem.

["Big O"](https://en.wikipedia.org/wiki/Big_O_notation) analysis (pronounced "Big Oh", not "Big Zero") is one way to compare the practicality of algorithms by classifying their [time complexity](https://en.wikipedia.org/wiki/Time_complexity).

> Big O is a characterization of algorithms according to their worst-case growth rates

We write Big-O notation like this:

```
O(formula)
```

Where `formula` describes how an algorithm's run time or space requirements grow **as the input size grows.**

- `O(1)` - constant
- `O(log n)` - logarithmic
- `O(n)` - linear
- `O(n^2)` - squared
- `O(2^n)` - exponential
- `O(n!)` - factorial

The following widget shows the growth rate of several different Big O categories. The size of the input is shown on the `x axis` and how long the algorithm will take to complete is shown on the `y axis`.

### Big O Growth

Compare how common Big O categories grow as input size increases.

As the size of inputs grows, the algorithms become slower to complete (take longer to run). The _rate_ at which they become slower is defined by their Big O category.

For example, `O(n)` algorithms slow down more slowly than `O(n^2)` algorithms.

## The Worst Big-O Category?

The algorithms that slow down the fastest in our chart are the factorial and exponential algorithms, or `O(n!),` and `O(2^n)`.

# O(n) - Order "n"

`O(n)` is _very_ common - When the number of steps in an algorithm grows at the same rate as its input size, it's classified as `O(n)`

For example, our `find min` algorithm from earlier is `O(n)`:

1. Set `min` to positive infinity.
2. For each number in the list, compare it to `min`. If it is smaller, set `min` to that number.
3. `min` is now set to the smallest number in the list.

The input to the `find min` algorithm is a list of size `n`. Because we loop over each item in the input once, we add one step to our algorithm for each item in our list.

As we use `find min` with larger and larger inputs, the length of time it takes to execute the function grows at a steady linear pace. We can reasonably estimate the time it will take to run, based on a previous measurement. If we find that:

| Input size           | Time to run |
| -------------------- | ----------- |
| `find_min(10 items)` | 2 ms        |

Then we can estimate the following:

| Input size              | Time to run |
| ----------------------- | ----------- |
| `find_min(100 items)`   | 20 ms       |
| `find_min(1000 items)`  | 200 ms      |
| `find_min(10000 items)` | 2000 ms     |
# O(n^2) - Order "N Squared"

`O(n^2)` grows in complexity much more rapidly. That said, for small and medium input sizes, these algorithms can still be very useful.

A common reason an algorithm falls into `O(n^2)` is a _nested loop_ where each loop iterates over `n` items:

```python
for person_one in persons:
    for person_two in persons:
        # every combination of people
        # will go on a date... twice!
        go_on_date(person_one, person_two)
```
## Observe

When you run your completed code, notice how each successive call to `does_name_exist` takes quite a bit longer. Assuming the length of `first_names` and `last_names` is the same, each new name doesn't add `n` steps to the algorithm; the total number of steps grows quadratically with the size of the input, making the total work `O(n^2)`.

If `does_name_exist(10 names, 10 names)` takes just `1` second to complete, then we can estimate:

- `does_name_exist(100 names, 100 names)` = `100` seconds
- `does_name_exist(1000 names, 1000 names)` = `10,000` seconds
- `does_name_exist(10000 names, 10000 names)` = `1,000,000` seconds
# O(nm)

`O(nm)` is _very_ similar to `O(n^2)`, but instead of a single input that we care about, there are two. If `n` and `m` increase at the same rate, then `O(nm)` is effectively the same as `O(n^2)`. However, if `n` or `m` increases faster or slower, then it's useful to track their complexity separately.

## Assignment

LockedIn needs a new tool that allows big brands to see how many of an influencer's followers are loyal to their brand. Complete the `get_avg_brand_followers` function. It takes two inputs:

- `all_handles`: a 2-dimensional list, or "list of lists" of strings representing user handles on a per-influencer basis.
- `brand_name`: a string.

`get_avg_brand_followers` returns the [average](https://en.wikipedia.org/wiki/Arithmetic_mean) number of handles that contain the `brand_name` per influencer. Each list represents the audience of a single influencer.

### Example Input/Output

Input:

```py
all_handles = [
    ["cosmofan1010", "cosmogirl", "billjane321"],
    ["cosmokiller", "gr8", "cosmojane3"],
    ["iloveboots", "paperthin"],
]
brand_name = "cosmo"
```

Expected output: 1.33 (handles per influencer, because 4 handles contained "cosmo" and there are 3 lists)

## Observe

Regarding Big O, the number of influencers (the number of lists) matters. That's our `n`. However, the average number of followers of each influencer (the average length of the lists) is just as important. That's our `m`.

# Constants Don't Matter

Big-O notation only describes the _theoretical growth rate_ of algorithms. It doesn't deal with the actual time an algorithm takes to run on a given machine. As such, when doing Big O analysis, we don't let ourselves get bogged down in details.

For example, take a look at the following functions:

```python
def print_names_once(names: list[str]) -> None:
    for name in names:
        print(name)
```

```python
def print_names_twice(names: list[str]) -> None:
    for name in names:
        print(name)
    for name in names:
        print(name)
```

As you would expect, `print_names_once` will take half the time to run as `print_names_twice`. And in the real world of software engineering, doubling the speed is _awesome_. The funny thing about Big O analysis is that **we don't care**. We're academics™.

Both of the functions above have the same rate of growth, `O(n)`. You might be tempted to say, "`print_names_twice` should be `O(2 * n)`" but you would be missing the whole point of Big O.

Constants affect _actual_ runtime, but in Big O analysis we drop them because they don't affect how the runtime _scales_.

- `O(n + 3)` -> `O(n)`
- `O(2 * n)` -> `O(n)`
- `O(10 * n^2)` -> `O(n^2)`

# Order 1

`O(1)` means that no matter the size of the input, there is no growth in the runtime of the algorithm. This is also referred to as a "constant time" algorithm.

In Python, a [`dictionary`](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) offers the ability to look items up by key, which is an operation that is independent of the size of the dictionary:

```py
# this is a constant time lookup
org = organizations[org_id]
```

Dictionary lookups are `O(1)`. _Which is one of the reasons dictionaries and dictionary-equivalents in other languages are used all over the place_.

# Order Log N

`O(log(n))` algorithms are only slightly slower than `O(1)`, but _much_ faster than `O(n)`. They do grow according to the input size, `n`, but only according to the [log](https://en.wikipedia.org/wiki/Logarithm) of the input.

`O(n)`:

|n|time|
|---|---|
|8|8 ms|
|64|64 ms|
|1024|1024 ms|
|1048576|1048576 ms|

`O(log(n))`:

| n       | time  |
| ------- | ----- |
| 8       | 3 ms  |
| 64      | 6 ms  |
| 1024    | 10 ms |
| 1048576 | 20 ms |
## Binary Search
![[Pasted image 20261121142415.png|468]]
A [binary search algorithm](https://en.wikipedia.org/wiki/Binary_search_algorithm) is a common example of an `O(log(n))` algorithm. Binary searches work on a **pre-sorted list** of elements.

### Pseudocode

Given two inputs:

1. A list of `n` elements **sorted** from least to greatest
2. A `target` value:

Do the following:

- Set low = 0 and high = `n - 1`.
    
- While low <= high:
    
    - Set median (the position of the middle element) to `(low + high) // 2`, which is the greatest integer less than or equal to `(low + high) / 2`
    - If `list[median]` == `target`, return `True`
    - Else if `list[median]` < `target`, set low to `median + 1`
    - Otherwise set high to `median - 1`
- Return `False`
    

At each iteration of loop, we halve the list. Which makes the algorithm `O(log(n))`. In other words, to add one more step to the runtime, we'd have to **double the size** of the input. Binary searches are _fast_.

# Name Count

In LockedIn, we process _tons_ of users' names. They are often structured as lists of lists. For example, a separate list of users for each influencer's followers.

## Assignment

Complete the `count_names` function.

It should iterate over all the names in the nested `list_of_lists` and count all the instances of `target_name`, then return the count.

## Observe

What's the time complexity of your solution? It should be `O(n)` on the total number of names, but `O(mn)` if you consider `m` to be the number of lists and `n` to be the average length of a list.

# Sorting Algorithms

Almost every action you take in a web app relies on sorted data. Just looking up a user's profile in a database likely relies on a sorted index (which we'll talk about in another course).

Fortunately, most programming languages provide their own standard sorting implementation. In Python, for example, we can use the [`sorted`](https://docs.python.org/3/library/functions.html#sorted) function:

```python
items = [1, 5, 3]
print(sorted(items))  # [1, 3, 5]
```

# Bubble Sort

Wait, if the standard `sorted()` function exists, why should we learn to write a sorting algorithm from scratch?
![[Pasted image 20261121142743.png|382]]
In all seriousness, in this chapter we'll be building some of the most famous sorting algorithms from scratch because:

- It's good to understand how they work under the hood
- It's great algorithmic thinking practice
- It's fun! (at least for me)

[Bubble sort](https://en.wikipedia.org/wiki/Bubble_sort) is a very basic sorting algorithm named for the way elements "bubble up" to the top of the list.

Bubble sort repeatedly steps through a slice and compares adjacent elements, swapping them if they are out of order. It continues to loop over the slice until the whole list is completely sorted. Here's the pseudocode:

1. Set `swapping` to `True`
2. Set `end` to the length of the input list
3. While `swapping` is `True`:
    1. Set `swapping` to `False`
    2. For `i` from the 2nd element to `end`:
        - If the `(i-1)`th element of the input list is greater than the `i`th element:
            1. Swap the `(i-1)`th element and the `i`th element
            2. Set `swapping` to `True`
    3. Decrement `end` by one
4. Return the sorted list

Try stepping through a small example:

### Bubble Sort

Step through bubble sort and watch adjacent values trade places.

# Bubble Sort Big O

Implementation reference:

```python
def bubble_sort(nums: list[int]) -> list[int]:
    swapping = True
    end = len(nums)
    while swapping:
        swapping = False
        for i in range(1, end):
            if nums[i - 1] > nums[i]:
                temp = nums[i - 1]
                nums[i - 1] = nums[i]
                nums[i] = temp
                swapping = True
        end -= 1
    return nums
```

## Best and Worst Case

Sometimes it's useful to know how the algorithm will perform based on _what the input data is_ instead of just how much data there is. In the case of bubble sort (and many other algorithms), the best and worst case scenarios can actually change the time complexity.

- Best case: If the data is pre-sorted, bubble sort becomes really fast. Can you see why?
- Worst case: If the data is in reverse order, bubble sort becomes really slow (but still in the same complexity class as random data). Can you see why?

# Why Bubble Sort?

Bubble sort is famous for how easy it is to write and understand.

However, it's one of the slowest sorting algorithms, and as a result is almost never used in practice. That said, we covered it because it's a useful thought exercise so that you can appreciate why the more complex and performant algorithms are better. Let's cover those next.

# Merge Sort

Merge sort is a [recursive](https://en.wikipedia.org/wiki/Recursion) sorting algorithm and it's quite a bit faster than bubble sort. It's a [divide and conquer algorithm.](https://en.wikipedia.org/wiki/Divide-and-conquer_algorithm):

- **Divide**: divide the large problem into smaller problems, and recursively solve the smaller problems
- **Conquer**: Combine the results of the smaller problems to solve the large problem

In merge sort we:

- Divide the array into two (equal) halves (divide)
- Recursively sort the two halves
- Merge the two halves to form a sorted array (conquer)

## Algorithm

The algorithm consists of two separate functions, `merge_sort()` and `merge()`.

`merge_sort()` divides the input array into two halves, calls itself on each half, and then merges the two sorted halves back together in order.

The `merge()` function merges two already sorted lists back into a single sorted list. At the lowest level of recursion, the two "sorted" lists will each only have one element. Those single element lists will be merged into a sorted list of length two, and we can build from there.

_In other words, all the "real" sorting happens in the `merge()` function._

### merge_sort() pseudocode

Input: `A`, an unsorted list of integers

1. If the length of `A` is less than `2`, it's already sorted so return it
2. Split the input array into two halves down the middle
3. Call `merge_sort()` twice, once on each half
4. Return the result of calling merge(`sorted_left_side`, `sorted_right_side`) on the results of the `merge_sort()` calls

### merge() pseudocode

Inputs: `A` and `B`. Two sorted lists of integers

1. Create a new `final` list of integers.
2. Set `i` and `j` equal to zero. They will be used to keep track of indexes in the input lists (`A` and `B`).
3. Use a loop to compare the current elements of `A` and `B`:
    - While `i < len(A)` and `j < len(B)`, compare `A[i]` and `B[j]`.
    - Append the smaller or equal value to `final`.
    - Increment the index for the list you just took from.
    - Stop when either list is exhausted.
4. After comparing all the items, there may be some items left over in either `A` or `B`. Add those extra items to the final list.
5. Return the final list.

### Merge Step

Step through the merge step that combines two sorted lists.

# Merge Sort Big O

Merge sort implementation reference:

```python
def merge_sort(nums: list[int]) -> list[int]:
    if len(nums) < 2:
        return nums
    first = merge_sort(nums[: len(nums) // 2])
    second = merge_sort(nums[len(nums) // 2 :])
    return merge(first, second)


def merge(first: list[int], second: list[int]) -> list[int]:
    final = []
    i = 0
    j = 0
    while i < len(first) and j < len(second):
        if first[i] <= second[j]:
            final.append(first[i])
            i += 1
        else:
            final.append(second[j])
            j += 1
    while i < len(first):
        final.append(first[i])
        i += 1
    while j < len(second):
        final.append(second[j])
        j += 1
    return final
```
![[Pasted image 20261121142940.png|395]]

# Why Merge Sort?

Pros:

- **Fast**: Merge sort is much faster than bubble sort. `O(n*log(n))` instead of `O(n^2)`.
- **Stable**: Merge sort is a [stable sort](https://en.wikipedia.org/wiki/Category:Stable_sorts) which means that values with duplicate keys in the original list will be in the same order in the sorted list.

Cons:

- **Memory usage**: Most sorting algorithms can be performed using a single copy of the original array. Merge sort requires extra subarrays in memory.
- **Recursive**: Merge sort requires many recursive function calls, and in many languages (like Python), this can incur a performance penalty.

## Reference

```python
def merge_sort(nums: list[int]) -> list[int]:
    if len(nums) < 2:
        return nums
    first = merge_sort(nums[: len(nums) // 2])
    second = merge_sort(nums[len(nums) // 2 :])
    return merge(first, second)


def merge(first: list[int], second: list[int]) -> list[int]:
    final = []
    i = 0
    j = 0
    while i < len(first) and j < len(second):
        if first[i] <= second[j]:
            final.append(first[i])
            i += 1
        else:
            final.append(second[j])
            j += 1
    while i < len(first):
        final.append(first[i])
        i += 1
    while j < len(second):
        final.append(second[j])
        j += 1
    return final
```

# Insertion Sort

Insertion sort builds a sorted list one item at a time. It's much less efficient on large lists than merge sort because it's `O(n^2)`, but it's actually faster (not in Big O terms, but due to smaller constants) than merge sort on small lists.

## Tip

In some languages you need to use a `temp` variable to swap values, but in python you can do that in a single line:

```python
a = 5
b = 3
a, b = b, a
print(a)
# 3
print(b)
# 5
```

# Insertion Sort Big O

Insertion sort has a Big O of `O(n^2)`, because that is its _worst case_ complexity.

The outer loop of insertion sort always executes `n` times, while the inner loop depends on the input.

- **Best case**: If the data is pre-sorted, insertion sort becomes really fast. Can you see why?
- **Average case**: The average case is `O(n^2)` because the inner loop will execute about half of the time.
- **Worst case**: If the data is in reverse order, it's still `O(n^2)` and the inner loop will execute every time.

## Reference

```python
def insertion_sort(nums: list[int]) -> list[int]:
    for i in range(len(nums)):
        j = i
        while j > 0 and nums[j - 1] > nums[j]:
            nums[j], nums[j - 1] = nums[j - 1], nums[j]
            j -= 1
    return nums
```

# Why Use Insertion Sort?

- **Fast**: for very small data sets (even faster than merge sort and quicksort, which we'll cover later)
- **Adaptive**: Faster for partially sorted data sets
- **Stable**: Does not change the relative order of elements with equal keys
- **In-Place**: Only requires a constant amount of memory
- **Online**: Can sort a list as it receives it

## Why Is Insertion Sort Fast for Small Lists?

Many production sorting implementations use insertion sort for very small inputs under a certain threshold (very small, like `10`-ish), and switch to something like quicksort for larger inputs. They use insertion sort because:

- There is no recursion overhead
- It has a tiny memory footprint
- It's a stable sort as described above

## Reference

```python
def insertion_sort(nums: list[int]) -> list[int]:
    for i in range(len(nums)):
        j = i
        while j > 0 and nums[j - 1] > nums[j]:
            nums[j], nums[j - 1] = nums[j - 1], nums[j]
            j -= 1
    return nums
```

# Quicksort

Quicksort is an efficient sorting algorithm that's widely used in production sorting implementations. Like merge sort, quicksort is a recursive [divide and conquer algorithm.](https://en.wikipedia.org/wiki/Divide-and-conquer_algorithm)

**Divide**:

- Select a pivot element that will _preferably_ end up close to the center of the sorted pack
- Move everything onto the "greater than" or "less than" side of the pivot
- The pivot is now in its final position
- Recursively repeat the operation on both sides of the pivot

**Conquer**:

- The array is sorted after all elements have been through the pivot operation

## Pseudocode

- Select a "pivot" element - We'll arbitrarily choose the last element in the list
- Move through all the elements in the list and swap them around until all the numbers less than the pivot are on the left, and the numbers greater than the pivot are on the right
- Move the pivot between the two sections where it belongs
- Recursively repeat for both sections

`i` marks the end of the section smaller than the pivot. It starts at `low - 1` because that section is empty. After scanning, `i + 1` is where the pivot belongs.

# Quicksort Big O

On average, quicksort has a Big O of `O(n*log(n))`. In the worst case, and assuming we don't take any steps to protect ourselves, it can degrade to `O(n^2)`. `partition()` has a single for-loop that ranges from the lowest index to the highest index in the array. By itself, the `partition()` function is `O(n)`. The overall complexity of quicksort is dependent on _how many times_ `partition()` is called.

**Worst case**: The input is already sorted. An already sorted array results in the pivot being the largest or smallest element in the partition each time, so each call only peels off one element. That's `n` levels of recursion, each doing up to `n` work in `partition()`.

**Best case**: The pivot is the middle element of each sublist, which results in only `log(n)` levels of recursion, each doing `n` total work in `partition()`.

## Reference

```python
def quick_sort(nums: list[int], low: int, high: int) -> None:
    if low < high:
        p = partition(nums, low, high)
        quick_sort(nums, low, p - 1)
        quick_sort(nums, p + 1, high)


def partition(nums: list[int], low: int, high: int) -> int:
    pivot = nums[high]
    i = low
    for j in range(low, high):
        if nums[j] < pivot:
            nums[i], nums[j] = nums[j], nums[i]
            i += 1
    nums[i], nums[high] = nums[high], nums[i]
    return i
```

# Fixing Quicksort

While the version of quicksort that we implemented is almost always able to perform at speeds of `O(n*log(n))`, its Big O is still technically `O(n^2)` due to the worst-case scenario. We can fix this by altering the algorithm slightly.

Two of the approaches are:

- Shuffle input randomly before sorting. This can trivially be done in `O(n)` time.
- Actively find the median of a sample of data from the partition, this can be done in `O(1)` time.

## Random Approach

The random approach is easier to code, which is nice if you're the one writing the code.

The function simply shuffles the list into random order before sorting it, which is an `O(n)` operation. The likelihood of shuffling a large list into sorted order is so low that it's not worth considering.

## Median Approach

Another popular solution is to use the "median of three" approach. Three elements (for example: the first, middle, and last elements) of each partition are chosen and the median is found between them. That item is then used as the pivot.

This approach has less overhead, and also doesn't require randomness to be injected into the function, meaning it can remain deterministic and _pure_.

# Why Use Quicksort?

Pros:

- **Very fast**: At least it is in the average case
- **In-Place**: Saves on memory, doesn't need to do a lot of copying and allocating

Cons:

- **Typically unstable**: changes the relative order of elements with equal keys
- **Recursive**: can incur a performance penalty in some implementations
- **Pivot sensitivity**: if the pivot is poorly chosen, it can lead to poor performance

All this said, quicksort is widely used in the real world because the trade-offs are often worth it. For example, it's a [default in PostgreSQL](https://airbyte.com/blog/postgresql-query-plans-for-sorting-data#:~:text=few%20different%20algorithms.-,Quicksort,-This%20is%20the), a popular open-source database.

I'd also like to shoutout [Timsort](https://en.wikipedia.org/wiki/Timsort), a hybrid of merge sort and insertion sort that was Python's default from version 2.3 to 3.10. As of Python 3.11, it's been replaced by Powersort, which makes _small but meaningful_ improvements.

# Selection Sort

Another sorting algorithm we never covered in-depth is called "selection sort". It's similar to bubble sort in that it works by repeatedly swapping items in a list. However, it's slightly more efficient than bubble sort because it only makes _one_ swap per iteration.

Selection sort pseudocode:

1. For each index:
    1. Set `smallest_idx` to the current index (of the outer loop)
    2. For each index from `i + 1` to the end of the list:
        1. If the number at the inner loop index is smaller than the number at `smallest_idx`, set `smallest_idx` to the inner loop index
    3. Swap the number at the outer loop index with the number at `smallest_idx`
2. Return the sorted list

# Polynomial vs. Exponential

Broadly speaking, algorithms can be classified into two categories:

- "Polynomial time"
- "Exponential time"
![[Pasted image 20261121143423.png|407]]

_Technically `O(n!)` is "factorial" time, but let's lump them together for simplicity_

An algorithm runs in "Polynomial time" if its runtime does _not_ grow faster than `n^k`, where `k` is any constant (e.g. `n^2`, `n^3`, etc) and `n` is the size of the input. Polynomial-time algorithms _can_ be useful if they're not too slow.

In comparison, exponential-time algorithms are almost always too slow to be practical. (However, sometimes you're _trying_ to force someone to be slow, like in the case of cryptography and security). Even when `n` is as low as `20`, `2^n` is already over a million!

| `n` | `n^2` | `2^n`   |
| --- | ----- | ------- |
| 2   | 4     | 4       |
| 3   | 9     | 8       |
| 4   | 16    | 16      |
| 5   | 25    | 32      |
| 6   | 36    | 64      |
| 7   | 49    | 128     |
| 8   | 64    | 256     |
| 9   | 81    | 512     |
| 10  | 100   | 1024    |
| 11  | 121   | 2048    |
| 12  | 144   | 4096    |
| 13  | 169   | 8192    |
| 14  | 196   | 16384   |
| 15  | 225   | 32768   |
| 16  | 256   | 65536   |
| 17  | 289   | 131072  |
| 18  | 324   | 262144  |
| 19  | 361   | 524288  |
| 20  | 400   | 1048576 |
# Polynomial Time = P

Back in the 1970s, some computer scientists wanted to come up with a good, descriptive name for the set of polynomial time algorithms. After much deliberation, they settled on the letter `P` ([naming things is hard](https://xkcd.com/910/)).

The hand-wavy takeaway is that:

- Problems that fall into class `P` are _practical_ to solve on computers.
- Problems that **don't** fall into `P` are hard, slow, and _impractical_.

# Reduction to P

Let's take an exponential time algorithm and fix it up so it can run in polynomial time!

The [Fibonacci sequence](https://www.mathsisfun.com/numbers/fibonacci-sequence.html) is a sequence of numbers where each number is the sum of the two numbers before it. Like this:

```
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ...
```

We want a function that, given an index in the sequence, returns the Fibonacci number at that index. For example:

- `fib(0)` -> 0
- `fib(1)` -> 1
- `fib(2)` -> 1
- `fib(3)` -> 2
- `fib(4)` -> 3
- `fib(5)` -> 5
- `fib(6)` -> 8
- `fib(7)` -> 13

Here are the implementation details to do it in polynomial time:

1. The input `n` represents the index of the desired Fibonacci number.
2. If `n` is less than or equal to 1, then return n.
3. Initialize three variables: `grandparent = 0`, `parent = 1`, and a placeholder `current` to store the new Fibonacci number at each step.
4. Write a loop that iterates `n - 1` times. (For example, if `n = 2`, one iteration occurs.)
5. Inside the loop:
    1. Set `current = parent + grandparent`
    2. Adjust the ancestor values (`parent` and `grandparent`) to maintain the sequence.
6. Once the loop completes, return `current`.

# Order K^N – Exponential

`O(K^N)` – where `K` represents a constant [branching factor](https://en.wikipedia.org/wiki/Branching_factor), e.g. `3^N` – is the first Big O class that we've dealt with that falls into the scary _exponential_ category of algorithms.

Algorithms that grow at an exponential rate become impossible to compute after so little scale-up that they're usually almost worthless in practicality.

## Letter Combinations of a Phone Number

LockedIn's advertising team wants to help influencers launch paid campaigns using vanity phone numbers (think `1-800-FLOWERS`).

In order for this to work, we need to be able to take a phone number and calculate all possible sequences of letters that it could represent. Then the ad team can give influencers numbers that make brand-friendly words.

![[Pasted image 20261121143557.png|267]]

Each digit can represent three or four different letters. For this reason, the number of letter sequences associated with a string of digits grows very quickly as the number of digits increases. The possibilities either triple (`3^N`) or quadruple (`4^N`) with each additional digit.

|Example number|Possible letter sequences|
|---|---|
|"6"|3 (m, n, o)|
|"67"|12 (mp, mq, mr...)|
|"678"|36 (mpt, mpu, mpv...)|
|"6789"|144 (mptw, mptx...)|
|"345-6789"|3,888|

A 7-digit phone number will produce between 2,187 (`3^7`) and 16,384 (`4^7`) letter sequences – though usually closer to the low end of that range.

It's a good thing phone numbers are short! If you had a 32-digit phone number, it could form **at least ~1.85 quadrillion** letter sequences (assuming `3^N`).

Unfortunately, if we want to check all the possible combinations from a given number, there's no real shortcut for us to take – we're stuck with an exponential-class algorithm.

## Reality Check

Let's return to the hypothetical 32-digit phone number, which could form ~1.85 quadrillion letter sequences at minimum – assuming the four-letter digits (7 and 9) never appear.

Even if we could process 1 million of those possible combinations per second, getting through all of them would take over **58 years**. And if we wanted to store all those strings, it would be **60+ petabytes** of data!

Though maybe storage will be cheap in the next century...

# Big O Categories Review

| Big-O           | Name           | Description                                                                                                                                                                                      |
| --------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **O(1)**        | constant       | **Best** The algorithm always takes the same amount of time, regardless of how much data there is. Example: Looking up an item in a list by index                                                |
| **O(log(n))**   | logarithmic    | **Great** Algorithms that remove a percentage of the total steps with each iteration. Very fast, even with large amounts of data. Example: Binary search                                         |
| **O(n)**        | linear         | **Good** 100 items, 100 units of work. 200 items, 200 units of work. This is usually the case for a single, non-nested loop. Example: unsorted array search.                                     |
| **O(n*log(n))** | "linearithmic" | **Okay** This is slightly worse than linear, but not too bad. Example: mergesort and other "fast" sorting algorithms.                                                                            |
| **O(n^2)**      | quadratic      | **Slow** The amount of work is the square of the input size. 10 inputs, 100 units of work. 100 Inputs, 10,000 units of work. Example: A nested for loop to find all the ordered pairs in a list. |
| **O(n^3)**      | cubic          | **Slower** If you have 100 items, this does 100^3 = 1,000,000 units of work. Example: A triple nested for loop to find all the ordered triples in a list.                                        |
| **O(2^n)**      | exponential    | **Horrible** We want to avoid this kind of algorithm at all costs. Adding one to the input _doubles_ the amount of steps. Example: Brute-force guessing results of a sequence of `n` coin flips. |
| **O(n!)**       | factorial      | **Even More Horrible** The algorithm becomes so slow so fast, that it is practically unusable. Example: Generating all the permutations of a list                                                |
![[Pasted image 20261121143659.png]]

# Introduction to Data Structures

Starting with this chapter, we're going to focus on how we can store and organize data in a way that allows for even _better_ algorithms.

Data structures are just organizational tools that allow for more advanced algorithms. Some examples:

- **Stacks**: Last in, first out.
- **Queues**: First in, first out.
- **Linked Lists**: A chain of nodes, efficient for inserts and deletes.
- **Binary Trees**: A tree where each node has up to two children.
- **Red Black Trees**: A self-balancing binary tree using colors.
- **Hashmaps**: A data structure that maps keys to values.
- **Tries**: A tree used for storing and searching words efficiently.
- **Graphs**: A collection of nodes connected by edges.

# What Are Data Structures?

> A data structure is a data organization, management, and storage format that enables _efficient_ access and modification. More precisely, a data structure is a collection of data values, the relationships among them, and the functions or operations that can be applied to the data.
> 
> -- [Wikipedia Definition](https://en.wikipedia.org/wiki/Data_structure)

In other words, a data structure:

- Stores data
- Organizes data so that it can easily be accessed and modified
- Contains algorithmic functions to expose the ability to read and modify the data

You're already familiar with some of Python's built-in, simple data structures:

**List**: An ordered collection of items

```python
animals = ["cat", "dog", "mouse"]
```

**Dictionary**: Collections of key/value pairs

```python
car = {"brand": "Ford", "model": "Mustang", "year": 1964}
```

# Lists

Okay, we know what lists _are_, but from a data structures and algorithms perspective, what are they _good for_? Let's break it down by operation:

- **Append**: Appending an element to the end of a list, e.g. `cars.append("ford")` is (on average) `O(1)`. We go directly to the end and add the element.
- **Index**: Accessing an element by index, e.g. `cars[2]` is `O(1)`. We go directly to the index and return the element.
- **Delete**: Removing an element from the middle of a list, e.g. `cars.pop(2)` is `O(n)`. We have to shift all the elements after the deleted element down one index.
- **Search**: Searching for an element in a list, e.g. `cars.index("ford")` is `O(n)`. We have to iterate over the list until we find the element.

In other words, lists start to struggle in two primary areas:

1. When you need to frequently delete elements from the middle of the list
2. When you need to frequently search for specific elements in the entire list

# Stacks

A [stack](https://en.wikipedia.org/wiki/Stack_\(abstract_data_type\)) is a data structure that stores ordered items. It's _like_ a list, but its design is more restrictive. It only allows items to be added or removed from the top of the stack:

It's called a "stack" because it behaves just like a stack of physical items. Imagine a stack of plates: it's easy to take an item off the _top_ of the stack, but you can't really get to the items in the middle or at the bottom without removing the items on top first. You'll often hear a stack referred to as a `LIFO` (last in, first out) data structure.

> [!QUOTE] Whoever decided to take this simple concept and slap a nasty acronym on it should be forced to program in [Prolog](https://en.wikipedia.org/wiki/Prolog) for the rest of their days.

# Stack Speed

You might be wondering, "why would I use a stack instead of a list?" or "Isn't this just a list with fewer features?"

And you'd be right! A stack _is_ a list with fewer features, but that's the point. By restricting the ways we can interact with the data, we guarantee that certain operations are _blazingly fast_. Here are all the operations a typical stack supports, along with their Big O time complexity:

|Operation|Big O|Description|
|---|---|---|
|push|O(1)|Add an item to the top of the stack|
|pop|O(1)|Remove and return the top item from the stack|
|peek|O(1)|Return the top item from the stack without modifying the stack|
|size|O(1)|Return the number of items in the stack|

It's _all_ `O(1)`! That means no matter how many items are in the stack, these operations will always take the same amount of time. Stacks are _really fast_ and are usually the best choice when the behavior of a stack is all you need.

# Stack Review

- All supported operations are `O(1)` by themselves. However, some tasks, like getting to an item at the bottom of the stack have a higher time complexity because they require multiple `pop` operations.
- Stack operations are limited: no searching, no sorting, no random access
- Stacks, like all [abstract data types](https://en.wikipedia.org/wiki/Abstract_data_type), can store items of any type. What makes it a stack is the behavior of the operations, not the type of data it stores.
- Stacks are often used in the real world for:
    - Function call management
    - Undo/redo functionality
    - Expression evaluation
    - Browser history

# Using a Stack

LockedIn supports a basic scripting language. It allows technically savvy HR managers to write scripts that can automate repetitive tasks on the platform. The language makes use of parentheses to group operations together, and we need to be able to check if the parentheses in a script are balanced.

## Balanced Parentheses

Parentheses are balanced when each parenthesis has a corresponding parenthesis, and the pairs of parentheses are properly nested. For example:

- `()`
- `()()`
- `((()))`
- `(()(()))`

## Unbalanced Parentheses

- `(`
- `())`
- `(()()`
- `(()))`
- `)(`

As you scan the string, consider what each item on the stack should represent.

# What Is a Queue?

A [queue](https://en.wikipedia.org/wiki/Queue_\(abstract_data_type\)) stores ordered items... again, _kind of like_ a list, but again, like a stack, its design is more **restrictive**. A queue only allows items to be _added to the tail_ of the queue and _removed from the head_ of the queue.

![[Pasted image 20261121144105.png|555]]

It's called a "queue" because it behaves like a queue of people waiting in line to order coffee.

> [!QUOTE] In the Lord's tongue (American English) we say "I'm waiting in line", but in the UK they say "I'm waiting in a queue". Alan Turing was British, so, we just gotta let them have this one.

The first person to get in line is also the first person to be served (get out of line). So, you'll often hear a queue referred to as a `FIFO` (first in, first out) data structure.

# Queue Class
![[Pasted image 20261121144143.png|478]]
# Queue Speed

So how fast are queue operations? Well, in an optimized queue, they'd be:

|Operation|Big O|Description|
|---|---|---|
|push|`O(1)`|Add an item to the back of the queue|
|pop|`O(1)`|Remove and return the front item from the queue|
|peek|`O(1)`|Return the front item from the queue without modifying the queue|
|size|`O(1)`|Return the number of items in the queue|

Just like a stack, _all_ operations are `O(1)`! No matter how many items are in the queue, these operations will always take the same amount of time. The reason to choose a queue over a stack is all about _ordering_. Queues should be used when you need to process items in _the order they were added_.

LIFO (stack) vs FIFO (queue).

## A Problem

Our current `Queue` class has a problem... take a look at the `push` method:

```python
def push(self, item: str) -> None:
    self.items.insert(0, item)
```

It's _not_ `O(1)`! The List's `insert` method has to shift all the other items in the list down to make room for the new item.
![[Pasted image 20261121144238.png|488]]

We'll solve this very solvable problem soon...

# Matchmaking Queue

In LockedIn, users that are founding companies can join a matchmaking queue to find potential co-founders for their projects. We'll use the `Queue` class we've built to manage the matchmaking process.

Notice the `search_and_remove` method on the `Queue` class (in `user_queue.py`). It _breaks the rules_ of a traditional queue data structure but will be useful in solving this real-world problem.

_It's okay to violate academic constraints as software engineers as long as we understand the trade-offs involved_.

# Linked Lists

Remember how the `push` method on our Queue is `O(n)` instead of `O(1)`?

```python
def push(self, item: str) -> None:
    # everything in self.items has to shift
    # up a position, which takes O(n) time
    self.items.insert(0, item)
```

_Let's fix that_.

To build a faster queue, we'll use a [Linked List](https://en.wikipedia.org/wiki/Linked_list) instead of a regular `List` (array) under the hood. A linked list is where elements are _not_ stored next to each other in memory, instead, each item _references_ the next in a chain.

![[Pasted image 20261121144315.png|616]]

## Nodes

Our nodes will be represented by a simple class with two fields:

- `val` - The raw string value that the node holds (e.g. 'Carla', 'James', etc)
- `next` - A reference to the next node in the list

# Linked List vs. List

A linked list is a collection of ordered items, so it's similar to a "normal" list (also called an "array" or "slice" in other languages).

![[Pasted image 20261121144459.png|583]]

Items in a "normal" list are stored next to each other in memory, and to get an item from a normal `List` we have to use a numbered index:

```python
car = cars[3]
```

You can think of the "index" as simply an offset from the start. The `cars` list in this example refers to the start of the list, and `3` is just the 4th item in that section of memory. With a normal list, all the data is stored in the same place in memory and the index is just a way to find the right spot.

In a linked list, _there are no indexes_! Each node contains two things: the data itself, and a _reference_ to the next node in the list. Iterating over a linked list requires starting at the head node and following the `next` references until you reach the end.

```python
current_car_node = head_car_node
while current_car_node is not None:
    print(current_car_node.val)
    current_car_node = current_car_node.next
```

Frankly, linked lists can be annoying to use and incur more overhead, **so why use a linked list at all**? It's because _sometimes_ linked lists are much faster to make updates to, _particularly when inserting or deleting items from the middle_.

In a normal list, if you insert an item in the middle, you have to shift _all_ the items after it down one spot, which takes `O(n)` time:

![[Pasted image 20261121144518.png|619]]

In a linked list, once you've traversed to a given node, insertion is `(O(1))` because you can simply update _two_ references:

![[Pasted image 20261121144531.png|607]]

# Generators

Our `LinkedList` is missing an easy way to loop over its nodes, but before we can build that, you should know about **generators**.

A generator is an object that produces a sequence of values _one at a time_, as they're needed.

## The `yield` Keyword

The [`yield` keyword](https://docs.python.org/3/reference/simple_stmts.html#grammar-token-python-grammar-yield_stmt) in Python returns a value, kind of like `return`. However, it's used to turn the function into a [generator function](https://docs.python.org/3/glossary.html#term-generator).

Calling a generator function creates a new generator object. When _that_ generator is run, it executes the code in the generator function until it hits a `yield` statement. Then the generator pauses and returns the `yield`ed value. The next time the generator runs, it _picks up where it left off_.

```python
def create_message_generator():
    yield "hi"
    yield "there"
    yield "friend"


gen = create_message_generator()
print(next(gen))  # hi
print(next(gen))  # there
print(next(gen))  # friend
```

Each call to `create_message_generator()` creates a new generator instance, and each generator keeps track of where it paused. To keep using the same generator and have it resume, assign it to a variable like `gen`. Then you can call `next()` on it repeatedly or loop over it.

## Yielding in a Loop

Hardcoding one `yield` per value gets old fast. Generators really shine when you `yield` inside a loop:

```python
def create_counter():
    count = 0
    while True:
        yield count
        count += 1


for count in create_counter():
    print(count)
    if count == 2:
        break
# 0
# 1
# 2
```

The `while True` may look scary, but it's safe here: the generator pauses at `yield` in every loop iteration, and it only advances when the caller asks for the next value.

Notice that a standard `for` loop automatically handles calling `next()` under the hood.

# Iterating

Even though iterating with linked lists kinda sucks compared to the simplicity of arrays (normal lists), we've got to do it. Although the _implementation_ is more complex and slow, we can still make it easy for users of our class by providing an [`__iter__`](https://docs.python.org/3/reference/datamodel.html#object.__iter__) method. If `__iter__` is a generator function, Python can use it to drive a `for` loop over our class.

## Assignment

The `LinkedList` class is a wrapper class that uses the `Node` class we already wrote.

1. **Complete the `__init__` method**. It should set the `head` field to `None`.

No other node points to the linked list's `head` (first) node, so the `LinkedList` class itself needs to keep track of it. We'll use the term `head` and `tail` like this:

`head node` -> `node` -> `node` -> `node` -> `tail node`

The direction of flow above might _feel_ opposite to what you're used to with a `Queue`, but it's really the same. Above I'm using arrows to show which nodes are pointing to which other nodes. In a future lesson when we implement a `Queue` using a `LinkedList`, we'll add elements to the `tail` and remove elements from the `head`.

2. **Complete the `__iter__` method**. It should be a generator function that `yield`s each node in the linked list, from the `head` to the `tail`.
    1. Create a reference to the `head` node (e.g. `node = self.head`)
    2. Use a `while` loop to iterate over the linked list until `node` is `None`
        1. Yield the current `node`
        2. Set `node` to the `next` node

> [!TIP] We need to change which node is the next to be _yielded_, but the `set_next` method of the `Node` class changes which is the next to be _pointed_ to – don't use it!

By [overriding](https://en.wikipedia.org/wiki/Method_overriding) the `__iter__` method, Python will allow us to use a `for` loop to iterate over the linked list:

```python
from node import Node

ll = LinkedList()
ll.head = Node("first")
ll.head.next = Node("second")
ll.head.next.next = Node("third")

for node in ll:
    print(node.val)
```

# Add to Tail

Time to allow our `LinkedList` to add new nodes to the end of the list. Kind of like a regular Python List's `.append` method.

![[Pasted image 20261121144807.png|572]]

# Add to Head

For added flexibility, let's allow users to add items to the _front_ of our linked list as well.

# Linked List Queue

To use our Linked List as a fast queue (`O(1)` pushes _and_ pops) we need our `add_to_tail` function to be `O(1)`. Currently, it iterates over the entire list before appending an item. We can fix this by _keeping track_ of the last item with a new data member: `tail`.

_Note: It's common in algorithms to make this kind of trade-off. By using a little extra memory (keeping track of `tail`), we can make our operations faster. Sometimes you might need to go the other way, and use more computation time to save memory._

# Remove from Head

We're one method away from having a fully functioning `O(1)` Queue! We just need a way to remove the first element from the linked list in _constant_ time. When we're finished, our `LinkedList` will fulfill the basic requirements of a Queue:

- `add_to_tail`: Constant time insert
    
- `remove_from_head`: Constant time pop
    

Let's rename the `LinkedList` class to `LLQueue` and remove the `add_to_head` functionality because Queues don't allow inserting into the wrong end.

_We've also flipped the arrows in the printed representation to reflect the change_.

# Trees

[Trees](https://en.wikipedia.org/wiki/Tree_\(abstract_data_type\)) are a widely used data structure that simulate a hierarchical... well... _tree_ structure. That said, they're typically drawn upside down - the "root" node is at the top, and the "leaves" are at the bottom.

![[Pasted image 20261121144905.png|331]]

Trees are kind of like linked lists in the sense that the root node simply holds references to its child nodes, which in turn hold references to their children, but Tree's nodes can have _multiple_ children instead of just one. A generic tree structure has the following rules:

- Each node has a value and _may_ have a list of "children"
- Children can only have a single "parent"

## Linked List

```
node -> node -> node
```

## Tree

_Drawn from left to right in this case:_

```
                    ┌── node
            ┌── node┘
    ┌── node┘
node┤
    │               ┌── node
    │       ┌── node┘
    │       │       ┌── node
    │       ├── node┘
    └── node┤
            └── node
```

# Binary Trees

Trees aren't particularly useful data structures unless they're _ordered_ in some way. One of the most common types of ordered tree is a [Binary Search Tree](https://en.wikipedia.org/wiki/Binary_search_tree) or `BST`.

A binary tree node has _at most_ 2 children. A `BST` adds a few more constraints:

1. The left child's value must be _less than_ its parent's value
2. The right child's value must be _greater than_ its parent's value
3. No two nodes in the `BST` can have the same value

By ordering the tree like this, we can traverse the tree to find the node we want much faster.

# Insert Nodes

The building blocks of a BST are _Nodes_. In our implementation, we will only use a single class, the `BSTNode` class. Any `BSTNode` is technically also a full Binary Search Tree, with itself as the root node (it's not aware of any potential parents). Most of the methods that traverse the tree will do so [recursively](https://en.wikipedia.org/wiki/Recursion)... have fun!

## Our LockedIn `BSTNode`

Throughout this chapter we'll be building a binary search tree to power LockedIn's custom database. LockedIn's management doesn't trust so called "open-source"... _so here we are_. One of the primary features of databases is the ability to look up records by a single key, and binary search trees are the most common way to implement these fast lookups.

Each node in our BST will represent a LockedIn user. A `BSTNode` has three properties:

- `value`: The value of the node, a `User` object in our case (see `user.py`). You'll notice that `User`s have a name and an ID. Comparison operators are already implemented for you on the class, so you should be able to compare `User` objects with `==`, `<`, and `>` directly. The ID is the value that we'll use to determine the order of the nodes in the tree.
- `left`: The left child of the node, another `BSTNode` or `None`
- `right`: The right child of the node, another `BSTNode` or `None`

# Insert Review

Inserting into a binary search tree (like most of its operations) is _very_ fast. Picture the algorithm that you just wrote in your head: _how many comparisons does it take to find the right spot for a new node_?

It only requires one comparison for each _level_ of the tree, making it `O(log(n))`! (At least in a balanced tree, we'll talk about this later).

Order `log(n)` is _very_ fast - it's practically as good as `O(1)` in most cases. If our tree has `1,000,000` nodes, we only need to make `20` comparisons to find the right spot for a new node. If our tree is 2x larger (`2,000,000` nodes), we only need to make _one more comparison per insert_, `21` total.

![[Pasted image 20261121145104.png|629]]

# Min and Max

Some of the simpler BST algorithms are the `get_min` and `get_max` methods.

- The `get_min` function loops through all the `left` child nodes and returns the value of the last one.
- The `get_max` function does the same for the `right` children.

# Delete

We also need a way to remove users from our BST if a user decides to delete their account.

## Assignment

**Implement the recursive [delete](https://en.wikipedia.org/wiki/Binary_search_tree#Deletion) method**. It takes a value as an input and deletes the node with that value _if it exists_. Each call `return`s the _new_ root of the tree (or subtree) after the deletion.

Notice that in the test suite the `delete` method is called like this:

```python
bst = bst.delete(character)
```

1. Check if the current node is empty (has no value). If it is, return `None`. This represents an empty tree or a leaf node where deletion has already occurred.
2. If the value to delete is less than the current node's value:
    1. If there's a left child, recursively delete the value from the left subtree and update the left child reference with the result.
    2. Return the current node.
3. If the value to delete is greater than the current node's value:
    1. If there's a right child, recursively delete the value from the right subtree and update the right child reference with the result.
    2. Return the current node.
4. If the value to delete equals the current node's value, we've found the node to delete:
    1. If there is no right child, return the left child. This bypasses the current node, effectively deleting it.
    2. If there is no left child, return the right child, accomplishing the same thing.
    3. If there are both left and right children:
        1. Start at the right child.
        2. Walk left until you find the smallest node in that right subtree. This is the next-largest value after the current node's value.
        3. Copy the next largest _value_ into the current node's _value_.
        4. Delete the successor value from the right subtree by calling delete on it, and save the returned node as the new right child.
        5. Return the current node.

# Deletion Review

The `delete` method is `O(log(n))` because, like most binary tree operations, we _don't_ have to search the entire tree. We only have to search _one path_ from the root to the leaf node we want to delete.

The depth of the tree on average is equal to `log base 2` of the number of nodes in the tree. For example:

|Nodes|Depth|
|---|---|
|1|0|
|2|1|
|4|2|
|8|3|
|16|4|
|32|5|
|64|6|
|128|7|
|256|8|
|512|9|
|1024|10|
|2048|11|
|4096|12|

**We only need to use ~10 steps to delete a node from a tree of ~1000 nodes**.

# Preorder Traversal

A "preorder" traversal is a way to visit all the nodes in a tree. It's called "preorder" because the current node is visited before its children. This tree:

![[Pasted image 20261121145631.png|354]]

Would be traversed in this order:

```
[5, 3, 2, 8, 7, 10, 9, 12]
```

### Preorder Traversal

Watch a recursive traversal visit each node and build the output list.

Sometimes it's useful (albeit a bit slow) to iterate over _all_ the nodes in the tree. In the case of LockedIn, we've been asked to build a way to create a backup of our database indexes - this traversal will allow us to save all the data in the tree to a file.

# Postorder Traversal

A "postorder" traversal also visits all the nodes in a tree. It's called "postorder" because the current node is visited _after_ its children. The following tree:

![[Pasted image 20261121145702.png|358]]

Would be visited in this order:

```
[2, 3, 7, 9, 12, 10, 8, 5]
```

### Postorder Traversal

Watch a recursive traversal visit each node and build the output list.

# Inorder Traversal

An "inorder" traversal is the most intuitive way to visit all the nodes in a tree. It's called "inorder" because the current node is visited _between_ its children. It results in an ordered list of the nodes in the tree. The following tree:

![[Pasted image 20261121145732.png|360]]

Would be visited in this order:

```
[2, 3, 5, 7, 8, 9, 10, 12]
```

### Inorder Traversal

Watch a recursive traversal visit each node and build the output list.

# Node Exists

On LockedIn, it's common for one user to navigate directly to another user's profile. We even creepily give the stalked user a notification that someone is looking at their profile.

To make this feature work, we need to be able to quickly check if a user exists in our tree.

# Height

Our DevOps team has been concerned with the hardware required to run the software using our BST. In an effort to diagnose the issue, they've asked us to write a method that returns the height of the tree. For example, this tree:

```
    > Elrond#3
> Elian#2
    > Astram#1
```

Has a height of `2` because the longest path from the root node to a leaf node is `2` nodes long.

# Unbalanced Trees

BSTs have a problem. While it's true that on average a `BST` has `O(log(n))` lookups, deletions, and insertions, that fundamental benefit can break down quickly.

If mostly sorted data, or even worse, _completely sorted_ data, is inserted into a binary tree, the tree will be much deeper than it is wide. As you know by now, the Big O complexity of the tree's operations depend entirely on the _depth_ of the tree.

## Unbalanced Tree

![[Pasted image 20261121145833.png|415]]

## Balanced Tree

![[Pasted image 20261121145847.png|414]]

Notice that both trees are valid BSTs, and both have the same number of nodes. The trouble is, in the unbalanced tree, there are more levels to traverse, bringing the Big O complexity closer to `O(n)` than `O(log(n))`.

# Red-Black Tree

A [red-black](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree) tree is a _kind_ of binary search tree that solves the "balancing" problem. It contains a bit of extra logic to ensure that as nodes are inserted and deleted, the tree remains relatively balanced.

## How It Works

Each node in an RB Tree stores an extra bit, called the "color": either red or black. The "color" ensures that the tree remains approximately balanced during insertions and deletions. When the tree is modified, the new tree is rearranged and repainted to restore the coloring properties that constrain how unbalanced the tree can become in the worst case.

![[Pasted image 20261121145915.png|469]]

> [!QUOTE] The "red" and "black" nomenclature is arbitrary - you could call them "red vs blue" trees (shout-out rooster teeth), or not even call it "color" at all. The important part is just that we now have two "types" of nodes and that will affect the algorithm for balancing it.

### List of Very Simple Rules

- Each node is either red or black.
- The root is black.
- All Nil leaf nodes are black.
- If a node is red, then both its children are black.
- All paths from a single node go through the same number of black nodes to reach any of its descendant Nil (black) nodes.

## Assignment

As it turns out, we've been inserting user records into our tree with incrementing numerical IDs (pre sorted data)! The app's user lookups are starting to get really slow. Let's start implementing a Red-Black tree to speed things up.

In a normal `BST`, the child nodes don't need to know about, or carry a reference to their parent. The same is not true for Red-Black trees.

The `RBNode` class is already implemented for you, as well as the `__init__` constructor method of the `RBTree` class. There's also a data member, `self.nil` created for you in the constructor. `self.nil` contains the value we'll use to designate all the `nil` (empty) leaf nodes, which are used for rebalancing purposes but contain no "actual" value.

**Complete the `insert` method**. It should take a value as input and add the value as a new node in the tree if the value doesn't already exist.

1. Create the `new_node`:
    1. Create a new `RBNode` from the given input value
    2. The `new_node` shouldn't have a parent yet
    3. The `new_node`'s left and right children should be `nil`
    4. The `new_node` is red. (`new_node.red = True`)
2. Find the parent of the `new_node` if there will be one:
    1. Initialize a `parent` variable to `None`
    2. Initialize a `current` variable to the root node of the tree
    3. While `current` isn't a nil node:
        1. Set `parent` to the `current`
        2. If the `new_node`'s value is less than the `current` node's, set `current` to its own left child. If `new_node`'s value is greater, set `current` to its own right child. If the values are equal, just `return` because this value is a duplicate.
    4. If you followed the steps correctly, `parent` will be a reference to the node that will become the parent of the `new_node`
3. Insert the `new_node` by setting the parent's child:
    1. Set the `new_node`'s parent to the parent we just found
    2. If the parent is `None`, we are dealing with a new root, so set the tree's `root` data member to the `new_node`
    3. Otherwise, compare the values of the parent and `new_node` and set the parent's `left` or `right` child based on the results

We're done for now! We've _really_ just made another (more complicated) regular binary tree, seeing as it's not a fully-fledged red-black tree yet... but these upgrades will allow us to implement the rest of the logic in the next few lessons.

So far we've added:

- a `parent` pointer from child to parent (so children know who their parents are)
- the mechanisms for coloring the nodes, but have defaulted them all to `red` for now

# Rules

In addition to all the rules of a Binary Search Tree, a red-black tree must follow some additional ones:

1. Each node is either red or black
2. The root is black. This rule is sometimes omitted. Since the root can always be changed from red to black, but not necessarily vice versa, this rule has little effect on analysis.
3. All `Nil` leaf nodes are black.
4. If a node is red, then both its children are black.
5. All paths from a single node go through the same number of black nodes to reach any of its descendant `NIL` nodes.

## Perfectly Balanced?

The re-balancing of a red-black tree does _not_ result in a perfectly balanced tree. It only limits how unbalanced a tree may become. However, its insertion and deletion operations, along with the tree rearrangement and recoloring, are always performed in `O(log(n))` time.

![[Pasted image 20261121150024.png|477]]

# Rotation

"Rotations" are what actually _keep a red-black tree balanced_. Every time one branch of the tree starts to get too long, we will "rotate" those branches to keep the tree shallow. A shallow tree is a healthy (fast) tree!

- A properly-ordered tree pre-rotation remains a properly-ordered tree post-rotation
- Rotations are `O(1)` operations
- When rotating left:
    - The "pivot" node's initial parent becomes its left child
    - The "pivot" node's old left child becomes its initial parent's new right child

Here's the pointer-update order for a left rotation:

![[Pasted image 20261121150043.png|486]]

## Assignment

Now that we can add users to our new Red Black Tree, we need to add the rotation functionality that will keep it balanced and running fast!

> [!TIP] Use the exact same variables as specified in the instructions. For example, `pivot_parent` and `pivot.parent` are **not** interchangeable as they hold state that changes throughout the algorithm's steps.

1. **Complete the `rotate_left` method**. It takes a single node, `pivot_parent`, as input and rotates the tree with its pivot node – which in this case is its right child.
    1. If `pivot_parent` is `nil` or `pivot_parent`'s right child is `nil`, return. Nothing to do here.
    2. Let `pivot` be `pivot_parent`'s right child.
    3. Set `pivot_parent`'s right child to be `pivot`'s left child.
    4. If `pivot`'s left child isn't a `nil` leaf node, set `pivot`'s left child's parent to `pivot_parent`.
    5. Set `pivot`'s parent to `pivot_parent`'s parent.
    6. If `pivot_parent.parent` is `None`, set the root to `pivot`.
        1. Otherwise, if `pivot_parent` is its parent's left child, set `pivot_parent`'s parent's left child to `pivot`.
        2. Otherwise, if `pivot_parent` is its parent's right child, set `pivot_parent`'s parent's right child to `pivot`.
    7. Set `pivot`'s left child to be `pivot_parent`.
    8. Set `pivot_parent`'s parent to be `pivot`.
2. **Complete the `rotate_right` method** with all the directionality inverted.

# Fix Insert

Rotations are only useful if we can _use_ them. When new nodes are inserted into the tree, they can break the red-black properties. We'll fix that by rotating the tree as new nodes are inserted, ensuring the tree remains balanced.

When we're done here, we will have a fully functional (albeit insert-only) red-black tree. As you can see if you look at the bottom of the test suite, we'll be inserting numbers into our tree _in order_. A normal binary tree would break down into a single unruly branch:

```
                  > 7
               > 6
            > 5
         > 4
      > 3
   > 2
> 1
```

But our red-black tree will remain balanced:

```
      > 7
   > 6
      > 5
> 4
      > 3
   > 2
      > 1
```

## Assignment

In our implementation, we'll perform a "normal" insert, and then call a `fix_insert` method that will recolor and rotate the tree as necessary. This will ensure that the red-black properties are maintained.

1. Complete the `insert` method to call our balancing method after inserting a new node.
2. Complete the `fix_insert` method that maintains red-black tree properties, starting with the newly inserted node as the current node:
    1. While the current node is not the root and has a red parent:
        1. Identify the parent and grandparent nodes of the current node
        2. If the parent is a right child of the grandparent:
            1. Identify the uncle node (the grandparent's left child)
            2. If the uncle is red:
                - Recolor the uncle and parent to black
                - Recolor the grandparent to red
                - Move up the tree by making the current node the grandparent
            3. Otherwise, if the uncle is black:
                - If the current node is the left child of the parent:
                    - Move up the tree by making the current node the parent
                    - Call `rotate_right` with the current node as the `pivot_parent`
                    - Set the parent to be the current node's parent
                - Recolor the parent to black
                - Recolor the grandparent to red
                - Call `rotate_left` with the grandparent as the `pivot_parent`
        3. Otherwise, if the parent is a left child of the grandparent:
            1. Identify the uncle node (the grandparent's right child)
            2. If the uncle is red:
                - Recolor the uncle and parent to black
                - Recolor the grandparent to red
                - Move up the tree by making the current node the grandparent
            3. Otherwise, if the uncle is black:
                - If the current node is the right child of the parent:
                    - Move up the tree by making the current node the parent
                    - Call `rotate_left` with the current node as the `pivot_parent`
                    - Set the parent to be the current node's parent
                - Recolor the parent to black
                - Recolor the grandparent to red
                - Call `rotate_right` with the grandparent as the `pivot_parent`
    2. Recolor the root to black

![[Pasted image 20261121150217.png|331]]
## Red-Black Tree Rules

1. Each node is either red or black
2. The root is black. This rule is sometimes omitted. Since the root can always be changed from red to black, but not necessarily vice versa, this rule has little effect on analysis.
3. All `Nil` leaf nodes are black.
4. If a node is red, then both its children are black.
5. All paths from a single node go through the same number of black nodes in order to reach any of its descendant `NIL` nodes.

# Hashmaps

A [hash map](https://en.wikipedia.org/wiki/Hash_table) or "hash table" is a data structure that maps keys to values:

```
"bob" -> "ross"
"pablo" -> "picasso"
"leonardo" -> "davinci"
```

The lookup, insertion, and deletion operations of a hashmap have an average computational cost of `O(1)`. Assuming you know the key, nothing beats a hashmap! A Python dictionary is an example of a hashmap. See, you already know what a hashmap is!

## Under the Hood

While hashmaps are simple to use - you're already proficient with them if you know how to use a Python dictionary - the _implementation_ is a bit trickier.

Hashmaps are built on top of arrays (or in the case of ours, a Python list). They use a [hash function](https://www.boot.dev/blog/computer-science/how-sha-2-works-step-by-step-sha-256) to convert a "hashable" key into an index in the array. From a high-level, all that matters to us is that the hash function:

1. Takes a key and returns an integer.
2. Always returns the same integer for the same key.
3. Always returns a valid index in the array (e.g. not negative, and not greater than the array size)

![[Pasted image 20261121150245.png|571]]

Ideally the hash function hashes each key to a _unique_ index, but most hash table designs employ an _imperfect_ hash function, which might cause hash [collisions](https://en.wikipedia.org/wiki/Hash_collision) where the hash function generates the same index for more than one key. An example of a collision in the above example would be "bob" and "leonardo" both hashing to index 3. Ideally "leonardo" would hash to some other index, like 2.

Such collisions are typically accommodated for, and are _not_ a problem in practice.

# Hash Function

Let's build a toy hash map in Python. In the real world, you would almost always use the built-in [Python dictionary](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) if you need a hash map. However, just using a dictionary doesn't teach us about what's going on under the hood!

## Assignment

As it turns out, the binary search tree was overkill for profile lookups on the LockedIn website. We don't need any of the fancy ordered traversals or range queries after all - and because LockedIn is such a business failure (our CEO's words, not mine) we can store every user in _memory_, no need to save them to the hard drive.

Let's build a hashmap! We'll use the strings (usernames) as keys, and map them to user objects.

Complete the `HashMap`'s `key_to_index` method. It should:

1. Take a key (string) as input
2. Calculate the sum of the Unicode values of all the characters in the string using Python's [ord](https://docs.python.org/3/library/functions.html#ord) function
3. Mod (`%`) the sum by the length of the hashmap (which is built on top of a list) to get an index which should be an `int`
4. Return the index

# Insert

Now that we have some building blocks for our hashmap, we need a way to start inserting values.

## Assignment

**Complete the `insert` method**. It accepts a string key and an associated value (in this case, LockedIn user records).

1. Convert the incoming key to the appropriate storage index using your existing hash function
2. Create a key-value pair as a tuple
3. Store the tuple at the calculated index in the underlying array

The resulting structure should look something like this, with key-value pairs at some positions and empty slots at others:

```
[
    (key, val),
    None,
    None,
    (key, val),
    None,
    ...
]
```

Indexes with an entry will contain a tuple, and empty indexes will contain the `None` value.

# Get

Now that we can insert our users and their records into our hashmap, we need a way to retrieve that information when requested!

## Assignment

Complete the `get` method. It takes a `key` (a `string`) and returns the value stored at that location (not the whole key/value tuple).

Use the `key_to_index` method to find the correct index to look up in the `self.hashmap` datastore, and if a value doesn't exist at that index, raise the following [Exception](https://docs.python.org/3/tutorial/errors.html#raising-exceptions) to indicate no key was found.

```python
raise Exception("sorry, key not found")
```

> [!INFO] Due to our simple implementation, some of the keys that are inserted into the hashmap will have colliding values, which may lead to strange results - that's okay!

# Hash Map Review

Hashmaps are _awesome_. They are simple to use and have an average computational cost of `O(1)` for lookup, insertion, and deletion operations.

![[Pasted image 20261121150357.png|410]]

n Python, that means dictionaries. In Go, it means maps. In JavaScript, it means object literals. The point is, if you need an in-memory key-value store, hashmaps are awesome, and every language tends to have a built-in implementation.

## Properties of a _Good_ Hash Map

- **Fast Lookups**: Hashmaps have an average time complexity of `O(1)` for lookups, insertions, and deletions.
- **Unordered**: Hashmaps (typically) do not guarantee any particular order of keys.
- **No Ranging**: While hashmaps are great for lookups, they don't provide the ability to look into a _range_ of keys (e.g. the largest ten keys). That's one reason production databases like Postgres use B-trees for indexing.
- **Collision Resistant**: Hashmaps are built on top of arrays and use a hash function to convert a key into an index. Production-ready implementations (like Python dictionaries) handle hash collisions and make them a non-issue in practice.
- **Hashable Keys**: Keys must be hashable. This means they must be immutable and have a consistent hash value. For example, in Python, a tuple can be a key, but a list cannot.
- **Efficient Resizing**: When a hashmap's capacity is exceeded, it dynamically resizes (usually by doubling in size) and rehashes the elements. A good hashmap manages this resizing efficiently, minimizing performance hits.
- **Uniform Distribution**: A good hash function ensures keys are distributed evenly across the hashmap's underlying array, minimizing the number of collisions and optimizing lookup speed.

## Our Toy Hashmap

Our toy hashmap:

```python
def key_to_index(self, key: str) -> int:
    sum = 0
    for c in key:
        sum += ord(c)
    return sum % len(self.hashmap)
```

Has a few big problems, but at least it's valuable for understanding the concepts. Some of its big problems are:

- It doesn't resize when it gets too full, and doesn't handle collisions
- Its hash function is simplistic and doesn't distribute keys evenly

# Resizing

Our current hashmap has a lot of collisions because we're using a fixed-size underlying list.

To reduce the chances of a collision, we can increase the number of slots in our hashmap. This is called resizing. This will not eliminate all possible collisions, but it will help reduce the chance of one happening.

When resizing, we create a new hashmap with more slots. Then, we re-insert all the key-value pairs from the old hashmap into the new hashmap.

# Linear Probing

In the previous lessons, we've built a basic hash map that can add and retrieve key-value pairs. However, our current implementation does not handle collisions well. In the context of LockedIn, we want to make sure that user information can _never_ be lost or overwritten.

Collisions happen when two different keys have the same index after applying the `key_to_index` function. To handle collisions, we can use a technique called [linear probing](https://en.wikipedia.org/wiki/Linear_probing).

Linear probing works by finding the next available slot after the collision index and placing the new key*value pair there.

## Assignment

Complete the `insert` and `get` methods.

### Insert

1. Compute the `index` for the key in the hashmap with `self.key_to_index(key)`. Create an `original_index` variable and assign `index` to it.
2. Initialize a boolean variable `first_iteration` to `True`.
3. Begin a `while` loop that continues as long as the hashmap's slot at `index` is occupied (`not None`) and its key doesn't match the key being inserted.
    - If this is _not_ the first iteration and the current `index` equals `original_index`, raise an exception `"hashmap is full"`. This means we've traversed the entire hashmap without finding an empty slot.
    - Increment `index` by 1 and wrap it around to the start of the hashmap if necessary (using modulo operation with hashmap's length).
    - Set `first_iteration` to `False` after the first iteration.
4. Insert the key-value pair at the found index: `self.hashmap[index] = (key, value)`.
    

### Get

1. Compute the index for the key in the hashmap with `self.key_to_index(key)`. Create an `original_index` variable and assign `index` to it.
2. Initialize a boolean variable `first_iteration` to `True`.
3. Begin a `while` loop that continues as long as the hashmap's slot at `index` is occupied (`not None`).
    - If the key at the current index matches the key being searched, return the value from the key-value pair in the hashmap at the current index.
    - If this is _not_ the first iteration and the current `index` equals `original_index`, raise an exception `"sorry, key not found"`. This means we've traversed the entire hashmap without finding the key.
    - If the key does not match, increment `index` by 1 and wrap it around to the start of the hashmap if necessary (using modulo operation with hashmap's length).
    - Set `first_iteration` to `False` after the first iteration.
4. If the `while` loop completes without finding a match, raise an exception `"sorry, key not found"`.

# Tries

[Tries](https://en.wikipedia.org/wiki/Trie) are one of my favorite data structures, I've used them often in the past for [natural language processing](https://en.wikipedia.org/wiki/Natural_language_processing) tasks. In Python, a trie is easily implemented as a nested tree of dictionaries where each key is a character that maps to the next character in a word. For example, the words:

- he
- hello
- help
- hi

Would be represented as:

```python
{
    "h": {
        "e": {"*": True, "l": {"l": {"o": {"*": True}}, "p": {"*": True}}},
        "i": {"*": True},
    }
}
```

_The `*` character (paired with `True` instead of a dictionary) is used to indicate the end of a word_.

A trie is also often referred to as a "prefix tree" because it can be used to efficiently find all of the words that start with a given prefix.

Try building the example trie:

### Trie Builder

Build a trie one character at a time from shared word prefixes.

# Exists

In a trie, "hello", "help" and "hi" would be represented as:

```python
{"h": {"e": {"l": {"l": {"o": {"*": True}}, "p": {"*": True}}}, "i": {"*": True}}}
```

# Prefix Matching

Tries tend to be most useful for prefix matching. For example, if you wanted to find all the words in a dictionary that start with a given prefix, a trie works great! Autocomplete, keyword search, and spellcheck are all good examples of where a trie can be useful.

Remember, a hash table is only good for _exact_ matches, whereas a trie allows you to look up _all of the words_ that match a given _prefix_. For example, given this trie:

```python
{
    "h": {
        "e": {"l": {"l": {"o": {"*": True}}, "p": {"*": True}}},
        "a": {"r": {"d": {"*": True}}},
    }
}
```

We could quickly find all the words that start with "hel" and get:

- hello
- help

# Words With Prefix

In a trie, "hello", "help" and "hi" would be represented as:

```python
{"h": {"e": {"l": {"l": {"o": {"*": True}}, "p": {"*": True}}}, "i": {"*": True}}}
```

# Find Matches

Tries are _super_ efficient when it comes to finding substrings in a large document of text. For LockedIn, we want to be able to find all of the instances of bad words in chat messages and filter them out.

If we just split on whitespace and matched against a dictionary, we would miss substrings. For example, if we had the word "darn" in our dictionary, we would allow the word "darnit" to slip through undetected. That's why we'll use a trie.

## Assignment

**Complete the `find_matches` method**. It takes an entire `document` string as input and returns a `set()` of all the words from the trie that occur in the `document`.

1. Create a new `set()` to store the matches.
2. Loop over all the _indexes_ of the characters in the document (this value marks the start of the substring).
    1. Keep track of your current level in the trie (a dictionary) starting at the root.
    2. Use _another_ nested loop to iterate over all the indexes of characters in the document, but start at the _current index_ of the outer loop. (this value marks the potential end of the substring)
        1. If the inner character is not in the current level, `break` out of the inner loop, there are no matches here.
        2. Otherwise, move to the next level in the trie (based on the inner character).
        3. If the inner character's level contains the end symbol, add the substring to the matches set. You can calculate the full substring by [slicing](https://python-reference.readthedocs.io/en/latest/docs/brackets/slicing.html#example-1) the document using the indexes of the outer and inner loops.
3. Return the set of matches.

# Find Matches Review

Let's review the code we just wrote:

```python
class Trie:
    def find_matches(self, document: str) -> set[str]:
        matches = set()
        for i in range(len(document)):
            level = self.root
            for j in range(i, len(document)):
                ch = document[j]
                if ch not in level:
                    break
                level = level[ch]
                if self.end_symbol in level:
                    matches.add(document[i : j + 1])
        return matches
```

# Longest Common Prefix

Let's use our Trie to find the longest common prefix of a list of words. This feature can be used in LockedIn to display suggestions when users are searching for their connections.

## Assignment

Complete the `longest_common_prefix` method. It returns the longest common prefix among the words in the trie. If the trie is empty, return an empty string.

1. Initialize a variable `current` that references the root of the trie
2. Initialize a variable `prefix` to an empty string
3. Enter a forever `while` loop:
    1. Create an empty `children` list.
    2. Iterate over the keys of `current`. Append each key that isn't the `end_symbol` to `children`.
    3. If the `end_symbol` is in `current`, or there isn't exactly one child, `break` the loop.
    4. Otherwise, append the single child character to the `prefix` string and update `current` to point to that child's dictionary.
4. Return the `prefix` string.

## Tips

Here's the syntax for an _intentional_ infinite loop. Always remember to include an exit condition so it doesn't actually continue forever.

```python
while True:
    if exit_condition == True:
        break
```

# Advanced Find Matches

Now that we've built the Trie class, we want to provide an advanced word filter for LockedIn to catch variations of bad words efficiently. For example, if the bad word is 'darn', we want to _also_ filter variations like 'd@rn', 'd4rn', or 'd@rn1t'.

## Assignment

Complete the `advanced_find_matches` method. It takes an entire document and a dictionary of character variations as input, and should return a `set()` of all the words in the trie that exist in the document as continuous substrings, even if the word had a variation character instead of the original.

For example, if:

- The document contains "d@rn"
- The variations dictionary contains `{'@': 'a'}`
- "darn" is in the trie

...then "d@rn" should be returned as a match.

## Tip

The `advanced_find_matches` method should be _very_ similar to `find_matches`. Before checking if a character is in the trie, check if that character has a substitution defined in the `variations` dictionary. If it does, use the substitution character instead of the original.

# Graphs

A [graph](https://en.wikipedia.org/wiki/Graph_%28discrete_mathematics%29) is a set of vertices and the edges that connect those vertices. _All trees are graphs, but not all graphs are trees._

For now, we'll use a matrix to represent the edges in a graph that connect each pair of vertices. Build and edit the graph, then switch to the matrix view. Notice how each undirected edge appears twice, mirrored across the diagonal.

In Python, we can use a list of lists to represent this matrix:

```python
[
    [False, True, False, False, True],
    [True, False, True, True, True],
    [False, True, False, True, False],
    [False, True, True, False, True],
    [True, True, False, True, False],
]
```

In any `True` cell the corresponding vertices are connected by an edge.

## Assignment

LockedIn, like all social networks, has a social graph: each user is a [vertex](https://en.wikipedia.org/wiki/Vertex_\(graph_theory\)), and each "friendship" (or in corpo-speak "connection") is an edge. We want to represent this graph as a matrix. Our users each have a unique ID, which is an integer that we'll use for their vertex number.

1. Complete the `__init__` method.
    - Create a new data member called `graph`, it should be an empty list.
    - Fill the graph with `n` lists, where `n` is the number of vertices in the graph.
    - Each of these lists should contain `n` `False` values.
2. Complete the `add_edge` method.
    - It takes two vertices as inputs: `u` and `v`.
    - It adds an edge to the graph by setting the corresponding cells to `True`.
    - There are _two_ cells in the matrix _for each pair of vertices_. For example, `(2, 3)` corresponds to these cells:

|     | 0   | 1   | 2    | 3    | 4   |
| --- | --- | --- | ---- | ---- | --- |
| 0   |     |     |      |      |     |
| 1   |     |     |      |      |     |
| 2   |     |     |      | True |     |
| 3   |     |     | True |      |     |
| 4   |     |     |      |      |     |
# Graph Review
![[Pasted image 20261121150836.png|362]]

When an algorithm traverses a graph, it typically moves across the _edges_.

## Common Use Cases

|Use Case|Vertex|Edge|
|---|---|---|
|Social Networks|User|Connection|
|Road Maps|Location|Road|
|Networks|Computer|Cable|
|Game Dev|Tile|Path|
|AI Decision|State|Action|

## Properties

- Graphs can have any number of vertices.
- Unlike trees, graphs don't need a _root_ (a single top vertex that every other vertex descends from).
- An undirected graph can have up to `n(n - 1)/2` edges for `n` vertices.
- Vertices can exist without edges but may be disconnected (and thus kinda useless)
- Typically graphs (with the exception of multigraphs) can only have a single edge between two vertices
- Weighted graphs assign values (costs) to edges (we'll cover this in a future course)

# Adjacency List

In the first assignment, we created a graph using an adjacency _matrix_:

|     | 0     | 1     | 2     | 3     | 4     |
| --- | ----- | ----- | ----- | ----- | ----- |
| 0   | False | True  | False | False | True  |
| 1   | True  | False | True  | True  | True  |
| 2   | False | True  | False | True  | False |
| 3   | False | True  | True  | False | True  |
| 4   | True  | True  | False | True  | False |

Through the rest of this course, we'll primarily be using an adjacency _list_ instead. An [adjacency list](https://en.wikipedia.org/wiki/Adjacency_list) stores a list of vertices for each vertex that indicates where the connections are:

|     |               |     |     |     |     |
| --- | ------------- | --- | --- | --- | --- |
| 0   | connects with | 1   | 4   |     |     |
| 1   | connects with | 0   | 2   | 3   | 4   |
| 2   | connects with | 1   | 3   |     |     |
| 3   | connects with | 1   | 2   | 4   |     |
| 4   | connects with | 0   | 1   | 3   |     |
# Adjacent Nodes

Now that we have a way to add edges to a graph, it will be useful to have a helper function to get quick access to the [nodes](https://en.wikipedia.org/wiki/Vertex_\(graph_theory\)) (aka vertices) that are adjacent to a _given_ node.

## Assignment

**Complete the `adjacent_nodes(self, node)` method**. It takes a node (an integer) as input and returns a set of all the adjacent nodes. For example:

```python
graph = Graph()
graph.add_edge(0, 1)
graph.add_edge(0, 2)
graph.add_edge(1, 3)
graph.add_edge(2, 3)

adjacent_nodes = graph.adjacent_nodes(1)
# {0, 3}
```
# Breadth First Search (BFS)

Breadth-first search (BFS) is an algorithm for traversing or searching tree or graph data structures. It starts at a root (some arbitrary node on a graph), and explores all of the neighbor nodes _at the present depth_ before going on to the nodes at the next level.

## Stable Sorting

Non-integer sets are _not_ "stable" in Python - the order of elements in a set is not guaranteed to be the same each time you iterate over it.

While testing, we want our algorithm to search the _same way every time_ to make debugging easier. Python offers a [sorted()](https://docs.python.org/3/howto/sorting.html) function we can call on our `set()` that will return a sorted iterable.

```python
sorted_items = sorted(unsorted_set)
```

# Complete Graph

A _complete_ graph is a graph where _every_ pair of vertices is connected by an edge.

![[Pasted image 20261121151032.png|368]]

| Vertices | Edges |
| -------- | ----- |
| 2        | 1     |
| 3        | 3     |
| 4        | 6     |
| 5        | 10    |
| ...      | ...   |

The formula for the number of edges in a complete graph is `n(n - 1)/2`, where `n` is the number of vertices.

# Depth First Search (DFS)

Depth-first search (DFS) is just another algorithm to traverse a graph - kind of like breadth first search. It starts at a root node (some arbitrary node on the graph) and explores as far as possible along each branch before backtracking and starting down the next branch.

![[Pasted image 20261121151051.png|372]]

> [!WARNING] The provided image depicting Depth First Search (DFS) is illustrative and not directly related to the specific code assignment in this lesson.

# DFS vs. BFS
![[Depth-First-Search.gif|261]]

So, should you use DFS or BFS when traversing a graph? Well, it depends. Let's look at some rules of thumb we can use to help make the decision.

## Is the Solution Close to the Root?

If you have a good reason to believe the vertex you're looking for is close to the root (where you plan to start searching) then BFS should be faster.

## Does the Graph Have Wide Levels?

Imagine a tree-like graph with `10` vertices on the first level. Each of those ten vertices point to _another_ ten vertices. The number of vertices at each level would be:

```
level 0: 1
level 1: 10
level 2: 100
level 3: 1000
level 4: 10000
```

Because BFS stores each horizontal level in memory at the same time, you might run out of memory. DFS would likely be more memory efficient.

## Is the Search Space Infinite?

In some searches, the graph has infinite size. For example, imagine a simulation of a game of chess.

The first level of the graph represents all the possible current moves, the next level all the possible 2nd moves, and this goes on forever, especially when you consider that there are possible loops within the game (moving a queen back and forth).

In these cases, true DFS is practically impossible, you would either be forced to:

- Use BFS
- Use another algorithm
- Put a limit on how far your DFS algorithm can search before returning

# NP

[Nondeterministic polynomial time](https://en.wikipedia.org/wiki/NP_\(complexity\)), `NP`, is the set of problems whose solutions can be _verified_ in [polynomial time](https://en.wikipedia.org/wiki/Time_complexity#Polynomial_time), but not necessarily _solved_ in polynomial time.

## P Is in NP

Because all problems that can be _solved_ in polynomial time can also be _verified_ in polynomial time, all the problems in `P` are also in `NP`.
![[Pasted image 20261121151329.png|299]]

## The Oracle

A good way of thinking about problems in `NP` is to imagine that we have a magic oracle that gives us potential solutions to problems. Here would be our process for finding if a problem is in `NP`:

- Present the problem to the magic oracle
- The magic oracle gives us a potential solution
- We verify in polynomial time that the solution is correct

If we can do the verification in polynomial time, the problem is in `NP`, otherwise, it isn't.

# Traveling Salesman Problem

A famous example of a problem in `NP` is the [Traveling Salesman Problem](https://en.wikipedia.org/wiki/Travelling_salesman_problem), also known as `TSP`.

The version of the problem that we will solve can be stated:

> Given a list of cities, the distances between each pair of cities, and a total distance, is there a path through all the cities that is less than the distance given?

![[Pasted image 20261121151355.png|459]]

For example, with the above graph, the problem could be, "Is there a way to travel through A, B, C, and D in less than a distance of `67`?" The answer would be "yes" by way of `A -> B -> D -> C`

## Assignment

Our influencers need to travel to conferences to shill their sponsor's products! Since none of them trust Google Maps, they want to put in their proposed route to LockedIn, and we will tell them if their route is short enough to be worth their time (can you say [feature creep](https://en.wikipedia.org/wiki/Feature_creep)?).

Complete the `tsp` function by performing a brute-force search using the provided algorithm. The brute-force search will, unfortunately, take factorial time, `O(n!)`, because you will need to try all possible paths and keep track of the shortest.

The provided `permutations()` will give you all the possible permutations of a list. For example, `permutations([0,1,2])` returns:

```json
[
  [0, 1, 2],
  [0, 2, 1],
  [1, 0, 2],
  [1, 2, 0],
  [2, 0, 1],
  [2, 1, 0]
]
```

### Pseudocode

**Inputs**:

- `cities`: A list of numbers starting from `0` that each represent a city.
- `paths`: A matrix where each point represents the distance between two cities.
- `dist`: The distance we are trying to beat.

Here's an example of the `paths` matrix (a list of lists). Each list represents the distance from that city to all the other cities. For example, `paths[0][1]` holds the distance from city `0` to city `1`. `paths[0][1]` = `paths[1][0]`

```py
paths = [
    [0, 12, 30],  # list 0 shows the distance from city 0 to cities 0, 1 and 2
    [12, 0, 15],  # list 1 shows the distance from city 1 to cities 0, 1 and 2
    [30, 15, 0],  # list 2 shows the distance from city 2 to cities 0, 1 and 2
]

# all of the routes and their distances:

paths[0][1]  # 12
paths[0][2]  # 30
paths[1][2]  # 15

# the shortest distance between all cities is from city 0 to city 1 to city 2, which is 27
```

**Algorithm**:

1. Use the `permutations` function to get the matrix of all possible paths through the given `cities`. Where the first path, `[0, 1, 2]` represents moving from `city 0 -> city 1 -> city 2`
2. Iterate over each possible path (permutation)
    1. Sum the distances between each city in the path using the `paths` matrix to look up the distances
    2. If the total distance of the path is less than the given `dist` return `True`
3. If no short paths were found, return `False`

> [!TIP] You'll want to use a nested loop here! An outer loop over all permutations (paths), and an inner loop to sum the distances of consecutive city pairs within a single path

> [!WARNING] Be careful with `print` statements. They will drastically slow down your code.

# Verify TSP

`TSP` takes factorial time to solve because we're forced to try every permutation of all the possible cities. For example, given 4 cities, `A, B, C, D`, we need to try:

```
A,B,C,D
B,A,C,D
C,A,B,D
A,C,B,D
B,C,A,D
C,B,A,D
C,B,D,A
B,C,D,A
D,C,B,A
C,D,B,A
B,D,C,A
D,B,C,A
D,A,C,B
A,D,C,B
C,D,A,B
D,C,A,B
A,C,D,B
C,A,D,B
B,A,D,C
A,B,D,C
D,B,A,C
B,D,A,C
A,D,B,C
D,A,B,C
```

That's `4!` or `4*3*2*1` or `24` permutations.

## TSP in NP

Although it takes factorial time to solve `TSP`, `TSP` is in `NP` because we can _verify_ a solution much faster. Let's write a TSP verifier!

## Assignment

Complete the `verify_tsp` function by implementing the algorithm below. Notice that it runs in polynomial time.

### Pseudocode

**Inputs**:

- `paths`: A matrix where each point represents the distance between the two cities. For example, `paths[cityA][cityB]` holds the distance from cityA to cityB. `paths[cityA][cityB]` = `paths[cityB][cityA]`
- `dist`: The distance we are trying to find a path shorter than
- `actual_path`: The path we are trying to verify

**Algorithm**:

1. Loop over each city in the actual path
2. Sum the distance between each city in the actual path
3. If the sum is less than `dist`, return `True`, otherwise return `False`

# TSP Review

Consider the `TSP` algorithms that we wrote:

## Solving TSP

```python
def tsp(cities: list[int], paths: list[list[int]], dist: int) -> bool:
    perms = permutations(cities)
    for perm in perms:
        total_dist = 0
        for i in range(1, len(perm)):
            total_dist += paths[perm[i - 1]][perm[i]]
        if total_dist < dist:
            return True
    return False
```

## Verifying TSP

```python
def verify_tsp(paths: list[list[int]], dist: int, actual_path: list[int]) -> bool:
    total = 0
    for i in range(len(actual_path)):
        if i != 0:
            total += paths[actual_path[i - 1]][actual_path[i]]
    return total < dist
```

# NP-Complete

Some, but not all problems in `NP` are also [NP-complete](https://en.wikipedia.org/wiki/NP-completeness).

A problem in `NP` is also `NP-complete` if _every_ other problem in `NP` can be [reduced](https://en.wikipedia.org/wiki/Reduction_\(complexity\)) to it in polynomial time.

## What Does "reduced" Mean?

We won't dive deep into the [subject of reductions](https://www.cs.cmu.edu/~ckingsf/bioinfo-lectures/npcomplete.pdf) in this course, but we'll cover the basic idea.

A [reducer](https://en.wikipedia.org/wiki/Reduction_\(complexity\)) is an algorithm that transforms some problem, `Problem A`, into a different problem which is already solved, `Problem B`. Then, `Problem A` can be solved with the algorithm for solving `Problem B`.

`Problem A` -> reducer -> `Problem B` -> solver algorithm `Problem B` -> solution for `Problem A`

However, the reducer itself needs to be fast. "Problem A is reducible to Problem B" if the reducer can run in polynomial time.

## So Who Cares?

Well, this means that if we can find an algorithm that solves _any_ of the `NP-complete` problems in polynomial time, then _all problems_ in NP can _also_ be solved in polynomial time.

Super-duper-smart computer scientists have proven it. Trust me. Or optionally [read more about it](https://web.stanford.edu/class/archive/cs/cs103/cs103.1134/lectures/26/Small26.pdf) if you're interested.

# Verifying Solutions

Let's circle back to this idea of "slow to solve, fast to verify".

Even when we aren't specifically talking about P and NP, the concept of "slow to solve, fast to verify" is very important in real-world software. As a trivial example, imagine the password on an email account. When a user inputs a password like:

`p@ssword4Mi`

It's easy to _verify_ if that password matches the one we have saved on file. It's literally as easy as:

```py
should_grant_access = user_input == saved_password
```

The useful bit is that it takes _much_ longer to _guess_ the correct password.

> [!WARNING] This password example demonstrates the guess/verify concept well, but when it comes to storing passwords in plain text this example is very insecure. We'll cover how to handle passwords in a production system in a future course.

# Does P Equal NP?

The `P` versus `NP` problem is a [major unsolved problem](https://en.wikipedia.org/wiki/P_versus_NP_problem) in computer science. It asks whether every problem whose solution can be quickly _verified_ (is in `NP`) can also be _solved_ quickly (is in `P`).

The question is, "Are all `NP` problems really just `P` problems?"

The answer is, "We don't know, but probably not".

## Why Do We Care?

All problems in `NP` (you know, hard ones like the traveling salesman problem) have been proven to also be solvable in polynomial time if we can find a solution to just one `NP-Complete` problem.

If a _single_ `NP-complete` problem can be solved quickly (in polynomial time) that means that _all_ problems in `NP` can be solved in polynomial time. That would be a huge deal, particularly because it would break digital security systems that rely on the difficulty of certain `NP` problems.

# The Negative Case

We do not know for sure if `P` equals `NP` because we can't find any polynomial-time solutions to `NP-complete` problems. Additionally, we have been unable to prove whether `P` does _not_ equal `NP`. We _suspect_ `P` does not equal `NP` because it has been so difficult to prove that `P = NP`.

That said, it's actually more complicated to prove the negative case. To prove the positive case, that `P = NP`, we simply need to solve an NP-complete problem like TSP in polynomial time. In order to _prove_ the negative case, that `P != NP`, we would need to exhaustively prove that there's _no possible way_ to solve TSP in polynomial time. That's a lot trickier.

# NP-Hard

All `NP-complete` problems are [NP-hard](https://en.wikipedia.org/wiki/NP-hardness), but not all `NP-hard` problems are `NP-complete`. The determining factor between `NP-complete` and `NP-hard` is that _not all_ `NP-hard` problems are in `NP`.

![[Pasted image 20261121151737.png|353]]

## Definition

> A problem is `NP-hard` if _every_ problem in `NP` can be [reduced](https://en.wikipedia.org/wiki/Reduction_\(complexity\)) into it in polynomial time.

Compare this to the slightly different definition of `NP-complete`:

> A problem is `NP-complete` if it is in `NP` and _every_ other problem in `NP` can be [reduced](https://en.wikipedia.org/wiki/Reduction_\(complexity\)) into it in polynomial time.

The difference is that `NP-complete` problems _must_ be in `NP`, or in other words, they must be verifiable in polynomial time. `NP-hard` has no such restriction.

# Prime Factorization

Let's solve a commonly misunderstood problem in computer science - **finding the prime factors of a number**. Almost all modern cryptography, including your browser's HTTPS encryption, is based on the fact that **prime factorization is slow**.

For now, let's focus on the speed of factorization, and how it relates to `P` and `NP`.

Finding a number's prime factors is an `NP` algorithm.

- When given two primes and their product, all we need to do is some simple multiplication to _verify_ correctness. (polynomial time)
- Given a number, finding its prime factors is a much more difficult problem. Exponential time is the best we know of.

The trouble is that no one has formally _proven_ that there is _not_ a polynomial time algorithm for finding prime factors. So, we're technically unsure if the problem is in `P` or if it's `NP-complete`.

Either way, let's build it!

## The Algorithm

Given a large number, return a list of all the prime factors.

- `prime_factors(8)` -> `[2, 2, 2]`
- `prime_factors(10)` -> `[2, 5]`
- `prime_factors(24)` -> `[2, 2, 2, 3]`

1. Divide `n` by `2` as many times as you can _evenly_ (no remainder). For each division, append a `2` to the list of prime factors.
2. By now, `n` must be odd. Start a loop that iterates over all odd numbers from 3 to the square root of `n` _inclusive_. Use [math.sqrt()](https://docs.python.org/3/library/math.html#math.sqrt). For each number `i`:
    1. If `n` can be divided evenly by `i`, then divide `n` by `i` and append `i` to the list.
    2. Repeat this (nested loop) until `n` cannot be divided evenly by `i`, then move on to the next `i`.
3. If `n` is still greater than 2 after that loop, it must still be prime, so just append it to the list.
4. Return the list of primes, ordered from least to greatest.

# Prime Factoring Review

Consider the code from the last assignment:

```python
def prime_factors(n: int) -> list[int]:
    prime_factors = []
    while n % 2 == 0:
        n //= 2
        prime_factors.append(2)
    for i in range(3, int(math.sqrt(n)) + 1, 2):
        while n % i == 0:
            n //= i
            prime_factors.append(i)
    if n > 2:
        prime_factors.append(int(n))
    return prime_factors
```

# Prime Factoring Review

## Big O Analysis

Let us denote `n` as the integer input, and `s` as the size of `n` in bits. `s = log2(n)`

Notice that our first loop iterates `log(n)` times and the second loop iterates `sqrt(n)` times. The Big O with respect to `n` is `O(sqrt(n))`! That's fast! That's polynomial complexity which would lead us to believe the problem is in `P`

## Wait!

The problem is that, by definition, when computer scientists talk about this problem, they are talking about the length of `n` in bits. What we will call `s`. For example, the integer `241` only takes `8` bits.

`241` = `11110001` in binary

Since `s = log2(n)`, we know that `2^s = n`. Therefore, a complexity of `O(sqrt(n))` is equivalent to `O(sqrt(2^s))`

The complexity in respect to the number of bits is _exponential_.

## Code

```python
def prime_factors(n: int) -> list[int]:
    prime_factors = []
    while n % 2 == 0:
        n //= 2
        prime_factors.append(2)
    for i in range(3, int(math.sqrt(n)) + 1, 2):
        while n % i == 0:
            n //= i
            prime_factors.append(i)
    if n > 2:
        prime_factors.append(int(n))
    return prime_factors
```

# Subset Sum Problem

In LockedIn, we have a list of influencers and their respective follower counts. We want to find a subset of influencers whose total follower count is equal to a target number.

This problem is known as the [Subset Sum Problem](https://en.wikipedia.org/wiki/Subset_sum_problem), which is an NP-hard problem. It asks the question, "Can we pick numbers from a list to add up to a target number?"

## Assignment

Complete the `subset_sum` function.

It should take a list of integers `nums` and an integer `target`, and return `True` if there exists a subset of `nums` that adds up to `target`, and `False` otherwise. We'll use a recursive, brute-force approach to solve the problem. Brute-force just means we'll try every possible combination to see if any of them add up to the target.

### Pseudocode: `subset_sum(nums, target)`

#### Inputs

1. `nums`: A list of integers representing the follower counts of influencers.
2. `target`: The target sum we want to find a subset for.

#### Output

`True` if there exists a subset of `nums` that adds up to `target`. `False` otherwise.

#### Algorithm

1. Call the [helper function](https://en.wikipedia.org/wiki/Wrapper_function#Helper_function) starting with the last index in `nums` and return its result.

### Pseudocode: `find_subset_sum(nums, target, index)`

#### Inputs

1. `nums`: A list of integers representing the follower counts of influencers.
2. `target`: The target sum we want to find a subset for.
3. `index`: The index of the current element we're considering.

#### Output

`True` if there exists a subset of `nums` that adds up to `target`. `False` otherwise.

#### Algorithm

1. If the `target` is `0`, return `True`.
2. If the index is less than `0` and the `target` is not `0`, return `False`.
3. If the number at the current index is greater than the `target`, call the helper function with the same `target` but with the index decremented by 1, and `return` the result, we're done.
4. Otherwise, call the helper function with the same `target` and index decremented by 1, and save the result.
5. Also, call the helper function with the `target` reduced by the value of the current element and the `index` decremented by 1
6. If either of these calls returns `True`, return `True`. Otherwise, return `False`.