<html><head></head><body><h1>Bit Manipulation</h1>
<h2>Introduction</h2>
<p>Bit manipulation is the technique of performing operations directly on bits, which represent numbers in binary. It is widely used in competitive programming, particularly in LeetCode problems, as it offers efficient ways to solve problems involving numbers, sets, and logical conditions.</p>
<h2>Why Use Bit Manipulation?</h2>
<ul>
<li><strong>Performance</strong>: Bitwise operations are much faster than arithmetic operations.</li>
<li><strong>Memory Efficiency</strong>: Allows compact storage of multiple boolean values in a single integer.</li>
<li><strong>Common in LeetCode</strong>: Many problems, such as finding subsets, detecting power of two, and counting set bits, rely on bit manipulation techniques.</li>
<li><strong>Hardware Control</strong>: Used in low-level programming, including embedded systems.</li>
<li><strong>Cryptography and Security</strong>: Often used in encryption, hashing, and security algorithms.</li>
</ul>
<h2>Common Bitwise Operators in C++</h2>
<p>Bitwise operations work on binary representations of numbers. Here are the most commonly used operators:</p>

Operator | Symbol | Description
-- | -- | --
AND | & | Sets bits to 1 if both bits are 1
OR | ` | `
XOR | ^ | Sets bits to 1 if only one of the bits is 1
NOT | ~ | Inverts all bits
Left Shift | << | Shifts bits left (multiplies by 2)
Right Shift | >> | Shifts bits right (divides by 2)


<h2>Common Bit Manipulation Tricks and LeetCode Problems</h2>
<h3>Checking if a Number is Even or Odd</h3>
<h4>Problem: Determine whether a given integer is odd or even.</h4>
<pre><code class="language-cpp">bool isOdd(int num) {
    return num &amp; 1;
}
</code></pre>
<p>If the least significant bit (LSB) is <code inline="">1</code>, the number is odd; otherwise, it's even.</p>
<h3>Swapping Two Numbers Without a Temporary Variable</h3>
<h4>Problem: Swap two integers without using extra space.</h4>
<pre><code class="language-cpp">void swap(int &amp;a, int &amp;b) {
    a = a ^ b;
    b = a ^ b;
    a = a ^ b;
}
</code></pre>
<h3>Checking if a Number is a Power of Two</h3>
<h4>Problem: Given an integer, determine if it is a power of two.</h4>
<pre><code class="language-cpp">bool isPowerOfTwo(int n) {
    return (n &gt; 0) &amp;&amp; ((n &amp; (n - 1)) == 0);
}
</code></pre>
<p>A power of two has only one bit set in its binary representation.</p>
<h3>Setting a Specific Bit</h3>
<h4>Problem: Set the bit at a given position to <code inline="">1</code>.</h4>
<pre><code class="language-cpp">int setBit(int num, int position) {
    return num | (1 &lt;&lt; position);
}
</code></pre>
<h3>Clearing a Specific Bit</h3>
<h4>Problem: Set the bit at a given position to <code inline="">0</code>.</h4>
<pre><code class="language-cpp">int clearBit(int num, int position) {
    return num &amp; ~(1 &lt;&lt; position);
}
</code></pre>
<h3>Toggling a Specific Bit</h3>
<h4>Problem: Flip the bit at a given position.</h4>
<pre><code class="language-cpp">int toggleBit(int num, int position) {
    return num ^ (1 &lt;&lt; position);
}
</code></pre>
<h3>Counting Set Bits (Hamming Weight)</h3>
<h4>Problem: Count the number of <code inline="">1</code>s in the binary representation of a number.</h4>
<pre><code class="language-cpp">int countSetBits(int num) {
    int count = 0;
    while (num) {
        num &amp;= (num - 1);
        count++;
    }
    return count;
}
</code></pre>
<h3>Finding the Single Number (LeetCode 136: Single Number)</h3>
<h4>Problem: Given an array where every element appears twice except for one, find the single one.</h4>
<pre><code class="language-cpp">int singleNumber(vector&lt;int&gt;&amp; nums) {
    int result = 0;
    for (int num : nums) {
        result ^= num;
    }
    return result;
}
</code></pre>
<p><strong>Explanation</strong>: XORing identical numbers cancels them out, leaving only the unique number.</p>
<h2>Applications of Bit Manipulation in LeetCode</h2>
<ul>
<li><strong>Finding subsets</strong> (LeetCode 78: Subsets) using bit masking.</li>
<li><strong>Checking if a number is a power of two</strong> (LeetCode 231: Power of Two).</li>
<li><strong>Counting 1 bits</strong> (LeetCode 191: Number of 1 Bits).</li>
<li><strong>Finding the missing number</strong> (LeetCode 268: Missing Number).</li>
<li><strong>Checking if two numbers have opposite signs</strong> using XOR.</li>
</ul>
<h2>Conclusion</h2>
<p>Bit manipulation is a crucial technique for solving problems efficiently in LeetCode. Understanding these fundamental operations will help you optimize solutions and approach problems in new ways. Mastering bitwise techniques is essential for improving problem-solving speed and writing efficient code.</p></body></html>