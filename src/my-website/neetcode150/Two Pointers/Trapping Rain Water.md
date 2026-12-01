https://leetcode.com/problems/trapping-rain-water/

Two pointers
- key point: notice that we can first compute the border height (l vs r) since we already have the min of the running max of left and right at either point. Then we slowly move inward -> eventually we will compute for all points of heights as well.
```python
class Solution:
    def trap(self, height: List[int]) -> int:
        l, r = 0, len(height) - 1
        left_max = 0
        right_max = 0
        total = 0
        while l < r:
            left_max = max(left_max, height[l])
            right_max = max(right_max, height[r])
            if left_max < right_max:
                total += left_max - height[l]
                l += 1
            else:
                total += right_max - height[r]
                r -= 1
        return total

# Time Complexity: O(N)
# Space Complexity: O(1)
```

Make 2 arrays with max left_boundaries and right_boundaries
```python
class Solution:
    def trap(self, height: List[int]) -> int:
        n = len(height)
        left_bound = [0] * n
        right_bound = [0] * n
        curr_max = height[0]
        for i in range(1, n):
            left_bound[i] = curr_max
            curr_max = max(curr_max, height[i])
        curr_max = height[-1]
        for i in range(n-2, -1, -1):
            right_bound[i] = curr_max
            curr_max = max(curr_max, height[i])
        ans = 0
        for i in range(n):
            water = min(left_bound[i], right_bound[i]) - height[i]
            if water > 0:
                ans += water
        return ans

# Time Complexity: O(N)
# Space Complexity: O(N)
```