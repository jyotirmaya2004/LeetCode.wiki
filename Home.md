Welcome to my LeetCode Wiki! 🎯

This Wiki contains my LeetCode problem-solving journey, notes, and roadmap. 
It helps me (and anyone visiting) to track progress, understand patterns, and revisit important concepts.

Quick Links:
- Roadmap & Progress
- Key Concepts & Notes
- Resources & References
This section shows my progress on different topics:

| Topic                  | Status | Problems Solved |
|------------------------|--------|----------------|
| Arrays                 | ✅     | 50/60          |
| Strings                | ✅     | 40/45          |
| Linked Lists           | 🔄     | 15/30          |
| Dynamic Programming    | 🔄     | 10/25          |
| Graphs                 | ❌     | 0/20           |
| Trees                  | 🔄     | 8/20           |
| Math                   | ✅     | 12/15          |

Legend:
- ✅ Completed  
- 🔄 In Progress  
- ❌ Not Started
### Arrays
- Two pointers for subarray problems
- Prefix sum for range queries
- Sliding window for max/min problems

### Strings
- Use HashMap for counting characters
- Sliding window for substring problems

### Dynamic Programming
- Store results in DP table
- Bottom-up approach is usually faster
- Common patterns: knapsack, fibonacci, unique paths

### Linked Lists
- Use dummy node for simplicity
- Fast and slow pointer technique

### Example Code Snippet
```python
# Maximum sum subarray of size k
def max_subarray(nums, k):
    max_sum = 0
    window_sum = sum(nums[:k])
    max_sum = window_sum
    for i in range(k, len(nums)):
        window_sum += nums[i] - nums[i-k]
        max_sum = max(max_sum, window_sum)
    return max_sum
![alt](url)
