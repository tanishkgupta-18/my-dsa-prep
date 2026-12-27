```py
from typing import List

def subarraySum(nums: List[int], k: int) -> int:
    seen = {0: 1}
    count = 0
    curr_sum = 0

    for num in nums:
        curr_sum += num
        prev_sum = curr_sum - k
        if prev_sum in seen:
            count += seen[prev_sum]
        seen[curr_sum] = seen.get(curr_sum, 0) + 1

    return count
  ```
