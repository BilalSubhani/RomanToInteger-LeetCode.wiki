# Welcome to the RomanToInteger-LeetCode wiki!

## Problem Statement

Roman numerals are represented by seven different symbols: I, V, X, L, C, D and M.

Symbol &emsp;       Value <br>
I    &emsp; &emsp;&emsp;&emsp;&emsp;   1 <br>
V    &emsp; &emsp;&emsp;&emsp;          5 <br>
X    &emsp; &emsp;&emsp;&emsp;          10 <br>
L   &emsp; &emsp; &emsp;&emsp;        50 <br>
C    &emsp; &emsp; &emsp;&emsp;        100 <br>
D    &emsp; &emsp; &emsp;&emsp;        500 <br>
M    &emsp; &emsp; &emsp;&emsp;        1000 <br> <br>
For example, 2 is written as II in Roman numeral, just two ones added together. 12 is written as XII, which is simply X + II. The number 27 is written as XXVII, which is XX + V + II.

Roman numerals are usually written largest to smallest from left to right. However, the numeral for four is not IIII. Instead, the number four is written as IV. Because the one is before the five we subtract it making four. The same principle applies to the number nine, which is written as IX. There are six instances where subtraction is used:

I can be placed before V (5) and X (10) to make 4 and 9.  <br>
X can be placed before L (50) and C (100) to make 40 and 90. <br>
C can be placed before D (500) and M (1000) to make 400 and 900. <br>
Given a roman numeral, convert it to an integer.

 

### Example:

Input: s = "MCMXCIV" <br>
Output: 1994 <br>
Explanation: M = 1000, CM = 900, XC = 90 and IV = 4.
 

### Constraints:

1 <= s.length <= 15 <br>
s contains only the characters ('I', 'V', 'X', 'L', 'C', 'D', 'M'). <br>
It is guaranteed that s is a valid roman numeral in the range [1, 3999].

### Possible Solution

The solution iterates through the Roman numeral string, accumulating the corresponding integer value by adding or subtracting based on whether the current character represents a smaller or larger value than the next character. If the current character represents a smaller value, it subtracts its value from the total; otherwise, it adds its value to the total.

### Output:

![image](https://github.com/BilalSubhani/RomanToInteger-LeetCode/assets/139504369/fe0288d3-f7d5-4b7e-9e78-720db38da5b8)


### Run-Time

![image](https://github.com/BilalSubhani/RomanToInteger-LeetCode/assets/139504369/a0081c5c-375f-415f-a381-e4762a55f26a)

 