<html><head></head><body><h1>Stack Data Structure</h1>
<h2>Overview</h2>
<p>A <strong>stack</strong> is a linear data structure that follows the <strong>Last In, First Out (LIFO)</strong> principle. The element inserted last is the first to be removed.</p>
<h3>Operations on Stack:</h3>
<ol>
<li>
<p><strong>Push</strong> - Insert an element at the top of the stack.</p>
</li>
<li>
<p><strong>Pop</strong> - Remove the top element from the stack.</p>
</li>
<li>
<p><strong>Peek/Top</strong> - Get the top element without removing it.</p>
</li>
<li>
<p><strong>isEmpty</strong> - Check if the stack is empty.</p>
</li>
<li>
<p><strong>isFull</strong> (for array implementation) - Check if the stack is full.</p>
</li>
</ol>
<h2>Stack Implementation</h2>
<h3>1️⃣ Using <strong>Array</strong></h3>
<p>The stack is implemented using a fixed-size array. This method is simple but has a limitation: the stack size must be predefined.</p>
<h4><strong>Advantages</strong></h4>
<ul>
<li>
<p>Fast access to elements (O(1) time complexity).</p>
</li>
<li>
<p>Simple implementation.</p>
</li>
</ul>
<h4><strong>Disadvantages</strong></h4>
<ul>
<li>
<p>Fixed size (can lead to overflow if exceeded).</p>
</li>
<li>
<p>Wastes memory if not fully utilized.</p>
</li>
</ul>
<h4><strong>Code for Stack using Array (C)</strong></h4>
<pre><code class="language-c">#include &lt;stdio.h&gt;
#define MAX 100

int stack[MAX], top = -1;

void push(int value) {
    if (top == MAX - 1) {
        printf("Stack Overflow!\n");
        return;
    }
    stack[++top] = value;
}

int pop() {
    if (top == -1) {
        printf("Stack Underflow!\n");
        return -1;
    }
    return stack[top--];
}
</code></pre>
<h3>2️⃣ Using <strong>Linked List</strong></h3>
<p>A dynamic stack where nodes are created dynamically. This removes the fixed-size limitation of arrays.</p>
<h4><strong>Advantages</strong></h4>
<ul>
<li>
<p>No fixed size (grows dynamically).</p>
</li>
<li>
<p>Efficient memory usage.</p>
</li>
</ul>
<h4><strong>Disadvantages</strong></h4>
<ul>
<li>
<p>Extra memory required for pointers.</p>
</li>
<li>
<p>Slightly slower due to pointer management.</p>
</li>
</ul>
<h4><strong>Code for Stack using Linked List (C)</strong></h4>
<pre><code class="language-c">#include &lt;stdio.h&gt;
#include &lt;stdlib.h&gt;

struct Node {
    int data;
    struct Node* next;
};

struct Node* top = NULL;

void push(int value) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    if (!newNode) {
        printf("Memory allocation failed!\n");
        return;
    }
    newNode-&gt;data = value;
    newNode-&gt;next = top;
    top = newNode;
}

int pop() {
    if (top == NULL) {
        printf("Stack Underflow!\n");
        return -1;
    }
    int value = top-&gt;data;
    struct Node* temp = top;
    top = top-&gt;next;
    free(temp);
    return value;
}
</code></pre>
<h2>Time Complexity</h2>

Operation | Array Stack | Linked List Stack
-- | -- | --
Push | O(1) | O(1)
Pop | O(1) | O(1)
Peek | O(1) | O(1)


<h2>Applications of Stack</h2>
<ul>
<li>
<p><strong>Expression Evaluation (Postfix, Prefix)</strong></p>
</li>
<li>
<p><strong>Backtracking (Maze Solving, Recursion Calls)</strong></p>
</li>
<li>
<p><strong>Undo/Redo Operations in Editors</strong></p>
</li>
<li>
<p><strong>Browser History Navigation</strong></p>
</li>
</ul>
<h2>Conclusion</h2>
<p>Stacks are a fundamental data structure used in many applications. While <strong>arrays</strong> offer simplicity and fast access, <strong>linked lists</strong> provide dynamic memory allocation without size constraints.</p></body></html>
<h3 data-start="3396" data-end="3444" class=""><strong data-start="3400" data-end="3444">🔹 Why Use Linked List Instead of Array?</strong></h3>
<div class="overflow-x-auto contain-inline-size">
Feature | Stack (Array) | Stack (Linked List)
-- | -- | --
Size Limit | Fixed (MAX) | Dynamic (No limit)
Memory Usage | Allocates full space | Uses memory as needed
Insertion/Deletion | Can cause Overflow | No Overflow unless memory is full

</div>