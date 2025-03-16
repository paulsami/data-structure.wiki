<html><body>
<!--StartFragment--><html><head></head><body><h1>Linear Search Wiki</h1>
<h2>Introduction</h2>
<p>Linear Search is a simple searching algorithm used to find an element in an <strong>unsorted list</strong> by checking each element one by one.</p>
<h2>Algorithm</h2>
<ol>
<li>Start from the first element of the array.</li>
<li>Compare each element with the target value.</li>
<li>If a match is found, return the index.</li>
<li>If no match is found, return <code>-1</code>.</li>
</ol>
<h2>Implementation in C</h2>
[Binary Search](https://github.com/paulsami/data-structure/blob/main/BinarySearch.c)
<h2>Complexity Analysis</h2>

Case | Time Complexity
-- | --
Best Case (First element is the target) | O(1)
Average Case | O(n)
Worst Case (Target not found or last element) | O(n)


<ul>
<li><strong>Space Complexity</strong>: <strong>O(1)</strong> (Uses constant extra space)</li>
</ul>
<h2>Advantages</h2>
<p>✔ Simple to implement and understand<br>
✔ Works with both sorted and unsorted data<br>
✔ No need for preprocessing (like sorting)</p>
<h2>Disadvantages</h2>
<p>❌ Inefficient for large datasets<br>
❌ Time complexity is <strong>O(n)</strong> in the worst case</p>
<h2>Usage</h2>
<ol>
<li>Compile the program using a C compiler:
<pre><code class="language-sh">gcc linear_search.c -o linear_search
</code></pre>
</li>
<li>Run the executable:
<pre><code class="language-sh">./linear_search
</code></pre>
</li>
</ol>
<h2>License</h2>
<p>This project is open-source and available for educational purposes.</p></body></html><!--EndFragment-->
</body>
</html>