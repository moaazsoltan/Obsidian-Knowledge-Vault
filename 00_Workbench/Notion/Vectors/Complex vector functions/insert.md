---
notion-id: 16974275-8ce5-8169-9291-e2907c0f484c
modified: 2025-12-19 20:44:25
---
```c++
class Solution {
public:
    void merge(std::vector<int>& nums1, int m, std::vector<int>& nums2, int n) {
        int trav1 = 0, trav2 = 0;
        std::vector<int> merged_vector;
        // while vectors have elements
        while (trav1 < m and trav2 < n) {

            if (nums1[trav1] < nums2[trav2]) {
                merged_vector.push_back(nums1[trav1++]);
            } else {
                merged_vector.push_back(nums2[trav2++]);
            }
        }

        // add remaining vectors
        if (trav1 < m) {
            merged_vector.insert(merged_vector.end(), nums1.begin() + trav1, nums1.begin()+m);
        }
        if (trav2 < n) {
            merged_vector.insert(merged_vector.end(), nums2.begin() + trav2, nums2.begin()+n);
        }

        nums1.clear();
        nums1.insert(nums1.end(), merged_vector.begin(), merged_vector.end());
    }
};
```