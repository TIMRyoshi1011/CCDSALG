# CCDSALG Major Course Output #1
GitHub Repository for Major Course Output #1 in CCDSALG Course from CCS in DLSU from Term 3 AY 2024-2025
- This Program is made by 3 people as a group requirement for this project 
- This Program is Made, Compiled and Run in Visual Studio Code  

**To Compile**: `gcc -Wall main1.c -o main1.exe` `gcc -Wall main2.c -o main2.exe`  
**To Run**: `main1` `main2`

## Project Specifications
For this project, you will implement a program that will compute the convex hull of a given set of 2D points using the Graham’s Scan algorithm. 

**I. INPUT**  
The input is a text file containing the following data. The 1 line encodes n which represents the input/problem size, i.e., the number of points. Thereafter, it is followed by n lines of data where each line contains two **double** data type values representing the *x* and *y* coordinates of the points. One or more blank spaces separate the *x* and *y* coordinates. The coordinates are NOT sorted in any manner. Refer to the accompanying example input text files named `sample-input.txt` (which contains collinear points) and `input-circle.txt` (where all points are actually points on a circle that has a radius of 2, and whose centroid is at the origin 0, 0.)

**STRICT REQUIREMENT #1: make sure that your program will be able to store and process a maximum problem size of $n = 2^{15} = 32768$ elements.**  <br> <br>

**II. OUTPUT**  
The output is another text file containing data about the convex hull. The 1 line encodes m which is the number of points in the convex hull. Thereafter, it is followed by *m* lines where each line contains two **double** data type values representing the *x* and *y* coordinates of the points making up the convex hull. One or more blank spaces separate the *x* and *y* coordinates.

**STRICT REQUIREMENT #2:  
&emsp; a. The x, y coordinate values should be formatted such that there are 6 digits after the decimal point.  
&emsp; b. The points should be listed in the output text file such that the first is the anchor, followed by the succeeding points such that when the points are connected, they trace the convex in counterclockwise direction.**

Study the accompanying example output text files `sample-output.txt` and `output-circle.txt`.  <br> <br>

**III. TASKS**  
**Task 1. Design and implement your stack data structure.**  
- Implement a stack data structure with the following operations (1) `CREATE(S)`, (2) `PUSH(S, elem)`, (3) `elem = POP(S)`, (4) `elem = TOP(S)`, (5) `ISFULL(S)` and (6) `ISEMPTY(S)`.
- **VERY IMPORTANT: Implement as an additional stack operation `elem = NEXT-TO-TOP(S)` which will return the element below the top element. For example: create a stack S. Then push 10, then push 20, and then push 30. `TOP(S)` will return 30. `NEXT-TO-TOP(S)` will return 20.**
- You have to decide on your own if you would like to represent the stack using an array or a linked list.
- **STRICT REQUIREMENT #3: make sure that your stack can store up to a maximum of $n = 2^{15} = 32768$ elements.**
- Practice modular programming. That is, compartmentalize the data structures and operations by storing the implementation codes in separate source code files. For example, the codes for stack data structure are stored in the source files named as `stack.h` and `stack.c`.  

**Task 2. Implement TWO sorting algorithms.**
- Sorting is a crucial step in Graham’s Scan algorithm. It is the step that contributes the most to its time complexity (performance).
- For this project, you will explore and compare the performance of a relatively "slow" sorting algorithm versus a "fast" sorting algorithm:
  - "Slow": one of bubble sort, selection sort, insertion sort (quadratic algorithms)
  - "Fast": one of merge sort, heapsort, quicksort (linear log algorithms)
- Refer to the accompanying `MCO1-Sorting-Algorithms-Assigment.PDF` for the actual algorithms that your group will have to use. For example, Group 1 should use selection sort for the slow algorithm and quick sort for the fast algorithm.
- **VERY IMPORTANT: sorting is based on the polar angle made by the anchor point $P_0$ with another point, say $P_i$. The anchor point is the point with the lowest (minimum y coordinate). If there are several points with the same minimum y coordinate, choose the point with the lower x coordinate.**
- Implement the two sorting algorithms. Encode also any helper functions that you need to accomplish the sorting task. Depending on how you implement the Graham Scan algorithm, you may need to implement helper functions for computing the polar angle.
- Practice modular programming. Compartmentalize the two sorting algorithm implementations in the source files `sort.h` and `sort.c`.  

**Task 3. Implement two versions of Graham’s Scan algorithm.**
- Implement Graham’s Scan algorithm (which should call the functions for sorting, and the necessary stack operations).
- There should be two versions. The first version uses a "slow" sorting algorithm, and the second version uses a "fast" sorting algorithm.
- **STRICT REQUIREMENT #4: Both versions should have a printf() statement that displays the elapsed time (in milliseconds) between the start and end of the algorithm implementation execution.** Read, understand and learn from the accompanying C program `empirical-time.c` on how to compute the elapsed time using the `clock()` library function.
- Practice modular programming by compartmentalizing your solution into two separate source files named as `graham_scan1.c` (for the "slow" version), and `graham_scan2.c` (for the "fast" version).

**Task 4. Implement two driver programs to test the two versions.**  
- Each driver program should have its own main() function that will do the following sequence of steps:  
&nbsp; 1. ask the user to input the filename and extension of the input text file (example: MYDATA.TXT)  
&nbsp; 2. ask the user to input the filename and extension of the output text file (example: MYHULL.TXT)  
&nbsp; 3. open the input text file using `fopen()` library function  
&nbsp; 4. read the input text file contents using the `fscanf()` library function  
&nbsp; 5. call the appropriate version of the Graham scan algorithm implementation  
&nbsp; 6. write the m output points comprising the convex hull into the output text file using `fprintf()` library function  
&nbsp; 7. close the input and output text files using the `fclose()` library function.  
- Practice modular programming by compartmentalizing your solution in two separate source files named as `main1.c` (for the "slow" version) and `main2.c` (for the "fast" version).  

**Task 5. Test your solution.**  
- Perform exhaustive testing.
- Create **10** test case text files with different values of n with a minimum of $n = 2^6 = 64$ points. Set the values of *n* such that they are expressed using 2 as exponent (for example $n = 2^8 = 256$).
- Run the two versions of your program for each test case.
- Tabulate the elapsed time for each test case – this will be used in the **Analysis** section of the project documentation.
- **VERY IMPORTANT: We will stress test your codes/solutions! Your 10th (last) test case text file should contain $n = 2^{15} = 32768$ points, i.e., (x, y) coordinates.**

**Task 6. Document your implementation and the test results.**  
- Give a brief description of how you implemented the data structures. For example, did you use arrays? Did you use linked lists (dynamic memory allocation)?
- Disclose in detail what is not working in your submission.
- Discussion of Results – compare the performance of the "slow" versus the "fast" version. Support the discussion with a graph (showing *n* in the *x* axis, and corresponding elapsed time in the *y* axis). The graph will show the relative performance of the "slow" versus the "fast" version as *n* increases.  

#### Source: *CCDSALG Term 3, AY 2024 – 2025 Project 1 – Convex Hull (Application of Stack Data Structure & Sorting Algorithms)*