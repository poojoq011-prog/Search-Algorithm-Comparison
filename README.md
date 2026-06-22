# Performance Comparison of Interpolation Search and Binary Search

## Objective

This project compares the performance of Binary Search and Interpolation Search on sorted datasets of different sizes.

## Features

* Generates sorted arrays of sizes:

  * 1,000
  * 5,000
  * 10,000
  * 50,000
  * 100,000

* Measures:

  * Execution Time
  * Number of Comparisons

* Displays:

  * Time Complexity
  * Space Complexity

* Produces:

  * Tabular Performance Report
  * Line Graph Comparison

## Algorithms Used

### Binary Search

* Best Case: O(1)
* Average Case: O(log n)
* Worst Case: O(log n)
* Space Complexity: O(1)

### Interpolation Search

* Best Case: O(1)
* Average Case: O(log log n)
* Worst Case: O(n)
* Space Complexity: O(1)

## Technologies

* Python
* Pandas
* Matplotlib

## Conclusion

Interpolation Search performs better on uniformly distributed data because it predicts the likely position of the target element. Binary Search provides more consistent performance regardless of data distribution.
