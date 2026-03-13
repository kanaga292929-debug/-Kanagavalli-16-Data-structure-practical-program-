class Solution:
    ## n: input integer
    def isPowerofTwo(self, n: int) -> bool:
        # 0 is not a power of 2
        if n == 0:
            return False
        
        # The bitwise trick: n & (n-1) should be 0
        return (n & (n - 1)) == 0
# -Kanagavalli-16-Data-structure-practical-program-
