```py
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        n = len(nums)
        prefix = [0]*(n+1)
        suffix = [0]*(n+1)

        prefix[0] = 1
        for i in range(1, n+1):
            prefix[i] = prefix[i-1]*nums[i-1]

        suffix[n] = 1
        for i in range(n-1, 0, -1):
            suffix[i] = suffix[i+1]*nums[i]
        
        ans = [0]*n
        for i in range(n):
            ans[i] = prefix[i]*suffix[i+1]

        return ans
```

> Space Optimised
```py

class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        n = len(nums)
        ans = [1] * n

        # Prefix product
        prefix = 1
        for i in range(n):
            ans[i] = prefix
            prefix *= nums[i]

        # Suffix product
        suffix = 1
        for i in range(n-1, -1, -1):
            ans[i] *= suffix
            suffix *= nums[i]

        return ans
```