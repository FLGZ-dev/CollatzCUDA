# CollatzCUDA

A CUDA port of https://github.com/kfrinkle/CollatzCode, designed to divide work between multiple cards, scales linearly with each card added.

Only works with Nvidia cards, tested with T4 cards.


This program is designed to utilize Nvidia cards to map the Collatz Function, starting at a given power of 2 + 1 and running until an integer is encountered that takes a different number of steps to reach a value of 1.

To use, build with either cmake or nvcc, and run in the terminal with the required and optional arguements.

Required:

    Arguement 1 is the power of 2 to start at.

    Arguement 2 is the number of integers each core in the GPUs should sequence given as powers of 2. (recommended 11)

    Arguement 3 is the number of samples to build the exploratory table with. (recommended 40000)

    Atleast 1 't' type arguement to determine the range of the exploratory table sampling given in powers of 2. (recommened t31)

Optional:

    Additional 't' type arguements to fine tune additional table build range.

    Any number of 'e' type arguements given in powers of 2 to extend the table build range without extending the rebuild range. (experimental)

    Any number of 'o' type arguements to offset the starting position by powers of 2.

    Any number of 'r' type arguements, defining a range of integers to sequence in powers of 2, the program will no longer stop at the first encountered collatz height difference, instead stopping at the end of the given range.

    'skip' to skip even integers while sequencing.