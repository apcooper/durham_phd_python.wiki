At the end of the Numpy102 notebook, I introduced the `searchsorted` function to do bisection searches on sorted arrays. The point of this challenge is to put that idea to use.

**Challenge**: Write a function `match` that takes two integer arrays, `A` and `B`, and returns an array `M` of the same length as `A` that contains, for each element in `A`, the index of the element with the same value in `B`. If no match is found in `B`, the corresponding element of `M` should be `-1`. You can assume that values in `B` are unique.

Demonstrate that your function works to match values (and detect non-matches) in an array `B` of size 100000 (you'll need to generate a unique array of 100000 integers to do that test).

Beware that the machine you're running on has a **finite amount of memory** and using very big arrays might crash your program (or in the worst case, the whole machine). In particular, please don't try **huge** arrays (say > 10^7 elements) on our local JupyterHub server!

Write one or more test functions to demonstrate that your matching function works correctly. 

Use the `time` functions (or `%timeit`, and/or profiling functions) to compare the performance of your `match` to a loop using `np.where` (or, equivalently, `np.flatnonzero`) to match each item, for different combinations of sizes for `A` and `B` size. Make a plot to show these results.

This is not an easy challenge, but the pay-off is that, sooner or later, you will probably need a routine like this (especially if you work with large N-body simulations!). Right now I don't know of a suitable package from anyone else (there may be one, so let me know if you find it).

[[Solution|https://gist.github.com/apcooper/e7ce6e1232537c444a69b7206b42bdf0]]