---
notion-id: 16974275-8ce5-8110-8fdb-da5716605d54
modified: 2025-12-19 20:44:24
---
```c++
void merge(std::vector<int>& nums1, int m, std::vector<int>& nums2, int n) {
    // while both values have elements
    while (m >= 1 and n >= 1) {
        if (nums1[m-1] > nums2[n-1]) {
            nums1[m + n - 1] = nums1[m - 1];
            m--;
        } else {
            nums1[m+n-1]  = nums2[n-1];
            n --;
        }
    }

    std::copy(nums2.begin(), nums2.begin() + n, nums1.begin());

}
```