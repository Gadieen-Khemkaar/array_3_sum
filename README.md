# 3Sum Problem — C++ Solution

## 📌 Problem Statement

Given an array of integers `nums`, find **all unique triplets** `[a, b, c]` such that:

```
a + b + c = 0
```

**Note:**

* Triplets must not contain duplicates in the **output list**.
* Numbers within a triplet can repeat if they exist in the array.

### Example

**Input:**

```cpp
[-1, 0, 1, 2, -1, -4]
```

**Output:**

```cpp
[[-1, -1, 2], [-1, 0, 1]]
```

---

## 💡 Approach

1. **Sort the array** to make it easier to avoid duplicates and use two-pointer technique.
2. **Fix one number** (`nums[i]`) and find two others using **two pointers** (`left` and `right`).
3. **Skip duplicates**:

   * Skip duplicate `i` values to avoid repeating first element of a triplet.
   * Skip duplicate `left` and `right` values after finding a valid triplet.
4. Add all unique triplets to the result.

---

## ✅ C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        vector<vector<int>> res;
        sort(nums.begin(), nums.end());
        int n = nums.size();

        for (int i = 0; i < n; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) continue; // skip duplicates

            int left = i + 1;
            int right = n - 1;

            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];

                if (sum < 0) left++;
                else if (sum > 0) right--;
                else {
                    res.push_back({nums[i], nums[left], nums[right]});
                    left++;
                    right--;

                    // skip duplicate left values
                    while (left < right && nums[left] == nums[left - 1]) left++;
                    // skip duplicate right values
                    while (left < right && nums[right] == nums[right + 1]) right--;
                }
            }
        }

        return res;
    }
};

int main() {
    Solution sol;
    vector<int> nums = {-1, 0, 1, 2, -1, -4};
    vector<vector<int>> result = sol.threeSum(nums);

    for (auto triplet : result) {
        for (int num : triplet)
            cout << num << " ";
        cout << endl;
    }
}
```

---

## 🧾 Output

```
-1 -1 2
-1 0 1
```

---

## ⏱️ Time Complexity

* Sorting → `O(N log N)`
* Two-pointer search for each element → `O(N²)`
* **Overall:** `O(N²)`

---

## 💾 Space Complexity

* O(M) for storing the output, where M = number of triplets
* O(1) extra space (ignoring output)

---

## 🔑 Key Concepts

* **Two-pointer technique**
* **Sorting** to handle duplicates
* **Skipping duplicates** to ensure unique triplets
