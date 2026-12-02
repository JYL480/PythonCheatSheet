# Python Cheat Sheet

A Cheat Sheet 📜 to **revise** Python syntax in **less time**. Particularly useful for solving Data Structure and Algorithmic problems or a quick overview before an interview.

> [Click here for similar Java Resource (not made by me)](https://drive.google.com/file/d/1ao4ZA28zzBttDkuS6MLQI52gDs_CJZEm/view) <br>
> Get a PDF of this sheet at the end. <br>
> Leave a ⭐ if you like the cheat sheet (contributions welcome!) <br>

# Table of Contents
- [Basics](#basics)
- [Data Structures](#data-structures)
  - [Lists](#lists)
  - [Linked List](#Linked-list)
  - [Stack](#stack)
  - [Dictionary](#dictionary)
  - [Counter](#counter)
  - [Deque](#deque)
  - [Heapq](#heapq)
  - [Sets](#sets)
  - [Tuples](#tuples)
  - [Strings](#strings)
  - [List Sorting](#sorting)
  - [Dict Sorting](#dictsorting)
- [Built-in Functions](#built-in-functions)
- [Advanced Topics](#advanced-topics)
- [Searching](#searching)
- [Best Practices](#best-practices)
- [Tips & Gotchas](#tips--gotchas)
- [LC Patterns](#LC-Patterns)
- [Intuition](#intuition)

# Basics

## Data Types
![Python Data Types](https://user-images.githubusercontent.com/59110866/173563442-1a6fa3d2-b569-4eb0-99cc-9b91cc8be1eb.png)

## Operator Precedence
![Python Operators](https://user-images.githubusercontent.com/47276307/172329850-61fc0809-a4b0-416c-848b-1c502ecb4772.jpg)

## Time Complexity
<img width="1400" height="974" alt="image" src="https://github.com/user-attachments/assets/91c64903-5a05-435a-837c-bc0b20cc9549" />

# Data Structures

## Lists
Time Complexities:
![List Operations](https://user-images.githubusercontent.com/47276307/172330098-1c5f0a6e-7f80-4f4f-9be6-1d734e2c70cd.jpg)

```python
nums = [1,2,3]

# Common Operations
nums.index(1)      # Find index
nums.append(1)     # Add to end
nums.insert(0,10)  # Add 10 from left (at index 0 which is start)
nums.remove(3)     # Remove value
nums.pop()         # Remove & return last element
nums.sort()        # In-place sort (TimSort: O(n log n))
nums.reverse()     # In-place reverse
nums.copy()        # Return shallow copy

# List Slicing
nums[start:stop:step]  # Generic slice syntax
nums[-1]    # Last item
nums[::-1]  # Reverse list
nums[1:]    # Everything after index 1
nums[:3]    # First three elements

# Check in list
i = 20
q = 1000
print(i in nums) # True
print(i not in nums) # True 

```

## Linked List

- Note that you are working with pointers yah. Most of time you are return the pointers to the answer.
- Most of the time we are working with dummy and tail pointers as well!

```python
# Linked List

# Definition
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

# Common Pointers
dummy = ListNode(0)    # Handles head changes
tail = dummy           # Builds new list
prev = None            # Previous node
cur = head             # Current node
nxt = None             # Save next node
slow = head            # Slow pointer
fast = head            # Fast pointer

# When you want to create a new listnode, linkedlist, Most of the time you will need to have 2 pointers
# 1. To point to the head of the list node
# 2. Another initially at the head but will constantly move with your logic

dummy = ListNode(0)
tail = dummy


# What do you return?
dummy = ListNode() points to a 0 or None at the start

# Only after dummy.next is where your real linked list will start!!!
dummy
 |
 v
[0 | next] -> [1] -> [3] -> [5]
               ^
               |
             tail
# So we need to return with
return dummy.next

```

### Difference between Shallow Copy and Deep Copy

- Shallow Copy is that we copy from the OG linked list, such that a pointer points to the OG list
- Deep Copy is that we create an entirely new Node()/ListNode(). And that our new pointer that we created does not point to the OG linked list we are trying to copy.

```python

# NOTE that we have to move tail and cur together with  tail = tail.next  / cur = cur.next. For both shallow and deep copy.
# The difference is whether we are still pointing to the  OG node.

# ==========================================
# 1. SHALLOW COPY (Reusing existing nodes)
# ==========================================
# We create a new pointer structure, but reuse original nodes.
def shallow_copy(head: ListNode) -> ListNode:
    dummy = ListNode(0)
    tail = dummy
    cur = head
    
    while cur:
        # Re-link the existing node directly
        tail.next = cur  
        tail = tail.next
        cur = cur.next
        
    return dummy.next

# ==========================================
# 2. DEEP COPY (Creating brand-new nodes)
# ==========================================
# We instantiate new ListNode objects for every element.
def deep_copy(head: ListNode) -> ListNode:
    dummy = ListNode(0)
    tail = dummy
    cur = head
    
    while cur:
        # Allocate a COMPLETELY NEW node in memory
        tail.next = ListNode(cur.val)  
        tail = tail.next
        cur = cur.next
        
    return dummy.next

# ==========================================
# 3. DEEP COPY WITH RANDOM POINTER (LeetCode 138)
# ==========================================
# When nodes have arbitrary 'random' pointers, use a Hash Map 
# to map: Original Node -> Cloned Node
def copyRandomList(head: 'Node') -> 'Node':
    if not head:
        return None
        
    # HashMap: old_node -> new_node
    old_to_new = {}
    
    # Pass 1: Create all new nodes (without linking pointers yet)
    cur = head
    while cur:
        old_to_new[cur] = ListNode(cur.val)
        cur = cur.next
        
    # Pass 2: Connect next and random pointers using the map
    cur = head
    while cur:
        old_to_new[cur].next = old_to_new.get(cur.next)
        old_to_new[cur].random = old_to_new.get(cur.random)
        cur = cur.next
        
    return old_to_new[head]

```


## Stack
Basically List with pop and append LOL
```python
stack = []

# Stack Operations (LIFO: Last In, First Out)
stack.append(10)   # Push 10 onto stack
stack.append(20)   # Push 20 onto stack
stack.append(30)   # Push 30 onto stack

stack.pop()        # Remove & return top item (30)
stack[-1]          # Peek at top item without removing it
len(stack)         # Get number of items in stack
not stack          # True if stack is empty

# Example
stack = []
stack.append(1)    # [1]
stack.append(2)    # [1, 2]
stack.append(3)    # [1, 2, 3]

top = stack.pop()  # top = 3, stack = [1, 2]

# Usual Pseudo Code
stack = []

for x in data:
    if condition":
        stack.pop()
    else:
        stack.append(x)

```

## Dictionary
Time Complexities:
![Dictionary Operations](https://user-images.githubusercontent.com/47276307/172330107-e68e3228-1c76-4bfb-bb38-04d18f94d5b9.jpg)

```python
d = {'a':1, 'b':2}

# Essential Operations
d.get('key', default)     # Safe access with default
d.setdefault('key', 0)    # Set if missing
d.items()                 # Key-value pairs
d.keys()                  # Just keys
d.values()               # Just values
d.pop(key)              # Remove and return value
d.update({key: value})  # Batch update

# Advanced Usage
from collections import defaultdict
d = defaultdict(list)     # Auto-initialize missing keys
d = defaultdict(int)      # Useful for counting
d = defaultdict(set)      # For unique elements. To have set inside


# For deletion in dict!
# --------------------------
# Removing
# --------------------------

# --- del ---
del d['a']  
# Removes key only
# ❌ Raises KeyError if key doesn't exist
# ✔ Use when you are sure key exists and don't need value

# --- pop ---
value = d.pop('b')  
# Removes key AND returns value
# ❌ Raises KeyError if missing (unless default given)

value = d.pop('x', None)  
# Safe removal (returns None if key missing)
# ✔ Use when key might not exist or you need value

```

## Counter
```python
from collections import Counter

# Initialize
c = Counter(['a','a','b'])    # From iterable
c = Counter("hello")          # From string

# Operations
c.most_common(2)      # Top 2 frequent elements
c['a'] += 1           # Increment count
c.update("more")      # Add counts from iterable
c.total()             # Sum of all counts
c.elements()          # Returns an iterator over elements repeating 
c.subtract("ole")     # Subtract counts from iterable (can go negative)
```

## Deque
### Deque Time Complexities

![Deque Operations](https://user-images.githubusercontent.com/47276307/172330115-78500420-3276-4e45-8ce3-fd668b7eb14e.jpg)

Pronounced as DECK, Double Ended Queue
```python
from collections import deque

# Can act as both Stack and Queue with LIFO and FIFO. It can pop, add to both front and end of the thingy!!! (THE USE)
# Perfect for BFS - O(1) operations on both ends

d = deque([root])    # For BFS in binary tree, we have to initialise like this
d = deque()
d.append(1)          # Add right
d.appendleft(2)      # Add left
d.pop()              # Remove right
d.popleft()          # Remove left
d.extend([1,2,3])    # Extend right
d.extendleft([1,2,3])# Extend left
d.rotate(n)          # Rotate n steps right (negative for left)
```

## Heapq

```python
import heapq

# MinHeap Operations - All O(log n) except heapify
nums = [3,1,4,1,5]
heapq.heapify(nums)          # Convert to heap in-place: O(n)
heapq.heappush(nums, 2)      # Add element: O(log n)
smallest = heapq.heappop(nums)  # Remove smallest: O(log n)

# Heapify with Tuples 
# Format: (priority_key, value) -> usually (frequency, element)
tup_list = [(3, 1), (2, 2)]
heapq.heapify(tup_list)         # Sorts by index 0 first, then index 1 to break ties: O(n)

# Add a tuple
heapq.heappush(tup_list, (3, 0)) # O(log n)

# Remove the tuple with the smallest priority_key
smallest_tup = heapq.heappop(tup_list)  # O(log n) -> returns (2, 2)
# MaxHeap Trick: Multiply by -1
nums = [-x for x in nums]    # Convert to maxheap: O(n)
heapq.heapify(nums)          # O(n)
largest = -heapq.heappop(nums)  # Get largest: O(log n)

# Advanced Operations
k_largest = heapq.nlargest(k, nums)    # O(n * log k)
k_smallest = heapq.nsmallest(k, nums)  # O(n * log k)

# Try not to use the above during interviews, code out the logic for N largest
min_heap = []

for num in nums:
  heapq.heappush(min_heap, num)
  if len(min_heap) > k:
    heapq.heappop(min_heap)
return min_heap

# Custom Priority Queue
heap = []
heapq.heappush(heap, (priority, item))  # Sort by priority
```

## Sets
Time Complexities:
![Untitled](https://user-images.githubusercontent.com/47276307/172330132-7a785f5f-bbc6-43b9-b82f-794190813787.jpg)

```python
s = {1,2,3}

# Common Operations
s.add(4)             # Add element
s.remove(4)          # Remove (raises error if missing)
s.discard(4)         # Remove (no error if missing)
s.pop()              # Remove and return arbitrary element

# Set Operations
a.union(b)           # Elements in a OR b
a.intersection(b)    # Elements in a AND b
a.difference(b)      # Elements in a but NOT in b
a.symmetric_difference(b)  # Elements in a OR b but NOT both
a.issubset(b)        # True if all elements of a are in b
a.issuperset(b)      # True if all elements of b are in a
```

## Tuples
```python
# Tuples are immutable lists
t = (1, 2, 3, 1)

# Essential Operations
t.count(1)      # Count occurrences of value
t.index(2)      # Find first index of value

# Useful Patterns
x, y = (1, 2)   # Tuple unpacking
coords = [(1,2), (3,4)]  # Tuple in collections
```

## Strings
```python
s = "hello world"

# Essential Methods
s.split()            # Split on whitespace
s.split(',')         # Split on comma
s.strip()            # Remove leading/trailing whitespace
s.lower()            # Convert to lowercase
s.upper()            # Convert to uppercase

s.isalnum()          # Check if alphanumeric (letters OR numbers). No spaces/symbols.
s.isalpha()          # Check if alphabetic (letters ONLY)
s.isdigit()          # Check if all digits (numbers ONLY). No decimals/negatives.

s.find('sub')        # Index of substring (-1 if not found)
s.count('sub')       # Count occurrences
s.replace('old', 'new')  # Replace all occurrences

Adding to empty string
s = ""
s += "a"
print(s)  # Output: "a"

# Comparing characters
"a" < "b" # True , you can do this yah comparison of char

# ASCII Conversion
ord('a')             # Char to ASCII (97)
chr(97)              # ASCII to char ('a')

# Join Lists
''.join(['a','b'])   # Concatenate list elements


# Python ord() Cheat Sheet
# ord() returns the Unicode code point (integer) of a single character

# Basic Usage
ord('A')   # 65
ord('a')   # 97
ord('0')   # 48
ord('$')   # 36
ord('🙂')  # 128578 (Unicode emoji support)

# Concept
# Character -> ASCII/Unicode integer
# Inverse of chr()

# Common Patterns

# Convert character to numeric value
c = 'B'
value = ord(c)   # 66

# Useful in loops
for ch in "ABC":
    print(ch, ord(ch))
# A 65
# B 66
# C 67

# Shifting characters (Caesar cipher style)
ord('A') + 1     # 66 -> next character code
chr(ord('A') + 1)  # 'B'

# Normalize letters (e.g., alphabetical index)
ord('A') - ord('A')   # 0
ord('C') - ord('A')   # 2

# Case conversion logic (conceptual)
ord('a') - 32  # -> uppercase equivalent in ASCII (theoretical)
chr(ord('a') - 32)  # 'A'

# Validation checks
ord('A') < ord('Z')  # True (within uppercase range)
ord('a') < ord('z')  # True (within lowercase range)

# Combined with chr()
chr(65)   # 'A'
ord('A')  # 65

# Error case
# ord() only accepts a single character string
# ord('AB') -> TypeError
# ord('')   -> TypeError
```

## Sorting

```python
nums = [3, 1, 4, 2]

# In-place sorting
nums.sort()                    # Ascending
nums.sort(reverse=True)        # Descending

# Return a new sorted list
sorted(nums)                   # Ascending
sorted(nums, reverse=True)     # Descending

# Custom sorting
words = ["apple", "kiwi", "banana"]

words.sort(key=len)            # Sort by length
words.sort(key=str.lower)      # Case-insensitive sort
words.sort(key=lambda x: x[-1])# Sort by last character

# Time Complexity (TimSort)
nums.sort()                    # O(n log n) average & worst
sorted(nums)                   # O(n log n) average & worst

# Best case (already/nearly sorted)
nums.sort()                    # O(n)

# Notes
# sort()   -> Modifies the original list, returns None
# sorted() -> Returns a new sorted list, original unchanged
```

## DictSorting

```python
d = {"c": 3, "a": 1, "b": 2}

# Sort by keys
dict(sorted(d.items()))                       # Ascending
dict(sorted(d.items(), reverse=True))         # Descending

# Sort by values
dict(sorted(d.items(), key=lambda x: x[1]))                     # Ascending
dict(sorted(d.items(), key=lambda x: x[1], reverse=True))       # Descending

# Get sorted keys / values
sorted(d)                  # Sorted keys
sorted(d.keys())           # Sorted keys
sorted(d.values())         # Sorted values

# Max / Min by value
max(d, key=d.get)          # Key with largest value
min(d, key=d.get)          # Key with smallest value

# Time Complexity
sorted(d.items())          # O(n log n)
max(d, key=d.get)          # O(n)
min(d, key=d.get)          # O(n)

# If you want to have a sorted dict
wrap in dict which is as above.
sorted(d.items()) # Returns List
dict(sorted(d.items()) # Returns Dict

# Notes
# sorted() returns a list.
# Wrap with dict(...) to create a sorted dictionary.
# YOU WILL RETURN A LIST WHEN USING SORTED()
```
# Built-in Functions

```python
# Iteration Helpers
enumerate(lst)        # Index + value pairs
zip(lst1, lst2)      # Parallel iteration
map(fn, lst)         # Apply function to all elements
filter(fn, lst)      # Keep elements where fn returns True
any(lst)             # True if any element is True
all(lst)             # True if all elements are True

# Binary Search (import bisect)
bisect.bisect(lst, x)     # Find insertion point
bisect.bisect_left(lst, x)# Find leftmost insertion point
bisect.insort(lst, x)     # Insert maintaining sort

# Type Conversion
int('42')            # String to int
str(42)              # Int to string
list('abc')          # String to list
''.join(['a','b'])   # List to string
set([1,2,2])         # List to set

# Math
abs(-5)              # Absolute value
pow(2, 3)            # Power
round(3.14159, 2)    # Round to decimals

# =========================
# Infinity Values
# =========================

float('inf')     # Positive infinity
float('-inf')    # Negative infinity

# Examples
float('inf') > 10**9      # True
float('-inf') < -10**9    # True

# Common usage
min_val = float('inf')    # Start with very large value
max_val = float('-inf')   # Start with very small value
```

# Advanced Topics

## Custom Sorting with cmp_to_key
```python
from functools import cmp_to_key

def compare(item1, item2):
    # Return -1: item1 comes first
    # Return 1:  item2 comes first
    # Return 0:  items are equal
    if item1 < item2:
        return -1
    elif item1 > item2:
        return 1
    return 0

# Sort using custom comparison
sorted_list = sorted(items, key=cmp_to_key(compare))
```

## Taking Multiple Inputs
```python
# Basic multiple input
x, y = input("Enter two values: ").split()

# Multiple integers
x, y = map(int, input("Enter two numbers: ").split())

# List of integers
nums = list(map(int, input("Enter numbers: ").split()))

# Multiple inputs with custom separator
values = input("Enter comma-separated values: ").split(',')

# List comprehension method
x, y = [int(x) for x in input("Enter two numbers: ").split()]
```

## Math Module Essentials
```python
import math

# Constants
math.pi       # 3.141592653589793
math.e        # 2.718281828459045

# Common Functions
math.ceil(2.3)        # 3 - Smallest integer greater than x
math.floor(2.3)       # 2 - Largest integer less than x
math.gcd(a, b)        # Greatest common divisor
math.log(x, base)     # Logarithm with specified base
math.sqrt(x)          # Square root
math.pow(x, y)        # x^y (prefer x ** y for integers)

# Trigonometry
math.degrees(rad)     # Convert radians to degrees
math.radians(deg)     # Convert degrees to radians
```

## Important Python Integer Operations
```python
# Binary representation
bin(10)              # '0b1010'
format(10, 'b')      # '1010' (without prefix)

# Division and Modulo
divmod(10, 3)        # (3, 1) - returns (quotient, remainder)

# Negative number handling
x = -3
y = 2
print(x // y)        # -2 (floor division)
print(int(x/y))      # -1 (preferred for negative numbers)
print(x % y)         # 1 (Python's modulo with negative numbers)

# =========================
# Floor vs Truncation (towards 0)
# =========================

a = -10
b = 3

a / b     # -3.3333... (true division)

a // b    # -4   (FLOOR division → rounds DOWN to -inf)
# floor means: always goes to the smaller number

# =========================
# Truncation (towards 0)
# =========================

# Python does NOT have a direct operator for truncation,
# but you can achieve it like this:

int(a / b)   # -3  (TRUNCATES toward 0)

# =========================
# Key Difference (VERY IMPORTANT)
# =========================

-10 // 3      # -4   (floor)
int(-10 / 3)  # -3   (truncate toward 0)

10 // 3       # 3
int(10 / 3)   # 3

# =========================
# Summary
# =========================
# //   → floor division (towards -infinity)
# int() → truncation (towards 0) or just remove decimal places

```

# Searching

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/0778325c-f44a-4dca-a248-cde687e4de26" />

Note the 2 differences between DFS and BFS

```python


```

# Best Practices

## Documentation
```python
def binary_search(arr, target):
    """
    Find target in sorted array using binary search.
    Args:
        arr: Sorted list of numbers
        target: Number to find
    Returns:
        Index of target or -1 if not found
    """
    pass
```

## Testing
```python
# Use assertions for edge cases
assert binary_search([], 1) == -1, "Empty array should return -1"
assert binary_search([1], 1) == 0, "Single element array should work"
```

# Tips & Gotchas

1. Integer Division:
```python
# Use int() for consistent negative number handling
print(-3//2)        # Returns -2
print(int(-3/2))    # Returns -1 (usually desired)
```

2. Default Dictionaries:
```python
# Prefer defaultdict for frequency counting
from collections import defaultdict
freq = defaultdict(int)
for x in lst:
    freq[x] += 1    # No KeyError if x is new
```

3. Heap Priority:
```python
# For custom priority in heapq, use tuples
heap = []
heapq.heappush(heap, (priority, item))
```

4. List Comprehension:
```python
# Often clearer than map/filter
squares = [x*x for x in range(10) if x % 2 == 0]
```

5. String Building:
```python
# Use join() instead of += for strings
chars = ['a', 'b', 'c']
word = ''.join(chars)  # More efficient
```

6. Using Sets for Efficiency:
```python
# O(1) lookup for contains operations
seen = set()
if x in seen:  # Much faster than list lookup
    print("Found!")
```

7. Custom Sort Keys:
```python
# Sort by length then alphabetically
words.sort(key=lambda x: (len(x), x))
```

8. Default Arguments Warning:
```python
# Don't use mutable defaults
def bad(lst=[]):     # This can cause bugs
    lst.append(1)
    return lst

def good(lst=None):  # Do this instead
    if lst is None:
        lst = []
    lst.append(1)
    return lst
```

---

# LC Patterns

## Sliding Window

```python
left = 0

for r, value in enumerate(nums):
    # Expand window
    ...

    while window_invalid: # Will be in this while loop until we meet the correct conditions
        # Shrink window
        left += 1

    # Update answer
    ans = ...
```

## 2 Pointers

### Converging
```python

left = 0
right = len(nums) - 1

# You then have to find what are/is the condition to move l or r pointers

while left < right:
    if condition:
        left += 1
    else:
        right -= 1
```

## Stack


# Binary Search

## Key Idea

Every comparison in **binary search** reduces the search space by approximately **half**.

Example:

```
N → N/2 → N/4 → N/8 → ...
```

This is why the time complexity is:

[
O(\log n)
]

---

## Why is the Time Complexity (O(\log n))?

We want to find out:

> How many times can we divide the search space **N** by 2 until we reach 1?

We can represent this as:

n/2^k=1

where **k** is the number of divisions.

### Solve for k:

n = 2^k

Take log base 2 on both sides:

k = \log_2(n)

Therefore, the number of times binary search can divide the search space is:

log_2(n)
---

## Example: Divide 16 by 2

```
16 → 8  (1)
8  → 4  (2)
4  → 2  (3)
2  → 1  (4)
```

Number of divisions:

log_2(16)=4

So binary search takes **4 comparisons** in the worst case for 16 elements.

---

# Binary Search Implementation

```python
def binary_search(arr, target):
    left = 0
    right = len(arr) - 1

    while left <= right:
        mid = (left + right) // 2

        # Target found
        if arr[mid] == target:
            return mid

        # Target is in the right half
        elif arr[mid] < target:
            left = mid + 1

        # Target is in the left half
        else:
            right = mid - 1

    # Target not found
    return -1
```

## Fast and Slow Pointers
Used for (some examples) :
-  Detecting cycles in Linked List
    - Inside the cycle, fast gains 1 node on slow every iteration (because it moves 2 while slow moves 1). Since the cycle has a finite number of nodes, that gap eventually becomes 0—they meet.
    - Intuition: A faster runner cannot keep missing a slower runner forever on a closed loop
      
- Middle point in a list
    - When fast has traveled the entire list, slow has traveled only half as far, so it ends up at the middle.
    - Intuition: If one pointer moves twice as fast, then when it finishes the race, the other is halfway through.
 
- Nth position from the end
    - This is possible when using slow and fast pointer, if slow and fast are spaced by nth index, when the fast reaches the end first, we know slow is at nth from the end position
    - With this the space complexity = O(1)

This works because we have 2 pointers that are travelling at different speed.  

```python
# For mid point

slow = head
fast = head

while fast and fast.next:
    slow = slow.next
    fast = fast.next.next

# slow is now at the middle
return slow

while fast and fast.next:
    slow = slow.next
    fast = fast.next.next

    if slow == fast:
        return True

return False

```

## 1. Finding the Middle of a Linked List

When finding the middle of a linked list with an **even number of nodes** (e.g., `[1, 2, 3, 4]`), there are two middle nodes (`2` and `3`). How you initialize `fast` determines which middle node `slow` stops on.

### Option 1: Upper / Second Middle (Default)
Useful when you just need the mid-point or want the second half to be equal/longer.

```python
def find_upper_middle(head):
    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    return slow
    # [1, 2, 3, 4, 5] -> returns 3
    # [1, 2, 3, 4]    -> returns 3 (2nd middle)
```

### Option 2: Lower / First Middle (Essential for Splitting Lists)
Crucial for **Merge Sort** or checking **Palindromes**, because `slow` stops right at the end of the *first* half, making it easy to sever the link (`slow.next = None`).

- For Reorder Linked List question, you will use this method, as we want the lower half split nicely. 

```python
def find_lower_middle(head):
    if not head:
        return None

    slow = head
    fast = head.next  # Note: fast starts 1 step ahead!

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    return slow
    # [1, 2, 3, 4, 5] -> returns 3
    # [1, 2, 3, 4]    -> returns 2 (1st middle)
```

## 2. When Do You Use a Dummy Node?

A **Dummy Node** (or sentinel node) is a placeholder node initialized before the actual `head` of the linked list:

```python
dummy = ListNode(0, head)
```

### The Golden Rule
> **Use a Dummy Node whenever the head of the linked list might change, or when you need access to the node *before* a target position (`i - 1`).**

It standardizes operations so the `head` node is treated identically to any middle node, completely eliminating tricky `if not head:` or `if curr == head:` edge cases

- So sometimes we want the prev node, the dummy start from 0 before the start of the actual linked list. So it is -1 step away. 


# 🧠 Intuition

## Monotonic stack
- Will use this when the question asks for "next greater element", "next smaller element", looking for something that is always increasing / decreasing. 

Use a **monotonic stack** when the problem asks you to find the **next** or **previous** element that satisfies a condition, or when you need to determine the **boundaries/range** over which an element is valid.

---

### 📌 Common Patterns

#### Next Element
- Next Greater Element
- Next Smaller Element
- Next Warmer Day (Daily Temperatures)
- Next Lower Value

#### Previous Element
- Previous Greater Element
- Previous Smaller Element

#### Boundary Problems
- Largest Rectangle in Histogram
- Trapping Rain Water
- Any problem that asks how far an element can extend to the left/right before encountering a larger or smaller value

---

## Binary Search

Use **Binary Search** when:

- The input is **sorted**, or
- The problem asks for an **\(O(\log n)\)** solution, or
- You need to find the **minimum/maximum feasible value** that satisfies a condition.

---

### 📌 Common Patterns

#### 1. Search in a Sorted Array
Find a target in an already sorted array.

Examples:
- Binary Search
- Search Insert Position
- Search in Rotated Sorted Array


