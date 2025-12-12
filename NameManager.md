**### Welcome to the Name Manager project!**
This application is a Java-based console program designed to store, sort, search, and compare names across different data structures. It was developed as part of a learning exploration into algorithms, data structures, and performance analysis.
![coding](https://github.com/user-attachments/assets/9b4b5d70-0432-4e38-b4c5-2a306ee1fd59)
The project demonstrates:

How different collections behave (ArrayList, HashSet, TreeSet)![alt](url)
The performance of multiple sorting algorithms

Linear vs. binary search speed

Memory and behavior differences when handling datasets of various sizes

This wiki documents the application, explains the design decisions, and reflects on the challenges encountered during development.

**1. Application Overview**

The Name Manager provides a menu-driven interface allowing users to:

**# Add Names**
<img width="305" height="18" alt="image" src="https://github.com/user-attachments/assets/fcdd51ab-c87d-4bcc-96ae-729957e461c1" />

Names are added to all three structures:

ArrayList<String>

HashSet<String>

TreeSet<String> (case-insensitive sorted set)

**# View Names**
<img width="305" height="18" alt="image" src="https://github.com/user-attachments/assets/6b5e023e-4e6a-4b75-bd78-8912dac7f2fd" />

Displays all names in the ArrayList in insertion order.

**# Sort Names**
<img width="303" height="17" alt="image" src="https://github.com/user-attachments/assets/01e09381-647b-4327-932e-83bdd9180e4e" />

Users may choose between:

Bubble Sort (O(n²))

Insertion Sort (O(n²))

Java’s Built-in Timsort (O(n log n))

Timing results are shown in nanoseconds.

**# Search Names**
<img width="311" height="14" alt="image" src="https://github.com/user-attachments/assets/82dcd11d-0911-46f9-b0a4-d33d46d7c610" />

Performs:

Linear Search on the unsorted ArrayList

Binary Search on a sorted copy of the ArrayList

Timing results are displayed for comparison.

Compare Data Structures:

Shows size, ordering behavior, and uniqueness constraints across:

ArrayList

TreeSet

HashSet

**# 2. Data Structures Used**
**# ArrayList**

Preserves insertion order

Allows duplicates

Fast access but slow inserts in the middle

HashSet

No duplicates

Unordered

Very fast insertion and lookup (average O(1))

**## TreeSet**

Automatically sorted

No duplicates

Slower insertion due to O(log n) balancing

Uses String.CASE_INSENSITIVE_ORDER comparator

**# 3. Algorithms Implemented**
**# Bubble Sort**

Simple, educational sorting method

Compares adjacent values, swapping if out of order

Time Complexity: O(n²)

Included to demonstrate the inefficiency of naïve algorithms

**### Insertion Sort**

Builds a sorted list one item at a time

Works well on nearly sorted data

Time Complexity: O(n²)**

**### Timsort (Java Default Sort)**

Highly optimized hybrid algorithm

Better performance and reliability

Time Complexity: O(n log n)**

**# 4. Handling Different Input Scenarios**
**# Empty data structures**

All operations handle empty lists safely

**Sorting** simply returns an empty list

**Searching** correctly returns "Not Found"

Zeros and Nulls

"0" (zero as text) behaves normally

Actual null values break the program due to:

Sorting operations

TreeSet comparator

Equals comparison in searches

Large datasets (1,000,000 names)

Program remains functional

Sorting O(n²) methods become impractically slow

Timsort handles large sizes well

Memory usage increases significantly

Large string values (>64 bits)

Strings of any size work (Java stores references)

Performance drops because comparisons take longer

**# 5. Challenges & Struggles During Development**
**# Understanding Data Structure Behaviors**

One of the main challenges was learning how different Java collections behave—especially regarding duplicate handling, ordering, and performance. For example, noticing how HashSet eliminates duplicates while ArrayList does not influenced the design significantly.

Null Handling Issues

TreeSet’s comparator threw unexpected NullPointerExceptions when null values were tested. This revealed how strict TreeSet is about ordering and how essential input validation is.

Sorting Algorithm Performance

Implementing bubble sort and insertion sort exposed just how slow O(n²) algorithms are. Testing on larger datasets caused long delays, reinforcing the value of using optimized built-in algorithms instead.

Performance Measurement

Using System.nanoTime() helped visualize differences between algorithms, but interpreting results required careful understanding of JVM warmup and system load.

Managing Multiple Data Structures

Keeping ArrayList, HashSet, and TreeSet synchronized required attention to detail. It was easy to forget how each structure would represent data differently (duplicates, sorting, etc.).

Scaling the Application

Testing with huge data sets (100k–1M names) revealed both the strengths (Java’s built-ins) and weaknesses (manual sorting) of the implementation.

Learning Moment:

The biggest realization was how simple design decisions (like choice of data structure) dramatically affect performance and behavior as the application scales.

**# 6. Future Improvements**

Possible enhancements include:

Input validation (preventing nulls)

Option to remove names

Support for exporting data to files

Real-time performance graphs

Automated testing suite

Disable bubble sort for large lists to prevent freezing