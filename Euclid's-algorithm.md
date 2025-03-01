## Euclid's Algorithm
Euclid's algorithm is a method for computing the greatest common divisor (GCD) of two integers. It works based on the principle:
- If `a` is divisible by `b`, then `GCD(a, b) = b`.
- Otherwise, `GCD(a, b) = GCD(b, a % b)`.
- The process repeats until `b` becomes zero, at which point `a` is the GCD.

### **Implementation in C++**
A simple recursive approach to finding the GCD of two numbers:
```cpp
int gcd(int a, int b) {
    return b == 0 ? a : gcd(b, a % b);
}
```
An iterative approach:
```cpp
int gcd(int a, int b) {
    while (b != 0) {
        int temp = a % b;
        a = b;
        b = temp;
    }
    return a;
}
```

### **Applications in LeetCode Problems**
Euclid's algorithm is commonly used in problems related to:
1. **String Manipulation** (like the "GCD of Strings" problem)
2. **Fractions & Ratios** (simplifying fractions)
3. **Mathematical Problems** (finding LCM, modular arithmetic)

#### **Related LeetCode Problems**
1. **[[1071. Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/)](https://leetcode.com/problems/greatest-common-divisor-of-strings/)**  
   - Uses Euclid’s algorithm to find the GCD of string lengths.
  
2. **[[231A. GCD Sort of an Array (Hard)](https://leetcode.com/problems/gcd-sort-of-an-array/)](https://leetcode.com/problems/gcd-sort-of-an-array/)**  
   - Uses GCD to determine valid sorting operations.

3. **[[365. Water and Jug Problem](https://leetcode.com/problems/water-and-jug-problem/)](https://leetcode.com/problems/water-and-jug-problem/)**  
   - Uses the GCD to determine if a certain amount of water can be measured using two jugs.