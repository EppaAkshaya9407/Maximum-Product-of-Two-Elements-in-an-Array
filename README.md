# Maximum-Product-of-Two-Elements-in-an-Array
class Solution:
    def maxProduct(self, nums: list[int]) -> int:
        n=len(nums)
        r=0
        for i in range(n):
            for j in range(n):
                if i!=j:
                    r=max(r,(nums[i]-1)*(nums[j]-1))
        return r
