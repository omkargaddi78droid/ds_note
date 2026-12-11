merge sort :


```cpp
void merge(vector<int>& a, int l, int mid, int r) {
    vector<int> temp;

    int i = l, j = mid + 1;

    // Merge two sorted halves
    while (i <= mid && j <= r) {
        if (a[i] <= a[j]) {
            temp.push_back(a[i++]);
        } else {
            temp.push_back(a[j++]);
        }
    }

    // Copy remaining elements
    while (i <= mid) {
        temp.push_back(a[i++]);
    }

    while (j <= r) {
        temp.push_back(a[j++]);
    }

    // Copy back to original array
    for (int k = 0; k < (int)temp.size(); k++) {
        a[l + k] = temp[k];
    }
}

// inplace
void merge(int l, int mid, int r, vector<int>& v) {
	int i = l;
	int j = mid + 1;

	while (i <= mid && j <= r) {
		if (v[i] <= v[j]) {
			i++;
		} else {
			int val = v[j];

			// Shift elements to the right
			for (int k = j; k > i; k--) {
				v[k] = v[k - 1];
			}

			v[i] = val;

			i++;
			mid++;
			j++;
		}
	}
}


void mergeSort(vector<int>& a, int l, int r) {
    if (l >= r) return;

    int mid = l + (r - l) / 2;

    mergeSort(a, l, mid);
    mergeSort(a, mid + 1, r);

    merge(a, l, mid, r);
}

int main() {
    int n;
    cin >> n;

    vector<int> a(n);
    for (int& x : a) cin >> x;

    mergeSort(a, 0, n - 1);

    for (int x : a) {
        cout << x << " ";
    }
    cout << '\n';

    return 0;
}

```

---
# Sort List

## Problem
Given the head of a singly linked list, sort the list in ascending order and return its head. The algorithm must achieve $O(n \log n)$ time complexity.

## Example
Input: head = [4,2,1,3]  
Output: [1,2,3,4]  
explaination: The unsorted linked list 4 -> 2 -> 1 -> 3 is rearranged into non-decreasing order 1 -> 2 -> 3 -> 4.

## Constraints
- The number of nodes in the list is in the range `[0, 5 * 10^4]`.
- `-10^5 <= Node.val <= 10^5`

## Approach
Apply top-down Merge Sort by recursively halving the linked list using the fast and slow pointer technique (`slow` moves 1 step, `fast` moves 2 steps). Sever the pointer before `slow` to divide the list into two disconnected sublists. Recursively sort both sublists until reaching lists of size 0 or 1, then merge them in linear time using a dummy node. This pattern works optimally because linked lists support $O(1)$ splits and merges without requiring extra contiguous memory allocations.

**Time:** O(n log n) | **Space:** O(log n)

## Code
```cpp
public:
    ListNode* sortList(ListNode* head) {
        // Base case: list with 0 or 1 node is already sorted
        if (!head || !head->next) {
            return head;
        }

        // Split the list into two halves using slow and fast pointers
        ListNode* prev = nullptr;
        ListNode* slow = head;
        ListNode* fast = head;

        while (fast && fast->next) {
            prev = slow;
            slow = slow->next;
            fast = fast->next->next;
        }

        // Disconnect the first half from the second half
        prev->next = nullptr;

        // Recursively sort both sublists
        ListNode* left = sortList(head);
        ListNode* right = sortList(slow);

        // Merge the two sorted halves
        return merge(left, right);
    }

private:
    ListNode* merge(ListNode* l1, ListNode* l2) {
        ListNode dummy(0);
        ListNode* tail = &dummy;

        // Splice smaller values into the merged list
        while (l1 && l2) {
            if (l1->val <= l2->val) {
                tail->next = l1;
                l1 = l1->next;
            } else {
                tail->next = l2;
                l2 = l2->next;
            }
            tail = tail->next;
        }

        // Attach remaining nodes
        tail->next = l1 ? l1 : l2;

        return dummy.next;
    }
};
```

---
## kadaens algo

```cpp
int kadaens(vector<int>& v) {
	int maxi = v[0], sum = v[0];
	for(int i = 1; i<v.size(); i++){
		if(sum < 0){
			sum = 0;
		}
		sum += v[i];
		maxi = max(maxi, sum);
	}
return maxi;
}
```

edge cases : [-1] -> expected = -1

[-2,1] -> expected = 1

---
# 3Sum:  not map solution do two pointer solution always. ⭐

## Problem

Given an integer array `nums`, find all unique triplets `[nums[i], nums[j], nums[k]]` such that `i`, `j`, and `k` are distinct and their sum is zero.
Return all unique triplets in any order.
## Example

```
Input: nums = [-1,0,1,2,-1,-4]

Output: [[-1,-1,2],[-1,0,1]]
```

**Constraints:**
- `3 <= nums.length <= 3000`
- `-105 <= nums[i] <= 105`
## Approach

Sort the array, then fix each element and use two pointers to find the remaining pair with sum equal to its negation. Move pointers based on the sum and skip duplicates to ensure unique triplets. Stop when the fixed element becomes positive.

Time: O(n²) | Space: O(log n) auxiliary, excluding output (sorting stack)

## Code

``` cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& v) {
        int n = v.size();
        vector<vector<int>> ans;

        sort(v.begin(), v.end());

/** 4 sum only the outer loop changes
	for(int i = 0; i<n - 3; i++){
		if(i > 0 && v[i] == v[i - 1])continue;
		
		for(int j = i + 1; j<n - 2; j++){
			if(j > i + 1 && v[j] == v[j - 1])continue;
			
			else everyting same as below....
		
		}
		
	}
**/
        for (int i = 0; i < n - 2; i++) {
            // Skip duplicate first elements
            if (i > 0 && v[i] == v[i - 1])
                continue;

            int l = i + 1;
            int r = n - 1;

            while (l < r) {
                long long sum = 1LL * v[i] + v[l] + v[r];

                if (sum == 0) {
                    ans.push_back({v[i], v[l], v[r]});

                    l++;
                    r--;

                    // Skip duplicate second elements
                    while (l < r && v[l] == v[l - 1])
                        l++;

                    // Skip duplicate third elements
                    while (l < r && v[r] == v[r + 1])
                        r--;
                }
                else if (sum < 0) {
                    l++;
                }
                else {
                    r--;
                }
            }
        }

        return ans;
    }
};
```

---

# Count of Interesting Subarrays

## Problem
Given a 0-indexed integer array `nums`, an integer `modulo`, and an integer `k`, find the number of subarrays that are "interesting". A subarray is interesting if the count of elements `nums[i]` within it satisfying `nums[i] % modulo == k` is itself congruent to `k` modulo `modulo` (`cnt % modulo == k`).


## ExampleA
Input: nums = [3,2,4], modulo = 2, k = 1
Output: 3
explaination: The elements satisfying nums[i] % 2 == 1 is just 3 (at index 0). The subarrays with cnt % 2 == 1 are [3], [3,2], and [3,2,4], each having cnt = 1.

## Constraints
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`
- `1 <= modulo <= 10^9`
- `0 <= k < modulo`

## Approach
Convert the problem into a prefix sum + hash map pattern by treating each valid element (`nums[i] % modulo == k`) as `1` and all other elements as `0`. Let `prefix` be the running count of valid elements modulo `modulo`. A subarray `(l, r]` is valid if `(prefix[r] - prefix[l]) % modulo == k`, which rearranges to `prefix[l] == (prefix[r] - k + modulo) % modulo`. As we iterate through the array, we maintain the frequency of each `prefix` value seen so far in an `unordered_map` and add the frequency of the target remainder at each step.

**Time:** O(N) | **Space:** O(min(N, modulo))

## Code
```cpp
class Solution {
public:
    long long countInterestingSubarrays(vector<int>& nums, int modulo, int k) {
        unordered_map<int, int> freq;
        freq[0] = 1; // Base case: empty prefix has a count of 0
        
        long long ans = 0;
        int prefix = 0;
        
        for (int x : nums) {
            // Increment running count if current element satisfies the condition
            if (x % modulo == k) {
                prefix = (prefix + 1) % modulo;
            }
            
            // Find the required previous prefix remainder
            int target = (prefix - k + modulo) % modulo;
            if (freq.count(target)) {
                ans += freq[target];
            }
            
            // Record the current prefix remainder in the map
            freq[prefix]++;
        }
        
        return ans;
    }
};
```

---

#  Construct Product Matrix

Given a 0-indexed 2D integer matrix `grid` of size `n * m`, return a 2D product matrix `p` of the same size where each element `p[i][j]` is equal to the product of all elements in `grid` except `grid[i][j]`, modulo `12345`.

Input: grid = [[1,2],[3,4]]
Output: [[24,12],[8,6]]
explaination: p[0][0] = 2 * 3 * 4 = 24, p[0][1] = 1 * 3 * 4 = 12, p[1][0] = 1 * 2 * 4 = 8, and p[1][1] = 1 * 2 * 3 = 6. All values taken modulo 12345 remain unchanged.

## Constraints
- `2 <= n * m <= 10^5`

## Approach
Since `12345` is not prime (`3 * 5 * 823`), modular division cannot be used directly. Instead, flatten the 2D matrix conceptually into a 1D sequence and apply the prefix and suffix product pattern (similar to "Product of Array Except Self"). In the first pass (bottom-right to top-left), store the running suffix product modulo `12345` directly in the output matrix `p`. In the second pass (top-left to bottom-right), multiply each cell in `p` by the running prefix product modulo `12345` using only a single auxiliary variable.

**Time:** O(N * M) | **Space:** O(1) (excluding the output matrix)

## Code
```cpp
class Solution {
public:
    vector<vector<int>> constructProductMatrix(vector<vector<int>>& grid) {
        int n = grid.size();
        int m = grid[0].size();
        const int MOD = 12345;
        
        vector<vector<int>> p(n, vector<int>(m));
        
        // Pass 1: Compute suffix products from bottom-right to top-left
        long long suffix = 1;
        for (int i = n - 1; i >= 0; i--) {
            for (int j = m - 1; j >= 0; j--) {
                p[i][j] = suffix;
                suffix = (suffix * grid[i][j]) % MOD;
            }
        }
        
        // Pass 2: Multiply by prefix products from top-left to bottom-right
        long long prefix = 1;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                p[i][j] = (p[i][j] * prefix) % MOD;
                prefix = (prefix * grid[i][j]) % MOD;
            }
        }
        
        return p;
    }
};
```

---
#  Maximum Good Subarray Sum

## Problem
Given a 0-indexed integer array `nums` of length `n` and a positive integer `k`, a subarray `nums[i..j]` is called "good" if the absolute difference between its first and last element is `k` (i.e., `|nums[i] - nums[j]| == k`). Return the maximum sum among all good subarrays, or `0` if none exist.


Input: nums = [1,2,3,4,5,6], k = 1
Output: 11
explaination: The absolute difference between the first and last element must be 1. The good subarrays are [1,2], [2,3], [3,4], [4,5], and [5,6]. The maximum sum among them is 5 + 6 = 11 for [5,6].

## Constraints
- `2 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `1 <= k <= 10^9`

## Approach
Use a running prefix sum combined with a hash map to find the maximum subarray sum in a single pass. For a subarray `[i..j]` ending at index `j`, its sum `prefix[j + 1] - prefix[i]` is maximized when `prefix[i]` (the sum of elements strictly before `nums[i]`) is minimized. Thus, our hash map stores the minimum prefix sum seen immediately before each distinct value `nums[i]`. At each element `nums[j]`, we check if `nums[j] - k` or `nums[j] + k` exists in the map, update the global maximum sum, and then record or minimize the prefix sum prior to `nums[j]`.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    long long maximumSubarraySum(vector<int>& nums, int k) {
        // Maps element value `x` to the minimum prefix sum seen strictly before `x`
        unordered_map<int, long long> min_prefix;
        long long current_sum = 0;
        long long max_sum = LLONG_MIN;
        
        for (int x : nums) {
            // Check if a valid starting element (x - k) was seen previously
            if (min_prefix.count(x - k)) {
                max_sum = max(max_sum, current_sum + x - min_prefix[x - k]);
            }
            // Check if a valid starting element (x + k) was seen previously
            if (min_prefix.count(x + k)) {
                max_sum = max(max_sum, current_sum + x - min_prefix[x + k]);
            }
            
            // Record the minimum prefix sum prior to the current element x
            if (!min_prefix.count(x) || current_sum < min_prefix[x]) {
                min_prefix[x] = current_sum;
            }
            
            // Advance running prefix sum
            current_sum += x;
        }
        
        return max_sum == LLONG_MIN ? 0 : max_sum;
    }
};
```

---

#  Split Array with Equal Sum

## Problem
Given an integer array `nums` of length `n`, return `true` if there is a triplet `(i, j, k)` such that `0 < i`, `i + 1 < j`, `j + 1 < k < n - 1` and the sums of the four resulting subarrays `(0, i - 1)`, `(i + 1, j - 1)`, `(j + 1, k - 1)`, and `(k + 1, n - 1)` are all equal.

Input: nums = [1,2,1,2,1,2,1]
Output: true
explaination: Choosing i = 1, j = 3, k = 5 splits the array into subarrays (0, 0), (2, 2), (4, 4), and (6, 6), each having a sum of 1.

## Constraints
- `n == nums.length`
- `1 <= n <= 2000`
- `-10^6 <= nums[i] <= 10^6`

## Approach
Precompute a prefix sum array to evaluate any subarray sum in $O(1)$ time. Instead of iterating over `(i, j, k)` sequentially in $O(N^3)$, fix the middle split index `j` first, which decouples the left choice `i` and the right choice `k` into two independent loops. For a fixed `j`, iterate through all valid `i` on the left; if the first two subarrays `(0, i - 1)` and `(i + 1, j - 1)` have equal sums, insert that sum into an `unordered_set`. Then iterate through all valid `k` on the right; if the last two subarrays `(j + 1, k - 1)` and `(k + 1, n - 1)` are equal and their sum exists in the set, return `true`.

**Time:** O(N^2) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    bool splitArray(vector<int>& nums) {
        int n = nums.size();
        if (n < 7) return false;
        
        // Precompute prefix sums for O(1) range sum queries
        vector<int> prefix(n);
        prefix[0] = nums[0];
        for (int i = 1; i < n; i++) {
            prefix[i] = prefix[i - 1] + nums[i];
        }
        
        // Fix the middle cut index j
        for (int j = 3; j < n - 3; j++) {
            unordered_set<int> seen_sums;
            
            // Find valid left cut i and record equal subarray sums
            for (int i = 1; i < j - 1; i++) {
                int sum1 = prefix[i - 1];
                int sum2 = prefix[j - 1] - prefix[i];
                if (sum1 == sum2) {
                    seen_sums.insert(sum1);
                }
            }
            
            // If no valid i was found for this j, skip checking k
            if (seen_sums.empty()) continue;
            
            // Find valid right cut k and check if its equal sum matches a left sum
            for (int k = j + 2; k < n - 1; k++) {
                int sum3 = prefix[k - 1] - prefix[j];
                int sum4 = prefix[n - 1] - prefix[k];
                if (sum3 == sum4 && seen_sums.count(sum3)) {
                    return true;
                }
            }
        }
        
        return false;
    }
};
```

---

# Maximum Product of First and Last Elements of a Subsequence

## Problem
Given an integer array `nums` and an integer `m`, return the maximum product of the first and last elements of any subsequence of `nums` having size `m`. Note that if `m == 1`, the first and last elements of the subsequence are the same element.

Input: nums = [1,3,-5,5,6,-4], m = 3
Output: 20
explaination: The subsequence [-5, 6, -4] of size 3 has the first element -5 and the last element -4, giving the maximum possible product (-5) * (-4) = 20.

## Constraints
- `1 <= nums.length <= 10^5`
- `-10^5 <= nums[i] <= 10^5`
- `1 <= m <= nums.length`

## Approach
For any subsequence of size `m`, if we fix the last element at index `i` (where `i >= m - 1`), the first element can be chosen from any index `j` such that `0 <= j <= i - m + 1` (since any `m - 2` elements strictly between `j` and `i` will form a valid subsequence of length `m`). Because elements can be either positive or negative, the maximum product with `nums[i]` will always be achieved by multiplying `nums[i]` with either the minimum or the maximum value in the prefix `nums[0 ... i - m + 1]`. We can iterate `i` from `m - 1` to `n - 1`, maintaining the running minimum and maximum of `nums[i - m + 1]` in $O(1)$ space and updating the global maximum product at each step.

**Time:** O(N) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    long long maximumProduct(vector<int>& nums, int m) {
        long long max_prod = LLONG_MIN;
        long long min_first = LLONG_MAX;
        long long max_first = LLONG_MIN;
        
        int n = nums.size();
        for (int i = m - 1; i < n; i++) {
            // Include the newly eligible first element at index (i - m + 1)
            long long first_candidate = nums[i - m + 1];
            min_first = min(min_first, first_candidate);
            max_first = max(max_first, first_candidate);
            
            // Current element acts as the last element of the subsequence
            long long last_val = nums[i];
            
            // Multiply with both extremes to handle negative values properly
            max_prod = max({max_prod, last_val * min_first, last_val * max_first});
        }
        
        return max_prod;
    }
};
```

---
# Maximum Product Subarray

## Problem
Given an integer array `nums`, find a contiguous non-empty subarray with the largest product.

Return the maximum possible product.
## Example

```
Input: nums = [2,3,-2,4]
Output: 6
```

**Constraints:**
- `1 <= nums.length <= 2 * 104`
- `-10 <= nums[i] <= 10`
## Approach
Use **Dynamic Programming** to track the maximum and minimum product ending at each index, since multiplying by a negative number can swap their roles. For each element, update both using the current value, previous maximum, and previous minimum. Maintain the global maximum.

**Time:** O(n) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    int maxProduct(vector<int>& nums) {
        int mx = nums[0];
        int mn = nums[0];
        int ans = nums[0];

        for (int i = 1; i < nums.size(); i++) {
            int x = nums[i];

            // A negative number swaps max and min roles.
            if (x < 0) {
                swap(mx, mn);
            }

            mx = max(x, mx * x);
            mn = min(x, mn * x);

            ans = max(ans, mx);
        }

        return ans;
    }
};
```

---
#  Increment Submatrices by One

## Problem
Given a positive integer `n` representing an initially all-zero `n x n` matrix `mat`, and a 2D array `queries`. For each query `[row1, col1, row2, col2]`, increment every element in the submatrix with top-left corner `(row1, col1)` and bottom-right corner `(row2, col2)` by `1`. Return the final matrix `mat` after processing all queries.


Input: n = 3, queries = [[1,1,2,2],[0,0,1,1]]
Output: [[1,1,0],[1,2,1],[0,1,1]]
![[Pasted image 20261113114552.png]]
explaination: In the first query, we add 1 to the bottom-right 2x2 submatrix. In the second query, we add 1 to the top-left 2x2 submatrix. Cell (1, 1) overlaps in both queries and becomes 2.

## Constraints
- `1 <= n <= 500`
- `1 <= queries.length <= 10^4`

## Approach
Use a 2D Difference Array to apply each submatrix range update in $O(1)$ time instead of iterating over the submatrix elements. For a query `[r1, c1, r2, c2]`, we increment `(r1, c1)` by `1`, decrement `(r1, c2 + 1)` and `(r2 + 1, c1)` by `1` to stop the effect outside the boundaries, and increment `(r2 + 1, c2 + 1)` by `1` to compensate for the double subtraction in the overlapping bottom-right region. After applying all query markers, compute the 2D prefix sum in-place across the matrix to reconstruct the final cell values in a single $O(N^2)$ pass.

**Time:** O(N^2 + Q) | **Space:** O(1) (excluding the output matrix)

## Code
```cpp
class Solution {
public:
    vector<vector<int>> rangeAddQueries(int n, vector<vector<int>>& queries) {
        vector<vector<int>> mat(n, vector<int>(n, 0));
        
        // Apply 2D difference array updates in O(1) per query
        for (const auto& q : queries) {
            int r1 = q[0], c1 = q[1], r2 = q[2], c2 = q[3];
            
            mat[r1][c1] += 1;
            if (c2 + 1 < n) mat[r1][c2 + 1] -= 1;
            if (r2 + 1 < n) mat[r2 + 1][c1] -= 1;
            if (r2 + 1 < n && c2 + 1 < n) mat[r2 + 1][c2 + 1] += 1;
        }
        
        // Compute 2D prefix sums in-place to reconstruct the final matrix
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (i > 0) mat[i][j] += mat[i - 1][j];
                if (j > 0) mat[i][j] += mat[i][j - 1];
                if (i > 0 && j > 0) mat[i][j] -= mat[i - 1][j - 1];
            }
        }
        
        return mat;
    }
};
```


---
# Merge Sort for Counting Pairs

### Core Idea

Merge sort can do more than just sort an array.  
**During the merge step, it can count how many elements from the left half and right half satisfy a condition.**

The key reason:

> Both halves are already sorted, so we can count valid pairs using two pointers in **O(n)** instead of checking all pairs in **O(n²)**.

---

## 493. Reverse Pairs

A reverse pair is:

$$
i<j \quad\text{and}\quad  nums[i] > 2 \times nums[j] 
$$
Naive approach:

```cpp
for every i
    for every j > i
        check nums[i] > 2*nums[j]
```

Time: **O(n²)** → TLE for large `n`.

### Merge Sort Approach

Split:

```text
[ left half | right half ]
```

After recursively sorting both halves:

```text
Left  = sorted
Right = sorted
```

Now count cross-half reverse pairs:

```text
i = start of left
j = start of right

for every i:
    while j <= right && nums[i] > 2LL * nums[j]:
        j++

    count += j - mid - 1
```

Why?

Because the right half is sorted.

If:

```text
nums[i] > 2 * nums[j]
```

holds for some `j`, then it also holds for every element **before `j`**.
So one pointer can count many pairs at once.

Then perform the **normal merge** of the two sorted halves.

### Complexity

```text
Divide        → O(log n) levels
Each level   → O(n) counting + merging

Total        → O(n log n)
Space        → O(n)
```

---
# The General Pattern
Whenever a problem asks:

> **Count pairs `(i, j)` satisfying some inequality**

and the condition can be checked efficiently between two **sorted halves**, think:
```text
Divide
 ↓
Sort left + right recursively
 ↓
Count valid cross-half pairs using two pointers
 ↓
Merge
```
The important transformation is:

```text
O(n²) pair checking
        ↓
sorted halves
        ↓
two-pointer counting
        ↓
O(n log n)
```

---
# Template to Remember
```cpp
solve(l, r) {
    if (l >= r) return;

    mid = (l + r) / 2;

    solve(l, mid);
    solve(mid + 1, r);

    // Count cross pairs
    j = mid + 1;

    for (i = l; i <= mid; i++) {
        while (j <= r && condition(a[i], a[j])) {
            j++;
        }

        count += j - (mid + 1);
    }

    // Normal merge
    merge(l, mid, r);
}
```

The **condition** changes from problem to problem.

---


# Reverse Pairs

## Problem
Given an integer array `nums`, count pairs `(i, j)` such that `i < j` and `nums[i] > 2 * nums[j]`.

Return the total number of reverse pairs.
## Example

```
Input: nums = [1,3,2,3,1]
Output: 2
```
## Approach
Use **Merge Sort** to count reverse pairs while merging two sorted halves. For each element in the left half, use a monotonic pointer to count right-half elements satisfying `nums[i] > 2 * nums[j]`. Then merge both halves in sorted order.

Use `long long` for multiplication to prevent integer overflow.

**Time:** O(n log n) | **Space:** O(n)

# Count of Smaller Numbers After Self
## Problem
Given an integer array `nums`, return an array `answer` where `answer[i]` is the number of elements strictly smaller than `nums[i]` that appear to its right.

## Example

```
Input: nums = [5,2,6,1]
Output: [2,1,1,0]
```

## Approach
Use **Merge Sort** while maintaining original indices. During merging, when an element from the right half is smaller than an element from the left half, it contributes to the count of smaller elements to its right. Track these contributions using a counter and add them to the corresponding original indices.

**Time:** O(n log n) | **Space:** O(n)

#  Count of Range Sum

## Problem
Given an integer array `nums` and two integers `lower` and `upper`, count the subarrays whose sum lies in the inclusive range `[lower, upper]`.

The range sum `S(i, j)` is the sum of elements from index `i` to `j`, where `i <= j`.

## Example

```
Input: nums = [-2,5,-1], lower = -2, upper = 2
Output: 3
```

## Approach
Use **Merge Sort + Prefix Sums**. A subarray sum is `prefix[j] - prefix[i]`, so count pairs satisfying `lower <= prefix[j] - prefix[i] <= upper`. During merging, for each left prefix, use two monotonic pointers to count valid right prefixes in the range `[prefix[i] + lower, prefix[i] + upper]`, then merge the halves in sorted order.

**Time:** O(n log n) | **Space:** O(n)

## Code
```cpp
class Solution {
    int ans = 0;
	vector<int>ans2;
    void merge(int l, int m, int r, vector<int>& v) {
        int j = m + 1;

        // Count reverse pairs across the two sorted halves.
        for (int i = l; i <= m; i++) {
            while (j <= r && 1LL * v[i] > 2LL * v[j]) {
                j++;
            }
            ans += j - (m + 1);
        }
			
		// Count of Smaller Numbers After Self
		vector<pair<int,int>>u; // pair of value and index this is the only difference from above else everything same.
	    int j = m + 1;
        for(int i = l; i<=m; i++){
            while(j <= r && v[j].first < v[i].first)j++;
            ans2[v[i].second] += j - (m + 1);
        }
        
		// Count valid range sums across the two sorted halves. what we do is dp the merge sort on ther prefix array instead of normal array dont care if it i already sorted.
        for (int i = l; i <= m; i++) {
            while (low <= r &&
                   prefix[low] - prefix[i] < lower) {
                low++;
            }

            while (high <= r &&
                   prefix[high] - prefix[i] <= upper) {
                high++;
            }

            ans += high - low;
        }

        // Merge the two sorted halves.
        vector<int> temp;
        int i = l;
        j = m + 1;

        while (i <= m && j <= r) {
            if (v[i] <= v[j]) {
                temp.push_back(v[i++]);
            } else {
                temp.push_back(v[j++]);
            }
        }

        while (i <= m) temp.push_back(v[i++]);
        while (j <= r) temp.push_back(v[j++]);

        for (int k = l; k <= r; k++) {
            v[k] = temp[k - l];
        }
    }

    void mergeSort(int l, int r, vector<int>& v) {
        if (l >= r) return;

        int m = l + (r - l) / 2;

        mergeSort(l, m, v);
        mergeSort(m + 1, r, v);
        merge(l, m, r, v);
    }

public:
    int reversePairs(vector<int>& nums) {
        ans = 0;
        mergeSort(0, nums.size() - 1, nums);
        return ans;
    }
};
```

---
# 33. Search in Rotated Sorted Array
## Problem
Given a rotated sorted array `nums` containing distinct integers and a target, return the index of the target if it exists; otherwise, return `-1`.

The array must be searched in O(log n) time.
## Example

```
Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4
```
**Constraints:**
- `1 <= nums.length <= 5000`
- `-104 <= nums[i] <= 104`
- All values of `nums` are **unique**.`

## Approach
Use **Modified Binary Search**. At each step, at least one half of the array is sorted. Identify the sorted half and check whether the target lies within its range. Continue searching in the appropriate half.

**Time:** O(log n) | **Space:** O(1)

#  Search in Rotated Sorted Array II

## Problem
Given a rotated sorted array `nums` that may contain duplicates and a target, return `true` if the target exists; otherwise, return `false`.

## Example

```
Input: nums = [2,5,6,0,0,1,2], target = 0
Output: true
```

**Constraints:**
- `1 <= nums.length <= 5000`
- `-104 <= nums[i] <= 104`
## Approach
Use **Modified Binary Search**. If the middle element equals the target, return `true`. If the left, middle, and right elements are equal, shrink both boundaries to handle duplicates. Otherwise, identify the sorted half and continue searching in the half that may contain the target.

**Time:** O(log n) average, O(n) worst case | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int l = 0, r = nums.size() - 1;

        while (l <= r) {
            int m = l + (r - l) / 2;

            if (nums[m] == target) {
                return m;
            }
            
             // Duplicates make the sorted half ambiguous. just need to add this for duplicate elements. time complextity remains the same.
            if (nums[l] == nums[m] && nums[m] == nums[r]) {
                l++;
                r--;
            }

            // Left half is sorted.
            if (nums[l] <= nums[m]) {
                if (nums[l] <= target && target < nums[m]) {
                    r = m - 1;
                } else {
                    l = m + 1;
                }
            }
            // Right half is sorted.
            else {
                if (nums[m] < target && target <= nums[r]) {
                    l = m + 1;
                } else {
                    r = m - 1;
                }
            }
        }

        return -1;
    }
};
```


edge case : [1,1,1,1,1,1,1,1,1,0,1,1,1,1,1]
// use the l++ and r-- method


one Note: Compare the middle element with the rightmost element, not the leftmost, to consistently determine which side contains the minimum in case of uniques elements. also applies for question which requries to find the minimum in roated sorted array with no duplicates.


---
#  Find Minimum in Rotated Sorted Array

## Problem
Given a sorted rotated array `nums` of unique elements of length `n`, return the minimum element of this array. The algorithm must run in `O(log n)` time.

Input: nums = [3,4,5,1,2]
Output: 1
explaination: The original array was [1,2,3,4,5] rotated 3 times. The minimum element is 1.

## Constraints
- `1 <= n <= 5000`
- All the integers of `nums` are unique.

## Approach
A rotated sorted array consists of two sorted subarrays where every element in the left subarray is strictly greater than every element in the right subarray, and the minimum element is the first element of the right subarray. Using binary search, we compare the middle element `nums[mid]` with the rightmost element `nums[right]` of the current search range. If `nums[mid] > nums[right]`, the pivot (minimum) must lie strictly to the right of `mid`, so we set `left = mid + 1`. Otherwise, `nums[mid] <= nums[right]` means `mid` is in the right sorted half and could be the minimum itself, so we narrow the search to `right = mid` until `left == right`.

**Time:** O(log N) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    int findMin(vector<int>& nums) {
        int left = 0;
        int right = nums.size() - 1;
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            // Minimum must be in the right half strictly after mid
            if (nums[mid] > nums[right]) {
                left = mid + 1;
            } 
            // Minimum is either at mid or in the left half
            else {
                right = mid;
            }
        }
        
        return nums[left];
    }
};
```

---
# General Binary Search Midpoint Rule

The choice of midpoint depends on how you update `l` and `r`.
## 1. When keeping `m`
If the update is:
```cpp
r = m;
```
use the **lower midpoint**:

```cpp
int m = l + (r - l) / 2;
```
Because `m < r`, so `r = m` always shrinks the search range.
and keep l < r in while loop.

---

If the update is:
```cpp
l = m;
```
use the **upper midpoint**:
```cpp
int m = l + (r - l + 1) / 2;
```
Because the lower midpoint can give `m == l`, causing:
```cpp
l = m;
```
to make **no progress** and potentially create an infinite loop.
and keep l < r in while loop.

## 2. When discarding `m`
If the update is:
```cpp
l = m + 1;
```
and
```cpp
r = m - 1;
```
the **lower midpoint** is normally sufficient:
```cpp
int m = l + (r - l) / 2;
```
Since `m` is explicitly removed from the search range, the interval always shrinks.
The goal is always the same: **every iteration must strictly shrink `[l, r]`.**

```text
IMP: 
Access m - 1
→ ensure m >= 1
→ upper midpoint can guarantee this when l < r

Access m + 1
→ ensure m < n-1
→ lower midpoint can guarantee this when searching [l,r]

```

IMP2: from sqrt problem -> 
- Find the maximum valid value → use upper midpoint and keep `m` when valid (floor of sqrt).
- Find the minimum valid value → use lower midpoint and keep `m` when valid (ceil of sqrt).
---
## Know when to use `while(l < r)` vs `while(l <= r)`

### `while(l <= r)`

Usually used when searching for an exact element:

```cpp
while(l <= r){
    int m = l + (r - l) / 2;

    if(nums[m] == target)
        return m;
    else if(nums[m] < target)
        l = m + 1;
    else
        r = m - 1;
}
```
Here `m` is completely resolved every iteration.
### `while(l < r)`
Usually used when finding a boundary / minimum / maximum / final candidate:
```cpp
while(l < r){
    ...
}
```
At the end:

```text
l == r
```
and that single position is the answer.

---
## Binary Search: Equality vs. Inequality
General rule: In binary search, avoid using `==` as the main condition when searching for a boundary. Use `<=` or `>=` depending on the required boundary and the midpoint.
### 1. Lower Midpoint — First Valid / Lower Bound

```cpp
int m = l + (r - l) / 2;

if (condition(m)) {
    r = m;       // Keep m
} else {
    l = m + 1;
}
```

- Finds the first position where `condition(m)` is true.
- Use when searching for the minimum valid answer.
- Typically uses `>=` or `<=` in the condition, depending on the problem. 
- IMP: Keep the <= or >= the equal to such that l = m or r = m will be used not l = m + 1 or r = m - 1.
### 2. Upper Midpoint — Last Valid / Upper Bound

```cpp
int m = l + (r - l + 1) / 2;

if (condition(m)) {
    l = m;       // Keep m
} else {
    r = m - 1;
}
```

- Finds the last position where `condition(m)` is true.
- Use when searching for the maximum valid answer.
### 3. Why avoid `==`?

A binary search boundary usually depends on whether a value is valid or invalid, not whether it exactly equals the answer.

For example, in Kth Missing Positive:

```cpp
if (m - x >= k)
    r = m;
else
    l = m + 1;
```

This finds the first number with at least `k` missing positives.

---
# Median of Two Sorted Arrays 
## Problem
Given two sorted arrays `nums1` and `nums2`, return the median of the combined sorted array.

- If the total number of elements is odd, the median is the middle element.
- If it is even, the median is the average of the two middle elements.

**Constraint:** The solution must run in `O(log(m + n))` time or better, so merging the arrays is not allowed.

## Core Idea

Instead of merging the arrays, divide them into a **left half** and a **right half** using a cut in each array.

A correct partition must satisfy:
1. The left half contains `(n + m + 1) / 2` elements.
2. Every element in the left half is `<=` every element in the right half.

Because each input array is already sorted, we only need to check the four boundary values around the cuts.![[WhatsApp Image 2026-09-19 at 3.41.47 PM.jpeg|564]]


![[WhatsApp Image 2026-09-19 at 3.41.47 PM (1).jpeg|566]]

Let:

- `left1`: last element on the left side of `nums1`
- `right1`: first element on the right side of `nums1`
- `left2`: last element on the left side of `nums2`
- `right2`: first element on the right side of `nums2`
A partition is valid exactly when:
```cpp
left1 <= right2 && left2 <= right1
```
For a valid partition:
- **Odd total:** median = `max(left1, left2)`
- **Even total:** median = `(max(left1, left2) + min(right1, right2)) / 2.0`

## Why the Left Half Has `(n + m + 1) / 2` Elements

Let `total = n + m`.
```cpp
int leftSize = (n + m + 1) / 2;
```
Integer division makes the left side contain:
- `total / 2` elements when `total` is even
- `total / 2 + 1` elements when `total` is odd

This ensures that for an odd total, the median is the largest value on the left.

## Binary Search on the Smaller Array
Always binary search the smaller array. Swap the arrays if necessary:
```cpp
if (nums1.size() > nums2.size())
    return findMedianSortedArrays(nums2, nums1);
```
Let `cut1` be the number of elements taken from `nums1` for the left half.
The other cut is determined by the required left-half size:
```cpp
cut2 = leftSize - cut1;
```
##  Handling Array Boundaries
A cut may leave one side empty. Avoid invalid indexing with sentinels:

```cpp
int left1  = (cut1 == 0) ? INT_MIN : nums1[cut1 - 1];
int right1 = (cut1 == n) ? INT_MAX : nums1[cut1];

int left2  = (cut2 == 0) ? INT_MIN : nums2[cut2 - 1];
int right2 = (cut2 == m) ? INT_MAX : nums2[cut2];
```
- `INT_MIN` represents a missing left boundary.
- `INT_MAX` represents a missing right boundary.
## Binary Search Direction
Check the partition conditions:
```cpp
if (left1 <= right2 && left2 <= right1) {
    // Valid partition
}
else if (left1 > right2) {
    r = cut1 - 1;  // Too many nums1 elements on the left
}
else {
    l = cut1 + 1;  // Too few nums1 elements on the left
}
```
### Why these moves?
- If `left1 > right2`, an element from the left of `nums1` is too large to be on the left while `right2` is on the right. Reduce `cut1`.
- Otherwise, the invalid condition is `left2 > right1`. The left side of `nums2` has an element too large for the current right side of `nums1`, so increase `cut1`. This decreases `cut2`.
As `cut1` increases, `cut2` decreases. Since both arrays are sorted, the boundary values move monotonically, allowing binary search.
## Code:

```cpp
class Solution {
public:
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        if (nums1.size() > nums2.size())
            return findMedianSortedArrays(nums2, nums1);

        int n = nums1.size();
        int m = nums2.size();

        int leftSize = (n + m + 1) / 2;
        int l = 0, r = n;

        while (l <= r) {
            int cut1 = l + (r - l) / 2;
            int cut2 = leftSize - cut1;

            int left1  = (cut1 == 0) ? INT_MIN : nums1[cut1 - 1];
            int right1 = (cut1 == n) ? INT_MAX : nums1[cut1];

            int left2  = (cut2 == 0) ? INT_MIN : nums2[cut2 - 1];
            int right2 = (cut2 == m) ? INT_MAX : nums2[cut2];

            if (left1 <= right2 && left2 <= right1) {
                if ((n + m) % 2 == 1)
                    return max(left1, left2);

                return ((long long)max(left1, left2) +
                        min(right1, right2)) / 2.0;
            }
            else if (left1 > right2) {
                r = cut1 - 1;
            }
            else {
                l = cut1 + 1;
            }
        }

        return 0.0; // Unreachable for valid input
    }
};
```
## Edge Cases
- **One array is empty:** Sentinels make the median come from the non-empty array.
- **One array is much smaller:** Binary search still runs only on the smaller array.
- **Duplicate values:** The `<=` partition checks correctly allow duplicates.
**Remember:** Binary search the *partition position*, not the median value.

---

#  Find a Peak Element II

## Problem
Given an `m x n` matrix where adjacent cells have different values, find any peak element.
A peak is an element strictly greater than its four adjacent neighbors (up, down, left, right). Treat out-of-bound neighbors as negative infinity.
Return the position `[row, col]` of any peak.

## Example
```text
Input: mat = [[1,4],[3,2]]

Output: [0,1]
```
## Approach
Apply **binary search on columns**. For each middle column, find its maximum element. Since it is greater than its vertical neighbors, it is a peak if it is also greater than its horizontal neighbors.

If the left neighbor is greater, search the left half; otherwise, search the right half. This works because a larger horizontal neighbor guarantees a peak exists in that direction.

**Time:** O( nlog m) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    vector<int> findPeakGrid(vector<vector<int>>& mat) {
        int m = mat.size();
        int n = mat[0].size();

        int l = 0, r = n - 1;

        while (l <= r) {
            int mid = l + (r - l) / 2;

            // Find the maximum element in the middle column.
            int row = 0;

            for (int i = 1; i < m; i++) {
                if (mat[i][mid] > mat[row][mid]) {
                    row = i;
                }
            }

            int left = (mid > 0) ? mat[row][mid - 1] : -1;
            int right = (mid + 1 < n) ? mat[row][mid + 1] : -1;

            // The maximum in this column is a peak.
            if (mat[row][mid] > left &&
                mat[row][mid] > right) {
                return {row, mid};
            }

            // A larger left neighbor guarantees a peak on the left.
            if (left > mat[row][mid]) {
                r = mid - 1;
            } else {
                l = mid + 1;
            }
        }

        return {-1, -1};
    }
};
```

---


# Search a 2D Matrix II

## Problem
Given an `m x n` matrix where each row is sorted in ascending order from left to right and each column from top to bottom, determine whether a target exists in the matrix.

Return `true` if found, otherwise `false`.
## Example

```text
Input: matrix = [[1,4,7,11,15],
                 [2,5,8,12,19],
                 [3,6,9,16,22],
                 [10,13,14,17,24],
                 [18,21,23,26,30]],
       target = 5

Output: true
```

## Approach
Start from the **top-right corner** `(0, n-1)`.

- If `matrix[row][col] == target`, return `true`.
- If `matrix[row][col] > target`, move left because all elements below are even larger.
- If `matrix[row][col] < target`, move down because all elements to the left are even smaller.

**Why only top-right or bottom-left?**

These corners allow us to eliminate an entire row or column with every comparison:

- **Top-right:** Moving left decreases values; moving down increases values.
- **Bottom-left:** Moving up decreases values; moving right increases values.
- 
At the top-left, both right and down increase values. At the bottom-right, both left and up decrease values. Therefore, neither allows us to determine a unique direction based on one comparison.

**Time:** O(m + n) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        int m = matrix.size();
        int n = matrix[0].size();

        int row = 0, col = n - 1;

        while (row < m && col >= 0) {
            int val = matrix[row][col];

            if (val == target) {
                return true;
            }
            else if (val > target) {
                col--;  // Eliminate current column
            }
            else {
                row++;  // Eliminate current row
            }
        }

        return false;
    }
};
```

---

# Binary search with decimal  👾👾👾👾

# Count Number of Substrings

## Problem
Given a string `s` and a positive integer `k`, return the number of substrings containing exactly `k` distinct characters.
## Example
```text
Input: s = "pqpqs", k = 2

Output: 7
```
## Approach
Use a sliding window to count substrings with **at most `k` distinct characters**. The number of substrings with exactly `k` distinct characters is:

`atMost(k) - atMost(k - 1)`

For each right endpoint, shrink the window until it contains at most `k` distinct characters. Then, `right - left + 1` gives the number of valid substrings ending at `right`.

**Time:** O(n) | **Space:** O(Σ), where Σ is the character set size.
## Code
```cpp
class Solution {
public:
    long long atMostK(string& s, int k) {
        if (k < 0) return 0;

        vector<int> freq(256, 0);
        int left = 0, distinct = 0;
        long long count = 0;

        for (int right = 0; right < s.size(); right++) {
            if (freq[(unsigned char)s[right]]++ == 0)
                distinct++;

            while (distinct > k) {
                if (--freq[(unsigned char)s[left]] == 0)
                    distinct--;
                left++;
            }

            count += right - left + 1;
        }

        return count;
    }

    long long countSubstr(string& s, int k) {
        return atMostK(s, k) - atMostK(s, k - 1);
    }
};
```

---

# Subarray Sums Divisible by K ⭐

## Problem
Given an integer array `nums` and an integer `k`, return the number of non-empty subarrays whose sum is divisible by `k`.
## Example

```text
Input: nums = [4,5,0,-2,-3,1], k = 5

Output: 7
```

## Approach

Use **prefix sums and a frequency array** to count subarrays with equal prefix-sum remainders modulo `k`.

If two prefix sums have the same remainder, their difference is divisible by `k`. Maintain the frequency of each remainder and add it to the answer whenever it occurs again. Normalize negative remainders to the range `[0, k-1]`.

## Concept: Prefix Sum + Remainder Frequency 
Count subarrays whose sum is divisible by `k` using **prefix sums and remainder frequencies**
## Key Insight

Let `prefix[i]` be the sum of elements from index `0` to `i`.

The sum of subarray `[l, r]` is:

```cpp
sum(l, r) = prefix[r] - prefix[l - 1];
```
For this sum to be divisible by `k`:

```cpp
(prefix[r] - prefix[l - 1]) % k == 0
```

Therefore:

```cpp
prefix[r] % k == prefix[l - 1] % k
```


**Time:** O(n) | **Space:** O(k)

## Code

```cpp
class Solution {
public:
    int subarraysDivByK(vector<int>& nums, int k) {
        vector<int> freq(k, 0);

        freq[0] = 1;

        int prefix = 0;
        int ans = 0;

        for (int x : nums) {
            prefix = (prefix + x) % k;

            // Normalize negative remainders.
            if (prefix < 0) {
                prefix += k;
            }

            // Count previous prefix sums with the same remainder.
            ans += freq[prefix];

            freq[prefix]++;
        }

        return ans;
    }
};
```

---

# Count of Interesting Subarrays

## Problem
Given an integer array `nums` and integers `modulo` and `k`, count non-empty subarrays in which the number of elements satisfying `nums[i] % modulo == k` has remainder `k` when divided by `modulo`.
## Approach

### 1. Transform the Array
Convert each element into `1` if it satisfies the condition, otherwise `0`.
```cpp
a[i] = (nums[i] % modulo == k);
```
Now, the problem becomes counting subarrays whose sum modulo `modulo` equals `k`.

### 2. Use prefix sum
![[Pasted image 20260919232618.png]]
## Code

```cpp
class Solution {
public:
    long long countInterestingSubarrays(
        vector<int>& nums, int modulo, int k
    ) {
        unordered_map<int, long long> freq;

        // Empty prefix.
        freq[0] = 1;

        int prefix = 0;
        long long ans = 0;

        for (int x : nums) {
            // Count qualifying elements.
            prefix += (x % modulo == k);

            int rem = prefix % modulo;

            // Required previous prefix remainder. my mistake was here i was unaware of this need and importaance of equation formation.
            int need = (rem - k + modulo) % modulo;

            // Count valid subarrays ending here.
            ans += freq[need];

            // Store current prefix remainder.
            freq[rem]++;
        }

        return ans;
    }
};
```

**Time:** O(n) expected | **Space:** O(min(n, modulo)) expected

---
# Continuous Subarray Sum

## Problem

Given an integer array `nums` and an integer `k`, determine whether there exists a contiguous subarray of length at least 2 whose sum is a multiple of `k`.

Return `true` if such a subarray exists; otherwise, return `false`.

// only difference is here we care about index. 
## Example

```
Input: nums = [23,2,4,6,7], k = 6
Output: true

Explanation: The subarray [2,4] has sum 6,
which is a multiple of 6.
```
## Approach
Maintain a running prefix sum modulo `k` and store the first index of each remainder in a hash map. If the same remainder appears again at least two indices apart, the subarray sum between them is divisible by `k`. Store only the first occurrence to maximize the subarray length.

Time: O(n) | Space: O(min(n, k))
## Code


```cpp
class Solution {
public:
    bool checkSubarraySum(vector<int>& nums, int k) {
        unordered_map<int, vector<int>> mp;
        mp[0].push_back(-1); // Empty prefix my mistake is here we do this because here the index matter not the values

        int sum = 0;

        for (int i = 0; i < nums.size(); i++) {
            sum = (sum + nums[i]) % k;
			// Can form as the ditance is always greate than 2
			if(mp[sum].size() > 1)return true;
			
			// check the latest index is atleast 2 distance	
			if(mp[sum].size() == 1){
				if(i - mp[sum].back() >= 2){
					return true;
				}
			}
			mp[sum].push_back(i);
        }

        return false;
    }
};
```

---

# Minimum Operations to Reduce X to Zero

## Problem
Given an integer array `nums` and an integer `x`, remove elements from either the beginning or the end of the array until their sum equals `x`.
Return the minimum number of operations required, or `-1` if it is impossible.

## Example

```
Input: nums = [1,1,4,2,3], x = 5

Output: 2
```
## Approach

Concatenate the array with itself to represent suffix and prefix elements as a contiguous subarray crossing the boundary. Use a sliding window to find the shortest subarray with sum `x`, ensuring it crosses the boundary and has length at most `n`. Since all elements are positive, the window can be maintained in O(n) time.

Time: O(n) | Space: O(n)

## Code

```cpp
class Solution {
public:
    int minOperations(vector<int>& nums, int x) {
        int n = nums.size();

        // Concatenate the array with itself.
        vector<int> u = nums;
        u.insert(u.end(), nums.begin(), nums.end());

        int l = 0, sum = 0;
        int ans = INT_MAX;

        for (int r = 0; r < 2 * n; r++) {
            sum += u[r];

            // Keep the window sum <= x and length <= n.
            while (l <= r && (sum > x || r - l + 1 > n)) {
                sum -= u[l++];
            }

            if (sum == x) {
                int start = l % n;
                int end = r % n;

                // Valid if it is a prefix, suffix, or wraps around.
                if (start == 0 || end == n - 1 || start > end) {
                    ans = min(ans, r - l + 1);
                }
            }
        }

        return ans == INT_MAX ? -1 : ans;
    }
};
```
---

# Candy
## Problem
Given an array `ratings`, distribute candies to children such that each child gets at least one candy. Children with a higher rating than an adjacent child must receive more candies than that child.

Return the minimum total number of candies required.
## Example

```
Input: ratings = [1,0,2]

Output: 5
```

## Approach

Initialize every child with one candy. In the left-to-right pass, ensure each child with a higher rating than the left neighbor gets one more candy. In the right-to-left pass, enforce the right neighbor constraint using `max` to preserve the previous assignment. Sum the candies to obtain the minimum total.

```text
ratings = [1,3,6,8,9,5,3,6,8,5,4,2,2,3,7,7,9,8,6,6,6,4,2]
```

When equal ratings are encountered, the sequence resets to 1 candy. If the equal-rated child is a peak, take the maximum of the existing peak and the candy count required by the right-side valley.
## Visualization

```text
           (5)         (4)                         (3)
            9           8                           9
           /|\         /|\                         / \
          /   \       /   \                (3)    /   \
      (4)8     5(2)  6     5(3)             7 __ 7     8(2)
        /       \   (2)     \              /    (1)     \
       /         \ /         \            /      |       \         (3)
   (3)6           3           4(2)       3(2)    |        6 __ 6 __ 6    
     /           (1)           \        /     Reset      (1)  (1)    \
    /                           \      /       to 1            |      \
(2)3                             2 __ 2                        |       4(2)
  /                             (1)  (1)                       |     
 /                                                            Reset      \
1(1)                                                          to 1        2(1)
```


Time: O(n) | Space: O(n)

## Code

```cpp
class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = ratings.size();

        // Initially, give every child one candy.
        vector<int> candies(n, 1);

        // Left-to-right: satisfy constraints with left neighbors.
        for (int i = 1; i < n; i++) {
            if (ratings[i] > ratings[i - 1]) {
                candies[i] = candies[i - 1] + 1;
            }
        }

        // Right-to-left: satisfy constraints with right neighbors.
        for (int i = n - 2; i >= 0; i--) {
            if (ratings[i] > ratings[i + 1]) {
                candies[i] = max(candies[i], candies[i + 1] + 1);
            }
        }

        // Calculate the minimum total candies.
        return accumulate(candies.begin(), candies.end(), 0);
    }
};
```

---

# Range Addition on a Matrix
## Problem

Given an `n x n` zero-initialized matrix and a list of queries, each query `[row1, col1, row2, col2]` increments every element in the specified submatrix by `1`.
Return the final matrix after processing all queries.

## Example

```
Input: n = 3, queries = [[1,1,2,2],[0,0,1,1]]

Output: [[1,1,0],[1,2,1],[0,1,1]]
```
## Approach
Use a 2D difference matrix to mark the four corners of each submatrix update in O(1). Then, reconstruct the final matrix using 2D prefix sums: add the top and left values and subtract the overlapping diagonal value.
![[Pasted image 20260920154439.png|487]]

Time: O(q + n²) | Space: O(n²)
## Code

```cpp
class Solution {
public:
    vector<vector<int>> rangeAddQueries(int n, vector<vector<int>>& queries) {
        // Difference matrix with extra row and column
        vector<vector<int>> diff(n + 1, vector<int>(n + 1, 0));

        // Apply each submatrix update using 2D difference array
        for (auto& q : queries) {
            int r1 = q[0], c1 = q[1];
            int r2 = q[2], c2 = q[3];

            diff[r1][c1]++;
            diff[r1][c2 + 1]--;
            diff[r2 + 1][c1]--;
            diff[r2 + 1][c2 + 1]++;
        }

        // Reconstruct the matrix using 2D prefix sums
        vector<vector<int>> mat(n, vector<int>(n, 0));

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                mat[i][j] = diff[i][j];

                if (i > 0)
                    mat[i][j] += mat[i - 1][j];

                if (j > 0)
                    mat[i][j] += mat[i][j - 1];

                if (i > 0 && j > 0)
                    mat[i][j] -= mat[i - 1][j - 1];
            }
        }

        return mat;
    }
};
```
---

# Make Sum Divisible by P

## Problem
Given an array of positive integers `nums` and an integer `p`, find the length of the shortest contiguous subarray that must be removed so the sum of the remaining elements is divisible by `p`. You cannot remove the entire array.
## Example
Input: `nums = [3,1,4,2]`, `p = 6`
Output: `1`

## Approach
Calculate the total array sum modulo `p` to find the target remainder `rem`. The subarray we remove must have a sum modulo `p` exactly equal to `rem`. Tracking a running prefix sum `currSum`, we need to find a previously seen prefix sum `pastSum` such that `(currSum - pastSum) % p == rem`. Rearranging this gives our hash map lookup target: `pastSum = (currSum - rem + p) % p`. By storing the most recent index of each prefix sum in the hash map, we guarantee finding the shortest valid middle subarray to remove.

Let $P[k]$ represent the prefix sum from the beginning of the array up to index $k$.
The sum of any subarray ending at our current index $j$ and starting just after a previous index $i$ can be written as:
$$S_{sub} = P[j] - P[i]$$
Substitute this into our established $rem$ requirement:
$$(P[j] - P[i]) \equiv rem \pmod p$$
$P[j] \pmod p$ is your currSum (the prefix sum up to the current element).
$P[i] \pmod p$ is the pastSum (a prefix sum we saw earlier and stored in the hash map).
Substituting those variables into the equation gives:
$$(currSum - pastSum) \equiv rem \pmod p$$
To find the hash map key we need to look up, we must isolate $pastSum$:
$$currSum - rem \equiv pastSum \pmod p$$
To force the result into the positive range $[0, p-1]$ so it matches the keys stored in our hash map, we add $p$ before applying the final modulo:
$$pastSum = (currSum - rem + p) \pmod p$$


**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    int minSubarray(vector<int>& nums, int p) {
        int n = nums.size();
        long long totalSum = 0;
        
        // Find the total remainder
        for (int num : nums) {
            totalSum = (totalSum + num) % p;
        }
        int rem = totalSum;
        
        // If already divisible by p, remove 0 elements
        if (rem == 0) return 0; 

        // Map to store {prefix_sum_modulo : most_recent_index}
        unordered_map<int, int> prefixMod;
        prefixMod[0] = -1; 
        
        long long currSum = 0;
        int minLen = n; 
        
        for (int i = 0; i < n; ++i) {
            currSum = (currSum + nums[i]) % p;
            
        // Calculate the required past prefix sum to leave a remainder of 'rem'
            int target = (currSum - rem + p) % p;
            
            // If found, calculate subarray length and update minimum
            if (prefixMod.count(target)) {
                minLen = min(minLen, i - prefixMod[target]);
            }
            
            // Update map with the most recent index for this prefix sum
            prefixMod[currSum] = i; 
        }

        // We cannot remove the entire array
        return minLen == n ? -1 : minLen;
    }
};
```

---

# Maximum Subarray Sum With Length Divisible by K
## Problem
Given an integer array `nums` and an integer `k`, return the maximum sum of a non-empty subarray of `nums` such that the length of the subarray is divisible by `k`.


Input: nums = [-1,-2,-3,-4,-5], k = 4
Output: -10
explaination: The subarrays of length 4 are [-1,-2,-3,-4] with sum -10 and [-2,-3,-4,-5] with sum -14. The maximum sum is -10.

## Constraints
- `1 <= k <= nums.length <= 2 * 10^5`
- `-10^9 <= nums[i] <= 10^9`

## Approach
A subarray from index `i` to `j - 1` (of length `j - i`) has a length divisible by `k` if and only if `(j - i) % k == 0`, which is equivalent to `j % k == i % k`. Its sum is given by `prefix[j] - prefix[i]`, where `prefix[m]` is the sum of the first `m` elements. To maximize `prefix[j] - prefix[i]` for a fixed `j`, we need to subtract the minimum `prefix[i]` seen so far among all indices `i < j` that share the same remainder modulo `k`. We can maintain an array `min_prefix` of size `k` (initialized to infinity, with `min_prefix[0] = 0` for the empty prefix) to track the minimum prefix sum for each remainder class in a single pass.

**Time:** O(N) | **Space:** O(k)

## Code
```cpp
class Solution {
public:
    long long maxSubarraySum(vector<int>& nums, int k) {
        int n = nums.size();
        // min_prefix[r] stores the minimum prefix sum at an index (1-based length) with remainder r mod k
        vector<long long> min_prefix(k, LLONG_MAX);
        min_prefix[0] = 0; // Base case: empty prefix has length 0 and sum 0
        
        long long current_prefix = 0;
        long long max_sum = LLONG_MIN;
        
        for (int i = 0; i < n; i++) {
            current_prefix += nums[i];
            int rem = (i + 1) % k;
            
            // If we have seen a previous prefix with the same remainder, update max_sum
            if (min_prefix[rem] != LLONG_MAX) {
                max_sum = max(max_sum, current_prefix - min_prefix[rem]);
            }
            
            // Record the minimum prefix sum for this remainder class
            min_prefix[rem] = min(min_prefix[rem], current_prefix);
        }
        
        return max_sum;
    }
};
```

---

# 1074. Number of Submatrices That Sum to Target

## Problem
Given an m × n matrix and an integer target, count the number of non-empty submatrices whose elements sum to target.
## Example

Input: matrix = [[0,1,0],[1,1,1],[0,1,0]], target = 0
![[Pasted image 20260921095009.png|161]]

Output: 4

## Approach
Fix pairs of columns and compress the elements between them into a 1D array of row sums. Use prefix sums and a hash map to count subarrays with sum equal to target in O(m) time per pair.

Transpose the matrix if necessary so that the smaller dimension is used for column pairs.

**Time:** O(min(m,n)^2 × max(m,n)) | **Space:** O(max(m,n))

## Code
```cpp
class Solution {
public:
    int numSubmatrixSumTarget(vector<vector<int>>& matrix, int target) {
        int m = matrix.size();
        int n = matrix[0].size();

        // Make the smaller dimension the column dimension.
        if (m < n) {
            vector<vector<int>> transposed(n, vector<int>(m));

            for (int i = 0; i < m; i++) {
                for (int j = 0; j < n; j++) {
                    transposed[j][i] = matrix[i][j];
                }
            }

            matrix = move(transposed);
            swap(m, n);
        }

        int ans = 0;

        // Fix the left and right column boundaries.
        for (int left = 0; left < n; left++) {
            vector<int> rowSum(m, 0);

            for (int right = left; right < n; right++) {
                // Compress the current column range.
                for (int r = 0; r < m; r++) {
                    rowSum[r] += matrix[r][right];
                }

                // Count subarrays whose sum equals target.
                unordered_map<int, int> freq;
                freq[0] = 1;

                int prefix = 0;

                for (int sum : rowSum) {
                    prefix += sum;

                    if (freq.count(prefix - target)) {
                        ans += freq[prefix - target];
                    }

                    freq[prefix]++;
                }
            }
        }

        return ans;
    }
};
```

---
# Maximum Sum Circular Subarray

## Problem
Given a circular integer array `nums`, find the maximum sum of a non-empty subarray.
A subarray can wrap around the end of the array to its beginning, but its length cannot exceed `n`.

## Example

```
Input: nums = [3,1,3,2,6]
Output: 15
```

## Approach
Duplicate the array and compute prefix sums to represent circular subarrays as contiguous ranges.
Use a monotonic deque to maintain the minimum prefix sum among valid starting indices in the previous `n` positions. The maximum difference between the current prefix sum and the deque's minimum prefix sum gives the answer.

pref[r] - pref[l] == maximum, so pref[l] should be minimum and in range within n. so to maintain the minimum pref of window size n we use monotonic deque.

**Time:** O(n) | **Space:** O(n)

## Code
```cpp
class Solution {
public:
    int maxSubarraySumCircular(vector<int>& nums) {
        int n = nums.size();

        vector<int> arr = nums;
        for (int x : nums)
            arr.push_back(x);

        vector<int> pref(2 * n + 1, 0);

        for (int i = 0; i < 2 * n; i++)
            pref[i + 1] = pref[i] + arr[i];

        deque<int> dq;
        int ans = INT_MIN;

        for (int j = 1; j <= 2 * n; j++) {
            // Remove starting indices outside the valid window.
            while (!dq.empty() && dq.front() < j - n)
                dq.pop_front();

            // Add the latest valid starting index.
            int idx = j - 1;

            while (!dq.empty() && pref[dq.back()] >= pref[idx])
                dq.pop_back();

            dq.push_back(idx);

            // Maximum subarray sum ending at j.
            ans = max(ans, pref[j] - pref[dq.front()]);
        }

        return ans;
    }
};
```

---

# 862. Shortest Subarray with Sum at Least K

## Problem
Given an integer array `nums` and an integer `k`, find the length of the shortest non-empty subarray whose sum is at least `k`.

Return `-1` if no such subarray exists. The array may contain negative numbers.

## Example

```text
Input: nums = [2, -1, 2], k = 3

Output: 3
```

## What Was My Approach?

I used a sliding window with a deque to maintain the current subarray and its sum.

- If `sum < k`, I expanded the window by adding elements from the right.
- If `sum >= k`, I updated the answer and removed elements from the left to find a shorter valid subarray.

### Why Is It Wrong?
The standard sliding window technique does not work when the array contains negative numbers.

Removing a negative number from the left can increase the window sum, while adding a negative number can decrease it. Therefore, the window sum is not monotonic, and expanding or shrinking the window based only on whether `sum >= k` can miss the shortest valid subarray.

**Failing Edge Case:**

```text
Input:
nums = [-43, 97, 96, 87, 80]
k = 97

Output: 2
Expected: 1
```

The element `[97]` alone satisfies the condition, so the answer is `1`.

Your approach initially forms `[-43, 97]`, whose sum is `54`, and continues expanding until the sum reaches at least `97`. It does not correctly discard the negative prefix before evaluating `[97]` as a valid subarray.
## Approach

Use **prefix sums + a monotonic increasing deque**.

Let `prefix[i]` represent the sum of the first `i` elements. A subarray from `j` to `i - 1` has sum `prefix[i] - prefix[j]`.

Maintain indices in a deque with increasing prefix sums. Whenever the difference between the current prefix sum and the front prefix sum is at least `k`, update the answer and remove the front. Remove indices from the back whose prefix sums are greater than or equal to the current prefix sum, since the current index is always a better starting point.

**Time:** O(n) | **Space:** O(n)

## Dry Run
```cpp
nums = [-43, 97, 96, 87, 80]
k = 97
```
### Prefix Sum Array

**1. i = 0**
`prefix[0] = 0`
Deque is empty. Insert index `0`.
```text
Deque: [(0, 0)]
ans = ∞
```

**2. i = 1**
`prefix[1] = -43`
The back has prefix sum `0`, which is greater than `-43`.
Remove index `0` and insert index `1`.
```text
Deque: [(1, -43)]
ans = ∞
```

**3. i = 2**
`prefix[2] = 54`
Check the front:
```text
54 - (-43) = 97 >= k

Found a valid subarray:

nums[1..1] = [97]
Length = 2 - 1 = 1
```
Update `ans = 1` and remove index `1`.
Insert index `2`.
```text
Deque: [(2, 54)]
ans = 1
```

**4. i = 3**
`prefix[3] = 150`
Check the front:
```text
150 - 54 = 96 < 97

No valid subarray. Insert index `3`.

Deque: [(2, 54), (3, 150)]
ans = 1
```
......
## Code

```cpp
class Solution {
public:
    int shortestSubarray(vector<int>& nums, int k) {
        int n = nums.size();
        
        // Use long long to prevent integer overflow with large sums
        vector<long long> prefix(n + 1, 0);
        for (int i = 0; i < n; i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
        
        deque<int> dq; // Will store indices of the prefix array
        int ans = INT_MAX;
        
        for (int i = 0; i <= n; i++) {
        // 1. If we found a valid subarray, update ans and shrink from the front.
        // We can pop from the front because any future 'i' will be further away,
        // resulting in a larger length, so we don't need these indices anymore.
            while (!dq.empty() && prefix[i] - prefix[dq.front()] >= k) {
                ans = min(ans, i - dq.front());
                dq.pop_front();
            }
            
        // 2. Maintain a monotonic increasing order of prefix sums in the deque.
        // If the current prefix sum is less than or equal to the back of the deque,
        // the current index 'i' is a BETTER candidate than dq.back() for future elements 
            // because 'i' is closer (shorter length) AND has a smaller prefix sum.
            while (!dq.empty() && prefix[i] <= prefix[dq.back()]) {
                dq.pop_back();
            }
		    
            // 3. Add the current index to the deque
            dq.push_back(i);
        }
        
        return ans == INT_MAX ? -1 : ans;
    }
};
```

# Longest subarray of sum atleast k

If the problem is changed to finding the **longest** subarray with a sum $\ge k$, the logic flips.

### The Intuition

1. **Keep only the "Best" Candidates:** Suppose we have two starting i ndices $a$ and $b$ where $a < b$ (index $a$ comes earlier). If `prefix[a] <= prefix[b]`, then $a$ is strictly better than $b$ forever. Why? Because `prefix[a]` is smaller (making it easier to reach the sum $k$), AND it's further to the left (giving a longer subarray).
2. Therefore, our valid candidates for the left side of the window will form a **strictly decreasing sequence** of prefix sums.
3. **Iterate Backwards:** If we build this list of decreasing prefix sum candidates, we can iterate our end pointer $j$ _backwards_ from the end of the array to the beginning.
4. Once a candidate $i$ on our stack satisfies the condition with our end pointer $j$, we can calculate the length and **throw candidate $i$ away**. We can safely discard it because since $j$ is moving backwards, any future valid $j$ will give a strictly smaller length.

For the **shortest** subarray, iterating left-to-right works perfectly:
- You find a valid window `prefix[j] - prefix[front] >= k`.
- You record the length.
- You **throw `front` away** (`dq.pop_front()`) because any future $j$ moving to the right will only make the subarray _longer_, and you want the shortest.
    

For the **longest** subarray, if you iterate left-to-right:
- You find a valid window `prefix[j] - prefix[front] >= k`.
- You record the length.
- **You CANNOT throw `front` away.** Why? Because the very next index $j+1$ might also satisfy the condition, which would create an even _longer_ subarray!
- Since you can't throw elements away from the front, they just pile up. To find the best match for each new $j$, you would have to search through all the old elements every single time, destroying the $O(N)$ time complexity.

```cpp

class Solution {
public:
    int longestSubarray(vector<int>& nums, int k) {
        int n = nums.size();
        
        // 1. Build prefix sum array
        vector<long long> prefix(n + 1, 0);
        for (int i = 0; i < n; i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
        
        // 2. Build a monotonic stack of indices.
        // We only keep indices where the prefix sum is strictly decreasing.
        vector<int> st;
        for (int i = 0; i <= n; i++) {
            if (st.empty() || prefix[i] < prefix[st.back()]) {
                st.push_back(i);
            }
        }
        
        int maxLength = -1;
        
        // 3. Iterate backwards to maximize the distance (j - i)
        for (int j = n; j >= 0; j--) {
            // If the difference is >= k, we found a valid subarray
            while (!st.empty() && prefix[j] - prefix[st.back()] >= k) {
                maxLength = max(maxLength, j - st.back());
                // We can pop it because any future j (which will be smaller)
                // would result in a shorter subarray. We already got the max length for this starting index!
                st.pop_back(); 
            }
        }
        
        return maxLength;
    }
};

```

**Time:** O(n) | **Space:** O(n)

# Use Monotonic Stack VS Deque

A deque can do everything a stack does. You would only be using `push_back()` and `pop_back()`.

The choice between a Monotonic Stack and a Monotonic Deque comes down to **how elements expire** from your tracked sequence.

If elements only become useless based on their **value** compared to new elements, use a Stack. If elements also become useless because they get **too old** (fall out of a window) or have **already been used**, use a Deque.

### 1. Use a Monotonic Stack When:

You only need to add and remove elements from **one end** (the top/back). You are typically looking for a relationship between an element and the very next (or previous) element that breaks a pattern.

Next Greater / Next Smaller Element, Previous Greater / Previous Smaller Element , No maximum window size: An element from index 0 might remain valid all the way to index 1,000,000 as long as a larger/smaller element hasn't come along to pop it.

### 2. Use a Monotonic Deque When:

You need to add/remove based on value at the back, **BUT** you also need to evaluate and remove elements from the **front** (the oldest elements).

Sliding Windows, Dynamic Windows looking for the "Shortest" length: (e.g., Shortest Subarray with Sum $\ge K$). As soon as the oldest element at the front forms a valid answer with your current index, you record the length and pop it from the front because any future index would just create a longer (worse) subarray.
**2D Matrix constraints:** Finding maximums in subgrids where elements expire as you move rows/columns.

---

# ⭐ Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit

## Problem
Given an array of integers `nums` and an integer `limit`, find the length of the longest non-empty contiguous subarray such that the absolute difference between any two elements in that subarray is at most `limit`.
```
Input: nums = [8,2,4,7], limit = 4  
Output: 2  
explaination: The longest valid subarrays are [2,4] and [4,7], both having a length of 2 and maximum absolute differences of 2 and 3 respectively, which are <= 4.

Input: nums = [10,1,2,4,7,2], limit = 5  
Output: 4  
explaination: The subarray [2,4,7,2] has a maximum value of 7 and minimum value of 2 with absolute difference |7 - 2| = 5 <= 5, which gives the maximum length of 4.
```
## Constraints
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`
- `0 <= limit <= 10^9`

## Approach
Use a sliding window with two monotonic double-ended queues (`max_deque` and `min_deque`) to track the maximum and minimum values in the current window in O(1) time. As the right pointer expands the window, maintain `max_deque` in decreasing order and `min_deque` in increasing order. Whenever the difference `max_deque.front() - min_deque.front()` exceeds `limit`, increment the left pointer and remove values from the deques that fall out of the window. Because each element enters and exits each deque at most once, the window slides across the array in linear time.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    int longestSubarray(std::vector<int>& nums, int limit) {
        std::deque<int> max_deque; // Monotonically decreasing: front is maximum
        std::deque<int> min_deque; // Monotonically increasing: front is minimum
        
        int left = 0;
        int max_len = 0;
        
        for (int right = 0; right < nums.size(); ++right) {
            // Maintain decreasing order for max_deque
            while (!max_deque.empty() && max_deque.back() < nums[right]) {
                max_deque.pop_back();
            }
            max_deque.push_back(nums[right]);
            
            // Maintain increasing order for min_deque
            while (!min_deque.empty() && min_deque.back() > nums[right]) {
                min_deque.pop_back();
            }
            min_deque.push_back(nums[right]);
            
            // Shrink window if difference exceeds the limit
            while (max_deque.front() - min_deque.front() > limit) {
                if (max_deque.front() == nums[left]) {
                    max_deque.pop_front();
                }
                if (min_deque.front() == nums[left]) {
                    min_deque.pop_front();
                }
                ++left;
            }
            
            max_len = std::max(max_len, right - left + 1);
        }
        
        return max_len;
    }
};
```

---
# Sort Colors

## Problem
Given an array `nums` containing objects represented by `0` (red), `1` (white), and `2` (blue), sort them in-place so that identical colors are adjacent and follow the order `0`, `1`, and `2`. You must solve this without using a built-in sort function.

## Example
Input: nums = [2,0,2,1,1,0]
Output: [0,0,1,1,2,2]

## Approach
Use the **Dutch National Flag algorithm** employing three pointers: `low`, `mid`, and `high`. As `mid` traverses the array, swap `0`s to the `low` boundary and `2`s to the `high` boundary, leaving `1`s in the middle section. This sorts the array in a single pass.

![[Pasted image 20260921153236.png|355]]

![[Pasted image 20260921153251.png|361]]

**Time:** O(n) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    void sortColors(vector<int>& nums) {
        int low = 0;
        int mid = 0;
        int high = nums.size() - 1;
        
        while (mid <= high) {
            if (nums[mid] == 0) {
                // Move 0 to the front and advance both pointers
                swap(nums[low], nums[mid]);
                low++;
                mid++;
            } else if (nums[mid] == 1) {
                // 1 is in the correct middle section, just advance mid
                mid++;
            } else {
                // Move 2 to the back and decrement high
                // Do not advance mid, as the swapped element needs evaluation
                swap(nums[mid], nums[high]);
                high--;
            }
        }
    }
};
```

---

## Container With Most Water

### Problem
Given an integer array `height` representing vertical lines of various heights at each index, find two lines that together with the x-axis form a container holding the maximum volume of water. The container cannot be slanted.
### Example
Input: height = [1,8,6,2,5,4,8,3,7] Output: 49
![[Pasted image 20261009121108.png|319]]
### Approach
Use the two-pointer technique initialized at both ends (`l = 0`, `r = n - 1`). The area is constrained by the shorter boundary line (`min(height[l], height[r]) * (r - l)`), so moving the pointer pointing to the shorter line is the only way to potentially find a larger area with a smaller width. *(Note: A prefix/suffix maximum + binary search approach can also find valid boundaries in O(n log n) time, but two pointers is strictly optimal).*

**Time:** O(n) | **Space:** O(1)
### Code
```cpp
class Solution {
public:
    int maxArea(vector<int>& h) {
        int n = h.size();
        int l = 0, r = n - 1;
        int ans = 0;

        // Shrink the window inward from both ends
        while (l < r) {
            int mini = min(h[l], h[r]);
            ans = max(ans, (r - l) * mini);

            // Move the pointer at the bottleneck (shorter line)
            if (h[l] <= h[r]) {
                l++;
            } else {
                r--;
            }
        }

        return ans;
    }
};
````

---


## Find the Most Competitive Subsequence

### Problem
Given an integer array `nums` and an integer `k`, find the most competitive subsequence of length `k`.

A subsequence is more competitive if it is lexicographically smaller at the first differing index, while preserving the original element order.

### Example
Input: nums = [3,5,2,6], k = 2 Output: [2,6]

### Approach
Use a monotonic increasing stack with a greedy strategy to prioritize smaller elements at earlier positions.
Iterate through `nums` and pop larger elements from the stack as long as the remaining available elements plus the stack size can still form a subsequence of length `k`.
Push the current element only when the stack has fewer than `k` elements.
This guarantees the lexicographically smallest subsequence of size `k` in a single pass.

**Time:** O(n) | **Space:** O(k)

### Code
```cpp
class Solution {
public:
    vector<int> mostCompetitive(vector<int>& nums, int k) {
        int n = nums.size();
        vector<int> st;

        for (int i = 0; i < n; i++) {
            // Pop larger elements if enough remaining elements exist to still reach size k
            while (!st.empty() && st.back() > nums[i] && (st.size() - 1 + n - i) >= k) {
                st.pop_back();
            }

            // Only append if the subsequence still has room
            if (st.size() < k) {
                st.push_back(nums[i]);
            }
        }

        return st;
    }
};
````

---
# Trapping Rain Water


## Problem
Given an array of non-negative integers `height` representing an elevation map with unit-width bars. Water is trapped at any index bounded by taller bars on both its left and right sides. Compute and return the total volume of trapped rainwater across the entire array.

## Example
Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]  
Output: 6
![[Pasted image 20261009132401.png]]
## Approach
Precompute the highest boundary bar to the left and right of every index using two auxiliary arrays (`leftMax` and `rightMax`).
The volume of water trapped directly above any bar `i` is determined vertically by the lower of its two surrounding boundary peaks minus its own elevation: `min(leftMax[i], rightMax[i]) - height[i]`.
Accumulating this trapped water vertically across all bars yields the total volume in linear time.

**Time:** O(n) | **Space:** O(n)

## Code
```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int n = height.size();
        if (n == 0) return 0;

        vector<int> leftMax(n), rightMax(n);

        // Precompute maximum bar height to the left of each index
        leftMax[0] = height[0];
        for (int i = 1; i < n; i++)
            leftMax[i] = max(leftMax[i - 1], height[i]);

        // Precompute maximum bar height to the right of each index
        rightMax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--)
            rightMax[i] = max(rightMax[i + 1], height[i]);

        // Calculate trapped water above each individual bar
        int water = 0;
        for (int i = 0; i < n; i++)
            water += min(leftMax[i], rightMax[i]) - height[i];

        return water;
    }
};
```
---

# Minimum Number of Swaps to Sort an Array


## Problem
Given an array of distinct integers where any two elements can be swapped in a single operation. Misplaced elements must be moved to their unique positions in strictly ascending order. Compute and return the minimum number of swaps required to fully sort the array.

## Example
Input: arr = [2, 8, 5, 4]  
Output: 1
![[Pasted image 20261009180336.png|379]]
## Approach
Store each element alongside its initial index and sort these pairs to identify the target position of each value.
Treat the array as a directed graph where each index points to its correct sorted destination, forming disjoint permutation cycles.
Every independent cycle of length $k$ requires exactly $k - 1$ swaps to place all its elements in their correct positions.
Traverse the graph using a boolean visited array to identify all cycles and accumulate $(cycle\_size - 1)$ to get the total minimum swaps.

**Time:** O(n log n) | **Space:** O(n)
## Code
```cpp
class Solution {
public:
    int minSwaps(vector<int>& arr) {
        int n = arr.size();
        
        // Pair each element with its original index
        vector<pair<int, int>> arrPos(n);
        for (int i = 0; i < n; i++) {
            arrPos[i] = {arr[i], i};
        }

        // Sort by value to determine each element's target sorted index
        sort(arrPos.begin(), arrPos.end());

        vector<bool> visited(n, false);
        int totalSwaps = 0;

        for (int i = 0; i < n; i++) {
            // Skip elements already visited or already in their correct position
            if (visited[i] || arrPos[i].second == i) {
                continue;
            }

            // Traverse the current permutation cycle and determine its size
            int cycleSize = 0;
            int j = i;
            while (!visited[j]) {
                visited[j] = true;
                j = arrPos[j].second; // Move to the original index of current position
                cycleSize++;
            }

            // A cycle of size k requires (k - 1) swaps to resolve
            if (cycleSize > 1) {
                totalSwaps += (cycleSize - 1);
            }
        }

        return totalSwaps;
    }
};
```

---

# Non-overlapping Intervals


## Problem
Given an array of intervals `intervals` where `intervals[i] = [start_i, end_i]`. Two intervals overlap if they share interior points (sharing only endpoints is permitted). Return the minimum number of intervals to remove so that all remaining intervals are non-overlapping.

```
Input: intervals = [[[1,2],[2,3],[3,4],[1,3]]]  
Output: 1
```

## Approach
Sort intervals in ascending order based on their end times to employ the greedy interval scheduling strategy.
Iterate through the intervals and greedily accept an interval if its start time is greater than or equal to the end time of the last accepted interval.
Picking intervals that finish earliest consistently leaves the maximum remaining time for subsequent intervals, naturally minimizing required removals.

**Time:** O(n log n) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    int eraseOverlapIntervals(vector<vector<int>>& intervals) {
        if (intervals.empty()) return 0;

        //⭐ Sort intervals by their ending times in ascending order
        sort(intervals.begin(), intervals.end(), [](const vector<int>& a, const vector<int>& b) {
            return a[1] < b[1]; 
        });

        int removals = 0;
        int prevEnd = intervals[0][1];

        for (int i = 1; i < intervals.size(); i++) {
            // Overlap detected: remove current interval to preserve the one that ends earlier
            if (intervals[i][0] < prevEnd) {
                removals++;
            } else {
                // No overlap: keep interval and update boundary
                prevEnd = intervals[i][1];
            }
        }

        return removals;
    }
};


```

---
# Maximum Number of Overlapping Intervals

## Problem
Given a collection of inclusive intervals `[start, end]`. Intervals that share an endpoint (e.g., one ending at $x$ and another starting at $x$) are considered overlapping. Compute and return the maximum number of intervals concurrently overlapping at any single point.

```
Input: `arr = [[1, 5], [2, 8], [5, 10], [7, 9]]`  
Output: `3`
```

![[Pasted image 20261009214026.png|530]]

## Approach
Uses the sweep-line technique via an ordered map to simulate a coordinate-compressed difference array. For each interval, mark a `+1` event at `start` and a `-1` event at `end + 1` to indicate when the interval is no longer active. Sweeping through the sorted keys accumulates the running prefix sum of active intervals, and the maximum prefix sum encountered yields the result.

**Time:** O(N log N) | **Space:** O(N)

## Code
```cpp
int overlapInt(vector<vector<int>> &arr) {
    // Coordinate -> change in active interval count
    map<int, int> mp; 

    // Mark +1 at start, -1 immediately after end to handle inclusive boundaries
    for (const auto &interval : arr) {
        mp[interval[0]]++;      // New interval becomes active
        mp[interval[1] + 1]--;  // Interval becomes inactive at end + 1
    }

    int ans = 0, count = 0;
    // Traverse in ascending coordinate order to sweep through time
    for (const auto &p : mp) {
        count += p.second;
        ans = max(ans, count);
    }

    return ans;
}

```

---

# Number of Flowers in Full Bloom

## Problem
Given a 2D array `flowers` where `[start_i, end_i]` marks an inclusive bloom interval, and an array `people` of arrival times. A flower is visible to a person if their arrival time falls within its bloom range. Return an array where each entry is the count of flowers in full bloom when that person arrives.

```
Input: flowers = [[1,6],[3,7],[9,12],[4,13]], people = [2,3,7,11]  
Output: [1,2,2,2]
```

![[Pasted image 20261010082316.png|407]]

## Approach
Separate and sort flower start times and end times into two distinct arrays. For each person arriving at time `t`, the number of active flowers equals the count of flowers that have started blooming (`start <= t`) minus the count of flowers that have already finished blooming (`end < t`). We can compute both quantities in `O(log N)` using binary search (`upper_bound` on starts and `lower_bound` on ends).

**Time:** O((N + M) log N) | **Space:** O(N)

## Code
```cpp
#include <vector>
#include <algorithm>

class Solution {
public:
    vector<int> fullBloomFlowers(vector<vector<int>>& flowers, vector<int>& people) {
        int n = flowers.size();
        vector<int> starts(n), ends(n);

        // Separate start and end boundaries
        for (int i = 0; i < n; ++i) {
            starts[i] = flowers[i][0];
            ends[i] = flowers[i][1];
        }

        // Sort both arrays to enable binary search
        sort(starts.begin(), starts.end());
        sort(ends.begin(), ends.end());

        vector<int> result;
        result.reserve(people.size());

        for (int t : people) {
            // Flowers that started on or before time t: start <= t
            int started = upper_bound(starts.begin(), starts.end(), t) - starts.begin();

            // Flowers that finished strictly before time t: end < t
            int finished = lower_bound(ends.begin(), ends.end(), t) - ends.begin();

            // Active flowers at time t
            result.push_back(started - finished);
        }

        return result;
    }
};
```

---

# 1851. Minimum Interval to Include Each Query

## Problem
Given an array `intervals` (where interval size is `right_i - left_i + 1`) and an array `queries`. For each query point, find the minimum size of an interval containing it, or `-1` if uncovered. Return an array of the results corresponding to each query in their original order.

```
Input: intervals = [[1,4],[2,4],[3,6],[4,4]], queries = [2,3,4,5]  
Output: [3,3,1,4]
```

## Approach
Sort both the intervals by their start points and the queries in ascending order (preserving original indices) to process them offline. For each query, push all intervals starting at or before the query point into a min-heap keyed by interval size. Lazily pop intervals from the heap whose end points are strictly less than the current query, and the heap's top element will be the smallest valid interval covering the query.

**Time:** O(N log N + Q log Q) | **Space:** O(N + Q)

## Code
```cpp
class Solution {
public:
    vector<int> minInterval(vector<vector<int>>& intervals, vector<int>& queries) {
        int n = intervals.size();
        int m = queries.size();

        // Sort intervals by their start positions
        sort(intervals.begin(), intervals.end());

        // Store queries alongside their original indices and sort by query value
        vector<pair<int, int>> sorted_queries(m);
        for (int i = 0; i < m; ++i) {
            sorted_queries[i] = {queries[i], i};
        }
        sort(sorted_queries.begin(), sorted_queries.end());

        // Min-heap stores pair<interval_size, right_endpoint>
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> min_heap;

        vector<int> ans(m, -1);
        int idx = 0;

        for (const auto& [q, orig_idx] : sorted_queries) {
            // Push all intervals that start <= current query
            while (idx < n && intervals[idx][0] <= q) {
                int left = intervals[idx][0];
                int right = intervals[idx][1];
                min_heap.push({right - left + 1, right});
                idx++;
            }

            // Remove intervals that end before the current query
            while (!min_heap.empty() && min_heap.top().second < q) {
                min_heap.pop();
            }

            // The top of the heap is the smallest valid interval covering q
            if (!min_heap.empty()) {
                ans[orig_idx] = min_heap.top().first;
            }
        }

        return ans;
    }
};

```

---
# Maximum Knowledge

## Problem
Given $n$ meetings active during inclusive intervals $[s[i], e[i]]$, each offering knowledge value $a[i]$. On any single day, you can attend at most $k$ concurrently active meetings. Compute and return the maximum total knowledge gain achievable on any single day across the conference.

```
Input: d = 10, n = 4, k = 2, s = [2, 5, 4, 3], e = [8, 9, 7, 5], a = [800, 1600, 200, 400]  
Output: 2400
```

## Constraints
- 1 <= d <= 10^9
- 1 <= n <= 10^5
- 1 <= k <= n
- 1 <= s[i] <= e[i] <= d
- 1 <= a[i] <= 10^9

## Approach
Model meeting lifespans as sweep-line events: adding knowledge `a[i]` at day `s[i]` and removing it at day `e[i] + 1`. Maintain active meetings using two balanced multisets (`top_k` for the `k` largest active values and `rest` for the remainder) while tracking the running sum of `top_k`. Group events by day, apply all additions and removals for that day, rebalance the sets in $O(\log n)$, and update the global maximum.

**Time:** O(n log n) | **Space:** O(n)

## Code
```cpp
class Solution {
public:
    long long maxKnowledge(int d, int n, int k, vector<int>& s, vector<int>& e, vector<int>& a) {
        // Group start (+a[i]) and end (-a[i]) events by day
        // Day e[i] + 1 marks when meeting i is no longer active
        map<int, vector<long long>> events;
        for (int i = 0; i < n; ++i) {
            events[s[i]].push_back(a[i]);
            events[e[i] + 1].push_back(-a[i]);
        }

        multiset<long long> top_k; // Stores up to k largest knowledge values
        multiset<long long> rest;  // Stores all remaining active values
        long long current_sum = 0;
        long long max_gain = 0;

        auto add_meeting = [&](long long val) {
            if ((int)top_k.size() < k) {
                top_k.insert(val);
                current_sum += val;
            } else if (!top_k.empty() && val > *top_k.begin()) {
                long long smallest_top = *top_k.begin();
                top_k.erase(top_k.begin());
                current_sum -= smallest_top;
                rest.insert(smallest_top);

                top_k.insert(val);
                current_sum += val;
            } else {
                rest.insert(val);
            }
        };

        auto remove_meeting = [&](long long val) {
            auto it = top_k.find(val);
            if (it != top_k.end()) {
                top_k.erase(it);
                current_sum -= val;
                // Promote largest element from rest to maintain size k
                if (!rest.empty()) {
                    auto best_rest = prev(rest.end());
                    current_sum += *best_rest;
                    top_k.insert(*best_rest);
                    rest.erase(best_rest);
                }
            } else {
                auto it_rest = rest.find(val);
                if (it_rest != rest.end()) {
                    rest.erase(it_rest);
                }
            }
        };

        // Sweep through all distinct critical days
        for (const auto& [day, vals] : events) {
            for (long long val : vals) {
                if (val > 0) {
                    add_meeting(val);
                } else {
                    remove_meeting(-val);
                }
            }
            max_gain = max(max_gain, current_sum);
        }

        return max_gain;
    }
};
```

---

# Minimum Window Substring

## Problem
Given two strings `s` and `t` consisting of uppercase and lowercase English letters. Find the shortest contiguous substring in `s` that contains all characters of `t` (including duplicate frequencies). Return the unique minimum window substring, or `""` if no such substring exists.

## Example
Input: s = "ADOBECODEBANC", t = "ABC"  
Output: "BANC"

## Constraints
- `m == s.length`
- `n == t.length`
- `1 <= m, n <= 10^5`
- `s` and `t` consist of uppercase and lowercase English letters.

## Approach
Use a two-pointer sliding window alongside a character frequency array of target characters. Expand the `right` pointer to include characters until all characters of `t` are present in the window, then contract the `left` pointer to find the minimum valid window while maintaining validity. Repeat this expansion-contraction process across `s`, updating the minimum window coordinates whenever a smaller valid substring is found.

**Time:** O(m + n) | **Space:** O(1) auxiliary (fixed 128-element ASCII array)

## Code
```cpp
class Solution {
public:
    std::string minWindow(std::string s, std::string t) {
        if (s.empty() || t.empty() || s.length() < t.length()) {
            return "";
        }

        // Frequency table for characters required from t
        std::vector<int> targetCount(128, 0);
        for (char c : t) {
            targetCount[c]++;
        }

        int left = 0;
        int minLeft = 0;
        int minLen = INT_MAX;
        int requiredChars = t.length();

        for (int right = 0; right < s.length(); ++right) {
            // Include s[right] into current window
            if (targetCount[s[right]] > 0) {
                requiredChars--;
            }
            targetCount[s[right]]--;

            // Once window satisfies all characters, contract from the left
            while (requiredChars == 0) {
                if (right - left + 1 < minLen) {
                    minLen = right - left + 1;
                    minLeft = left;
                }

                // Remove s[left] from window
                targetCount[s[left]]++;
                if (targetCount[s[left]] > 0) {
                    requiredChars++;
                }
                left++;
            }
        }

        return (minLen == INT_MAX) ? "" : s.substr(minLeft, minLen);
    }
};


```

---

# Minimum Window Subsequence

## Problem
Given two lowercase strings `s1` and `s2`, find the shortest contiguous substring of `s1` that contains `s2` as a **subsequence**. If multiple valid substrings share the minimum length, choose the one with the smallest starting index. Return the optimal substring, or `""` if no such window exists.

## Example
Input: s1 = "abcdebdde", s2 = "bde"  
Output: "bcde"

## Constraints
- `1 <= s1.length <= 2 * 10^4`
- `1 <= s2.length <= 100`
- `s1` and `s2` consist of lowercase English letters.

## Approach
Use a two-pointer sliding window with bidirectional scanning. Scan forward along `s1` to greedily match characters of `s2` in sequence until all are matched at index `right`. Once matched, backtrack from `right` towards the left to locate the latest possible start index `left` for that match, forming the tightest window ending at `right`. Record the minimum window, then resume the forward search from `left + 1`.

**Time:** O(m * n) | **Space:** O(1) auxiliary

## Code
```cpp
#include <string>

class Solution {
public:
    std::string minWindow(std::string s1, std::string s2) {
        int m = s1.length();
        int n = s2.length();
        int i = 0, j = 0;
        int minLen = m + 1;
        int startIdx = -1;

        while (i < m) {
            // Forward match: find subsequence s2 in s1
            if (s1[i] == s2[j]) {
                j++;
                if (j == n) {
                    // Backtrack to find the optimal (tightest) start index
                    int right = i;
                    j--;
                    while (j >= 0) {
                        if (s1[i] == s2[j]) {
                            j--;
                        }
                        i--;
                    }
                    i++; // i is now the start index of the current window
                    j++; // Reset j to 0 for subsequent searches

                    // Update minimum window; strictly less retains the earliest start index
                    if (right - i + 1 < minLen) {
                        minLen = right - i + 1;
                        startIdx = i;
                    }
                }
            }
            // Resume forward search from the next character after the window's start
            i++;
        }

        return startIdx == -1 ? "" : s1.substr(startIdx, minLen);
    }
};

```

---

# Frequency of the Most Frequent Element

## Problem
Given an integer array `nums` and an integer `k`, where each operation increments any element by 1. Elements can only be increased to match a chosen target value already present in the array. Compute and return the maximum possible frequency of any single element achievable using at most `k` operations.
```
Input: nums = [1, 2, 4], k = 5  
Output: 3

**Input:** nums = [1,4,8,13], k = 5
**Output:** 2
```
## Constraints
- 1 <= nums.length <= 10^5
- 1 <= nums[i] <= 10^5
- 1 <= k <= 10^5

## Approach
Sort `nums` in ascending order to make adjacent values as close as possible, then use a sliding window `[left, right]`.  
For any window ending at `right`, the target value is `nums[right]`, requiring `(long long)nums[right] * (right - left + 1) - window_sum` operations.  
If the required operations exceed `k`, shrink the window from `left` until the condition is satisfied.  
The maximum valid window length observed across all iterations represents the maximum possible frequency.

**Time:** O(N log N) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    int maxFrequency(vector<int>& nums, int k) {
        // Sort elements so closest values are adjacent
        sort(nums.begin(), nums.end());

        int left = 0;
        long long windowSum = 0;
        int maxFreq = 0;

        for (int right = 0; right < nums.size(); ++right) {
            windowSum += nums[right];

            // Operations needed to make all elements in [left, right] equal to nums[right]
            while ((long long)nums[right] * (right - left + 1) - windowSum > k) {
                windowSum -= nums[left];
                left++;
            }

            maxFreq = max(maxFreq, right - left + 1);
        }

        return maxFreq;
    }
};
```

---
#  Minimum Size Subarray Sum

## Problem
Given an array of positive integers `nums` and a positive integer `target`, return the minimal length of a subarray whose sum is greater than or equal to `target`. If there is no such subarray, return `0` instead.


Input: target = 7, nums = [2,3,1,2,4,3]
Output: 2
explaination: The subarray [4,3] has the minimal length under the problem constraint (4 + 3 = 7 >= 7).

## Constraints
- `1 <= target <= 10^9`
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^4`

## Approach
Because all elements in `nums` are strictly positive, expanding a subarray strictly increases its sum, and shrinking it strictly decreases its sum. This monotonicity allows us to use a variable-size sliding window with two pointers (`left` and `right`). We expand `right` to add elements to `current_sum`, and whenever `current_sum >= target`, we greedily shrink the window from `left` while updating the minimum subarray length. Each element is added and removed at most once, guaranteeing linear time complexity.

**Time:** O(N) | **Space:** O(1)

## Code
```cpp
using namespace std;

class Solution {
public:
    int minSubArrayLen(int target, vector<int>& nums) {
        int n = nums.size();
        int left = 0;
        int current_sum = 0;
        int min_len = INT_MAX;
        
        for (int right = 0; right < n; right++) {
            current_sum += nums[right];
            
            // Greedily shrink the window from the left while the sum is valid
            while (current_sum >= target) {
                min_len = min(min_len, right - left + 1);
                current_sum -= nums[left];
                left++;
            }
        }
        
        return min_len == INT_MAX ? 0 : min_len;
    }
};
```

---
#  Minimized Maximum of Products Distributed to Any Store


## Problem
Given an integer `n` representing the number of retail stores and an integer array `quantities` where `quantities[i]` is the number of products of the `i-th` type, distribute all products to the stores such that each store receives products of at most one type (possibly zero). Return the minimum possible value of `x`, where `x` is the maximum number of products given to any single store.


Input: n = 6, quantities = [11,6]
Output: 3
explaination: The 11 products of type 0 are distributed to the first 4 stores as 2, 3, 3, 3, and the 6 products of type 1 are distributed to the remaining 2 stores as 3, 3. The maximum number of products given to any store is max(2, 3, 3, 3, 3, 3) = 3.

## Constraints
- `m == quantities.length`
- `1 <= m <= n <= 10^5`
- `1 <= quantities[i] <= 10^5`

## Approach
The problem exhibits a monotonic property on the answer `x`: if we can distribute all products such that no store gets more than `x` items, we can also do so for any capacity greater than `x`. For a fixed candidate maximum `x`, the minimum number of stores needed to distribute `q` items of a single product type is `ceil(q / x)`, which can be computed using integer arithmetic as `(q + x - 1) / x`. We binary search for `x` in the range `[1, max(quantities)]`. If the total stores required across all product types is `<= n`, `x` is feasible and we search the left half (`right = mid`); otherwise, we need a larger capacity (`left = mid + 1`).

**Time:** O(M log(max(quantities))) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    int minimizedMaximum(int n, vector<int>& quantities) {
        int left = 1;
        int right = *max_element(quantities.begin(), quantities.end());
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            long long stores_needed = 0;
            
            // Calculate minimum stores required if each store gets at most `mid` items
            for (int q : quantities) {
                stores_needed += (q + mid - 1) / mid;
            }
            
            // If feasible within `n` stores, try a smaller maximum capacity
            if (stores_needed <= n) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }
        
        return left;
    }
};
```

---

# Most Beautiful Item for Each Query
## Problem
Given a 2D integer array `items` where `items[i] = [price_i, beauty_i]` and an integer array `queries`, for each `queries[j]`, determine the maximum beauty of an item whose price is less than or equal to `queries[j]`. If no such item exists, the answer for that query is `0`.

Input: items = [[1,2],[3,2],[2,4],[5,6],[3,5]], queries = [1,2,3,4,5,6]
Output: [2,4,5,5,6,6]
explaination: For query = 1, [1,2] is the only valid item (max beauty 2). For query = 2, valid items are [1,2] and [2,4] (max beauty 4). For queries 3 and 4, the max beauty among items with price <= 3 or 4 is 5 (from [3,5]). For queries 5 and 6, all items are valid, giving a max beauty of 6 (from [5,6]).

## Constraints
- `1 <= items.length, queries.length <= 10^5`
- `items[i].length == 2`
- `1 <= price_i, beauty_i, queries[j] <= 10^9`

## Approach
Sort the `items` array in ascending order of price. Then, iterate through the sorted items and update each `items[i][1]` in-place to store the prefix maximum beauty seen so far (`items[i][1] = max(items[i][1], items[i - 1][1])`). This transforms the beauty values into a monotonically non-decreasing sequence with respect to price. Finally, for each query `q`, use binary search (`upper_bound`) to find the rightmost item with `price <= q` in $O(\log N)$ time and retrieve its precomputed prefix maximum beauty.

**Time:** O((N + Q) log N) | **Space:** O(1) (excluding the output array and sorting space)

## Code
```cpp
class Solution {
public:
    vector<int> maximumBeauty(vector<vector<int>>& items, vector<int>& queries) {
        // Sort items by price in ascending order
        sort(items.begin(), items.end());
        
        int n = items.size();
        // Precompute running maximum beauty for each prefix
        for (int i = 1; i < n; i++) {
            items[i][1] = max(items[i][1], items[i - 1][1]);
        }
        
        int q_size = queries.size();
        vector<int> ans(q_size, 0);
        
        for (int i = 0; i < q_size; i++) {
            // Find the first item with price strictly greater than queries[i]
            vector<int> target = {queries[i], INT_MAX};
            auto it = upper_bound(items.begin(), items.end(), target);
            
            // If such an item is not the very first element, step back one position
            if (it != items.begin()) {
                ans[i] = (*prev(it))[1];
            }
        }
        
        return ans;
    }
};
```

---

# Find K-th Smallest Pair Distance
## Problem
The distance of a pair of integers `a` and `b` is defined as the absolute difference between `a` and `b`. Given an integer array `nums` and an integer `k`, return the `k-th` smallest distance among all the pairs `nums[i]` and `nums[j]` where `0 <= i < j < nums.length`.


Input: nums = [1,3,1], k = 1
Output: 0
explaination: Here are all the pairs: (1,3) -> 2, (1,1) -> 0, (3,1) -> 2. Then the 1st smallest distance pair is (1,1), and its distance is 0.

## Constraints
- `2 <= n <= 10^4`
- `0 <= nums[i] <= 10^6`
- `1 <= k <= n * (n - 1) / 2`

## Approach
First, sort `nums` in ascending order so that the minimum possible pair distance is `0` and the maximum is `nums.back() - nums.front()`. Since the number of pairs with distance less than or equal to a candidate `mid` increases monotonically with `mid`, we can binary search on the answer space `[0, max_dist]`. For each `mid`, we use a two-pointer sliding window (`left` and `right`) over the sorted array to count how many pairs satisfy `nums[right] - nums[left] <= mid` in $O(N)$ time. If the count is at least `k`, `mid` is large enough and we search the left half (`high = mid`); otherwise, we search the right half (`low = mid + 1`).

**Time:** O(N log N + N log(max(nums) - min(nums))) | **Space:** O(1) (excluding sorting space)

## Code
```cpp
class Solution {
public:
    int smallestDistancePair(vector<int>& nums, int k) {
        sort(nums.begin(), nums.end());
        int n = nums.size();
        
        int low = 0;
        int high = nums[n - 1] - nums[0];
        
        while (low < high) {
            int mid = low + (high - low) / 2;
            
            // Count pairs with distance <= mid using two pointers
            int count = 0;
            int left = 0;
            for (int right = 0; right < n; right++) {
                while (nums[right] - nums[left] > mid) {
                    left++;
                }
                count += right - left;
            }
            
            // Narrow the binary search range based on the pair count
            if (count >= k) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }
        
        return low;
    }
};
```

---
# House Robber IV

## Problem
Given an array `nums` representing the money in consecutive houses and an integer `k`. A robber must rob at least `k` non-adjacent houses, with capability defined as the maximum amount taken from any chosen house. Compute and return the minimum capability required to rob at least `k` valid houses.

## Example
Input: nums = [2, 3, 5, 9], k = 2  
Output: 5

**Explanation:** 
There are three ways to rob at least 2 houses:
- Rob the houses at indices 0 and 2. Capability is max(nums[0], nums[2]) = 5.
- Rob the houses at indices 0 and 3. Capability is max(nums[0], nums[3]) = 9.
- Rob the houses at indices 1 and 3. Capability is max(nums[1], nums[3]) = 9.
Therefore, we return min(5, 9, 9) = 5.

**Input:** nums = [2,7,9,3,1], k = 2
**Output:** 2
## Constraints
- 1 <= nums.length <= 10^5
- 1 <= nums[i] <= 10^9
- 1 <= k <= (nums.length + 1) / 2

## Approach
Binary search on the answer (the robber's capability) within the range `[min(nums), max(nums)]`.  
For a guessed capability `mid`, greedily select houses where `nums[i] <= mid`, skipping the immediate next house whenever a robbery occurs.  
Greedy selection works optimally because robbing the earliest eligible house always maximizes future options without penalty; if the count reaches at least `k`, reduce the upper bound.

**Time:** O(N log(max(nums))) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    int minCapability(vector<int>& nums, int k) {
        int left = 1;
        int right = *max_element(nums.begin(), nums.end());
        int ans = right;

        // Binary search on the capability value
        while (left < right) {
            int mid = left + (right - left) / 2;

            // Greedily count non-adjacent houses with values <= mid
            int count = 0;
            for (int i = 0; i < nums.size(); ++i) {
                if (nums[i] <= mid) {
                    count++;
                    i++; // Skip the adjacent house
                }
            }

            // If at least k houses can be robbed, try for a smaller maximum
            if (count >= k) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }

        return left;
    }
};
```

---
# Zero Array Transformation II

## Problem
Given an array `nums` and `queries` where `queries[i] = [li, ri, vali]`. Each sequential query allows decrementing any subset of indices within `[li, ri]` by at most `vali`. Compute and return the minimum number of prefix queries needed to reduce every element in `nums` to 0, or `-1` if impossible.

```
Input: nums = [2, 0, 2], queries = [[0, 2, 1], [0, 2, 1], [1, 1, 3]]  
Output: 2  
explaination: Applying the first two queries provides a total decrement capacity of 2 across range [0, 2], which is sufficient to reduce all elements in nums to 0.

Input: nums = [4, 3, 2, 1], queries = [[1, 3, 2], [0, 2, 1]]  
Output: -1  
explaination: Even after applying all queries, index 0 can only be decremented by at most 1, making it impossible to reduce nums[0] from 4 to 0.
```


## Constraints
- 1 <= nums.length <= 10^5
- 0 <= nums[i] <= 5 * 10^5
- 1 <= queries.length <= 10^5
- queries[i].length == 3
- 0 <= li <= ri < nums.length
- 1 <= vali <= 5

## Approach
Process indices from left to right while tracking the active decrement capacity using a difference array.
When the accumulated capacity at index `i` is less than `nums[i]`, greedily consume queries in sequential order and register their active range `[max(li, i), ri]` onto the difference array until `nums[i]` is satisfied.
Because queries must form a prefix and earlier elements are already satisfied, consuming queries only when needed yields the minimal `k` in a single pass.

**Time:** O(N + Q) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    int minZeroArray(vector<int>& nums, vector<vector<int>>& queries) {
        int n = nums.size();
        vector<int> diff(n + 1, 0);
        int k = 0;
        int runningDecrement = 0;

        for (int i = 0; i < n; ++i) {
            // Consume queries in sequential order until nums[i] can reach 0
            while (runningDecrement + diff[i] < nums[i]) {
                if (k == queries.size()) {
                    return -1; // Queries exhausted, nums[i] cannot be reduced to 0
                }

                int l = queries[k][0];
                int r = queries[k][1];
                int val = queries[k][2];
                k++;

                // If the query covers or extends past index i, add its impact to diff array
                if (r >= i) {
                    diff[max(l, i)] += val;
                    diff[r + 1] -= val;
                }
            }

            // Carry forward the active decrement capacity
            runningDecrement += diff[i];
        }

        return k;
    }
};
```
---

# Kth Smallest Element in a Sorted Matrix

## Problem
Given an $n \times n$ matrix where each row and column is sorted in non-decreasing order, and an integer $k$. The value sought is the $k$-th smallest element in overall sorted order (counting duplicates, not distinct values). Find and return this $k$-th smallest element.

```

Example:
Input: matrix = [[1, 5, 9], [10, 11, 13], [12, 13, 15]], k = 8  
Output: 13  
explaination: The elements of the matrix in sorted order are [1, 5, 9, 10, 11, 12, 13, 13, 15], and the 8th smallest element is 13.

Input: matrix = [[-5]], k = 1  
Output: -5  
explaination: The matrix contains only one element, so the 1st smallest element is -5.
```
## Constraints
- n == matrix.length == matrix[i].length
- 1 <= n <= 300
- -10^9 <= matrix[i][j] <= 10^9
- All rows and columns are sorted in non-decreasing order.
- 1 <= k <= n^2

## Approach
Binary search on the value range `[matrix[0][0], matrix[n-1][n-1]]`.  
For each midpoint `mid`, count the number of elements less than or equal to `mid` in $O(N)$ time via a staircase walk starting from the bottom-left corner.  
If the count is strictly less than `k`, adjust `low = mid + 1`; otherwise, narrow the search to `high = mid`.  
Due to the monotonicity of the count function, binary search converges directly onto the exact $k$-th smallest element present in the matrix.

**Time:** O(N * log(max - min)) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    int kthSmallest(vector<vector<int>>& matrix, int k) {
        int n = matrix.size();
        int low = matrix[0][0];
        int high = matrix[n - 1][n - 1];

        // Counts elements <= target in O(N) using staircase search
        auto countLessEqual = [&](int target) {
            int count = 0;
            int row = n - 1;
            int col = 0;

            // Start from bottom-left corner
            while (row >= 0 && col < n) {
                if (matrix[row][col] <= target) {
                    // All elements from row 0 to row in this column are <= target
                    count += (row + 1);
                    col++;
                } else {
                    row--;
                }
            }
            return count;
        };

        // Binary search on the answer range
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (countLessEqual(mid) < k) {
                low = mid + 1;
            } else {
                high = mid;
            }
        }

        return low;
    }
};
```
---

# Maximum Number of Tasks You Can Assign

## Problem
Given `tasks` requirements, `workers` capacities, and `pills` magical pills that boost an individual's strength by `strength`. Each worker can receive at most one pill and complete at most one task whose requirement is $\le$ their strength. Compute and return the maximum number of tasks that can be completed.

```
Example
Input: tasks = [3, 2, 1], workers = [0, 3, 3], pills = 1, strength = 1  
Output: 3  
explaination: Assign worker 1 to task 1 (3 >= 2), worker 2 to task 0 (3 >= 3), and give a pill to worker 0 to reach strength 1 to complete task 2 (1 >= 1).

Input: tasks = [5, 4], workers = [0, 0], pills = 1, strength = 5  
Output: 1  
explaination: Give one pill to either worker to reach strength 5 to complete task 0, but the remaining worker cannot complete any task.
```
## Constraints
- n == tasks.length
- m == workers.length
- 1 <= n, m <= 5 * 10^4
- 0 <= pills <= 5 * 10^4
- 0 <= strength <= 10^9
- 1 <= tasks[i], workers[j] <= 10^9

## Approach
Binary search on the number of completed tasks `k` in the range `[0, min(n, m)]`, greedily picking the `k` smallest tasks and `k` strongest workers.  
To validate `k`, iterate tasks from largest to smallest while maintaining workers that can complete the current task with a pill in a monotonic deque.  
If the strongest available worker can finish the task without a pill, assign it to them; otherwise, greedily consume a pill on the weakest eligible worker.  
Because workers are inserted and removed at most once, each feasibility check runs in $O(k)$ time.

**Time:** O(N log N + M log M) | **Space:** O(min(N, M))

## Code
```cpp
class Solution {
public:
    int maxTaskAssign(vector<int>& tasks, vector<int>& workers, int pills, int strength) {
        sort(tasks.begin(), tasks.end());
        sort(workers.begin(), workers.end());

        int n = tasks.size();
        int m = workers.size();
        int low = 0, high = min(n, m);
        int ans = 0;

        // Check whether k smallest tasks can be completed by k strongest workers
        auto canAssign = [&](int k) {
            deque<int> dq;
            int workerIdx = m - 1;
            int pillsLeft = pills;

            // Evaluate the k smallest tasks from largest to smallest
            for (int i = k - 1; i >= 0; --i) {
                // Add workers who can do the task with a pill into the deque
                while (workerIdx >= m - k && workers[workerIdx] + strength >= tasks[i]) {
                    dq.push_front(workers[workerIdx]);
                    workerIdx--;
                }

                if (dq.empty()) return false;

                // Greedily use the strongest worker without a pill if possible
                if (dq.back() >= tasks[i]) {
                    dq.pop_back();
                } else {
                    // Otherwise, consume a pill on the weakest eligible worker
                    if (pillsLeft == 0) return false;
                    pillsLeft--;
                    dq.pop_front();
                }
            }

            return true;
        };

        // Binary search on the maximum number of assignable tasks
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (canAssign(mid)) {
                ans = mid;
                low = mid + 1; // Try to complete more tasks
            } else {
                high = mid - 1;
            }
        }

        return ans;
    }
};
```

---
# Min Stack

## Problem
Design a `MinStack` class supporting `push(int val)`, `pop()`, `top()`, and `getMin()`. `getMin()` must retrieve the current smallest element in the stack without removing it. Implement all four operations such that each runs in strictly $O(1)$ time complexity.

```
Input: 
["MinStack","push","push","push","getMin","pop","top","getMin"]
[[],[-2],[0],[-3],[],[],[],[]]
Output: 
[null,null,null,null,-3,null,0,-2]
Explanation: 
MinStack minStack = new MinStack();
minStack.push(-2);
minStack.push(0);
minStack.push(-3);
minStack.getMin(); // returns -3
minStack.pop();
minStack.top();    // returns 0
minStack.getMin(); // returns -2

```
## Approach
Maintain a stack of pairs storing `{val, min_so_far}`, where each entry caches the current value alongside the minimum seen up to that stack depth. Because stack operations follow LIFO order, previous minimum states remain immutable and are naturally restored upon popping. This gives O(1) access for all operations without arithmetic overflow risks.

**Time:** O(1) per operation | **Space:** O(N)

## Code
```cpp
class MinStack {
private:
    // Stores pairs of {element_value, current_min_at_this_depth}
    std::stack<std::pair<int, int>> st;

public:
    MinStack() {}

    void push(int val) {
        // Calculate running minimum relative to previous state
        int currentMin = st.empty() ? val : std::min(val, st.top().second);
        st.push({val, currentMin});
    }

    void pop() {
        st.pop();
    }

    int top() {
        return st.top().first;
    }

    int getMin() {
        return st.top().second;
    }
};

```

---

# Design Browser History

## Problem
Design a browser history initialized with a `homepage`. `visit(url)` navigates to a new page and clears all existing forward history. `back(steps)` and `forward(steps)` move up to `steps` (clamped to history boundaries) and return the resulting current URL.
## Approach (Most Optimal)
Use a dynamic array (`std::vector`) with an integer pointer tracking the current index. Unlike a doubly linked list which takes O(steps) to traverse, array indexing allows instantaneous O(1) jump calculations via bounds clamping (`std::max` and `std::min`). On `visit`, truncate any forward elements beyond the current position before appending the new URL.

**Time:** O(1) amortized for `visit`, O(1) for `back` and `forward` | **Space:** O(N) where N is the total URLs stored

## Code

```cpp
class BrowserHistory {
private:
    std::vector<std::string> history;
    int curr; // Tracks index of the active URL

public:
    BrowserHistory(std::string homepage) {
        history.push_back(homepage);
        curr = 0;
    }
    
    void visit(std::string url) {
        // Invalidate forward history by truncating elements ahead of curr
        history.resize(curr + 1);
        history.push_back(url);
        curr++;
    }
    
    std::string back(int steps) {
        // Clamp backward movement to index 0 (earliest page)
        curr = std::max(0, curr - steps);
        return history[curr];
    }
    
    std::string forward(int steps) {
        // Clamp forward movement to the last valid index
        curr = std::min((int)history.size() - 1, curr + steps);
        return history[curr];
    }
};
```

----

# Longest Valid Parentheses

## Problem
Given a string `s` consisting only of `'('` and `')'`. A substring is valid if every opening bracket has a matching closing bracket in correct order. Find and return the length of the longest contiguous valid parentheses substring (or `0` if none exists).

```
Input: s = "(()"  
Output: 2  
explaination: The longest valid parentheses substring is "()", which has a length of 2.

Input: s = ")()())"  
Output: 4  
explaination: The longest valid parentheses substring is "()()", which has a length of 4.
```

## Constraints
- 0 <= s.length <= 3 * 10^4
- `s[i]` is either `'('` or `')'`

## Approach
Initialize a stack with `-1` to serve as a base boundary for valid substring length calculations. For each `'('`, push its index onto the stack; for each `')'`, pop the top index. If the stack is empty after popping, push the current index as the new base boundary; otherwise, update the maximum length with `i - stack.top()`.

**Time:** O(n) | **Space:** O(n)

## Code
```cpp
class Solution {
public:
    int longestValidParentheses(std::string s) {
        std::stack<int> st;
        // Seed stack with -1 to serve as the reference base index
        st.push(-1);
        
        int maxLen = 0;
        
        for (int i = 0; i < s.length(); ++i) {
            if (s[i] == '(') {
                // Store the index of unmatched opening parenthesis
                st.push(i);
            } else {
                // Pop the matching '(' or previous boundary
                st.pop();
                
                if (st.empty()) {
                    // Current ')' has no match; set it as the new boundary index
                    st.push(i);
                } else {
                    // Valid substring spans from st.top() + 1 to i
                    maxLen = std::max(maxLen, i - st.top());
                }
            }
        }
        
        return maxLen;
    }
};
```
---

# Infix to Postfix Conversion

## Problem
Given an infix string containing operands, operators, and parentheses. Convert the expression into postfix notation (Reverse Polish Notation), eliminating all parentheses while preserving operand order. Output the resulting string, strictly adhering to operator precedence (`^` > `*`, `/` > `+`, `-`) and associativity rules.

```
Input: s = "A+B*C"  
Output: "ABC*+"  
explaination: The multiplication operator `*` holds higher precedence than addition `+`, so `B*C` evaluates to `BC*` first. Adding `A` yields the final postfix expression `ABC*+`.

Input: s = "(A+B)*(C-D)"  
Output: "AB+CD-*"  
explaination: Parentheses override standard operator precedence. `(A+B)` is converted to `AB+` and `(C-D)` is converted to `CD-`. Multiplying both sub-expressions joins them as `AB+CD-*`.
```
## Approach
The optimal approach uses Dijkstra's **Shunting-Yard Algorithm** backed by a **LIFO Stack**. The fundamental insight is that operand order never changes between infix and postfix notations, whereas operators must be delayed until their appropriate operands and any higher-precedence operations are completely processed. The stack acts as a holding area for deferred operators until their precedence permits ejection into the output.

1. **Operand Handling:** Scan the string from left to right. Whenever an alphanumeric operand is encountered, append it directly to the output string since operand order is invariant.
2. **Left Parenthesis `(`:** Push it directly onto the stack. It creates a localized boundary and ensures operators inside parentheses do not interact with operators outside.
3. **Right Parenthesis `)`:** Repeatedly pop operators from the stack and append them to the output until a matching `(` is encountered. Finally, pop and discard the `(` without appending it to the output.
4. **Operator Handling:** For an incoming operator, compare its precedence and associativity with the operator at the top of the stack. Pop operators from the stack to the output while the stack top is an operator with:
   - Greater precedence, OR
   - Equal precedence and left-associativity (e.g., `+`, `-`, `*`, `/`).
   *(For right-associative operators like exponentiation `^`, only pop if the stack top has strictly greater precedence).* Once the condition fails or an open parenthesis is seen, push the current operator onto the stack.
5. **Final Cleanup:** After reaching the end of the input string, pop all remaining operators from the stack and append them to the output in order.

**Time:** O(n) | **Space:** O(n)

---

# Infix to Prefix Conversion

## Problem
Given an infix string containing operands, operators, and parentheses. Convert the expression into prefix notation (Polish Notation), removing all parentheses while preserving relative operand order. Output the resulting string, strictly maintaining operator precedence (`^` > `*`, `/` > `+`, `-`) and associativity rules.

```
Input: s = "A+B*C"  
Output: "+A*BC"  
explaination: The multiplication operator `*` has higher precedence than `+`, binding `B` and `C` into `*BC`. Adding `A` places `+` before operand `A` and expression `*BC`, resulting in `+A*BC`.

Input: s = "(A+B)*(C-D)"  
Output: "*+AB-CD"  
explaination: Parentheses force expressions `(A+B)` and `(C-D)` to evaluate first into prefix forms `+AB` and `-CD`. The root operator `*` is then prefixed to both sub-expressions, producing `*+AB-CD`.
```
## Approach
The optimal approach reduces the prefix conversion problem to a modified **Infix to Postfix (Shunting-Yard)** routine using a **LIFO Stack** by leveraging string reversal. Because prefix notation is structurally the mirror equivalent of postfix notation, reversing the input and swapping parentheses allows the expression to be evaluated left-to-right while preserving precedence and associativity.

1. **Reversal and Parenthesis Inversion:**
   - Reverse the entire input infix string from back to front.
   - Swap every opening parenthesis `(` with a closing parenthesis `)` and vice versa. This retains correct sub-expression scopes while scanning left-to-right.

2. **Modified Shunting-Yard Processing (Stack Rules):**
   - **Operands:** Whenever an alphanumeric character is encountered, append it directly to the output result since relative operand order is invariant.
   - **Left Parenthesis `(`:** Push directly onto the operator stack to demarcate a new local sub-expression scope.
   - **Right Parenthesis `)`:** Continuously pop operators from the stack and append them to the output until a matching `(` is reached. Discard both parentheses.
   - **Operator Precedence and Associativity Inversion:** Because the expression is scanned in reverse order, associativity rules invert:
     - For left-associative operators (`+`, `-`, `*`, `/`), pop from the stack to the output only if the stack top operator has **strictly greater precedence** than the incoming operator (do not pop on equal precedence).
     - For right-associative operators (`^`), pop from the stack if the stack top operator has **greater than or equal precedence**.
     - Push the incoming operator onto the stack once the condition is satisfied.

3. **Finalization and Result Reversal:**
   - Once the string scan completes, pop and append all remaining operators from the stack to the output.
   - Reverse the accumulated output string. This final reversal flips the operators into their correct prefix positions ahead of their operands.

**Time:** O(n) | **Space:** O(n)

---

| **Feature**                                             | **Infix to Postfix**                                            | **Infix to Prefix**                                                      |
| ------------------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Scan Direction**                                      | Left to Right                                                   | Right to Left (or Reverse $\to$ Left-to-Right $\to$ Reverse)             |
| **Input Manipulation**                                  | Used as-is                                                      | Input is reversed, and brackets `(` $\leftrightarrow$ `)` are swapped    |
| **Output Manipulation**                                 | Result is ready immediately                                     | Intermediate result must be reversed at the end                          |
| **Left-Associative (`+`, `-`, `*`, `/`) Pop Condition** | `stack.top >= current` (Pop on greater **or equal** precedence) | `stack.top > current` (Pop only on **strictly greater** precedence)      |
| **Right-Associative (`^`) Pop Condition**               | `stack.top > current` (Pop only on strictly greater precedence) | `stack.top >= current` (Pop on greater **or equal** precedence)          |
| **Role of Parentheses**                                 | `(` is pushed; `)` triggers pop until `(`                       | `)` is pushed; `(` triggers pop until `)` _(if scanned directly R-to-L)_ |

---

# Decode String

## Problem
Given an encoded string `s` formatted as `k[encoded_string]`, where the enclosed substring is repeated `k` times. Patterns may be arbitrarily nested, and digits exclusively denote positive integer repetition counts. Compute and return the fully expanded, decoded string representation.

```
Input: s = "3[a]2[bc]"  
Output: "aaabcbc"  
explaination: "a" is repeated 3 times, followed by "bc" repeated 2 times, yielding "aaabcbc".

Input: s = "3[a2[c]]"  
Output: "accaccacc"  
explaination: The inner "2[c]" becomes "cc", transforming the pattern into "3[acc]", which expands to "accaccacc".

```
## Constraints
- 1 <= s.length <= 30
- `s` consists of lowercase English letters, digits, and square brackets `'['`, `']'`
- `s` is guaranteed to be a valid input
- All the integers in `s` are in the range `[1, 300]`

## Approach
While an iterative approach using two stacks (one for counts and one for string segments) is common, recursion provides a cleaner solution by mapping nested brackets directly to the call stack.
Using a pass-by-reference index `i`, the function parses consecutive digits to construct the multiplier `num` and appends standard characters directly to `result`.
Encountering `'['` triggers a recursive call to decode the enclosed subproblem, returning upon matching `']'`.
The caller multiplies the returned substring by `num`, appends it to its local `result`, and unwinds nested levels naturally.

**Time:** O(L) | **Space:** O(L) — where L is the length of the decoded string

## Code
```cpp
class Solution {
public:
    string decodeString(string s) {
        int i = 0; // Reference index shared across recursive calls
        return decode(s, i);
    }

    string decode(const string& s, int& i) {
        string result = "";
        int num = 0;
        
        while (i < s.size()) {
            char c = s[i];
            
            if (isdigit(c)) {
                num = num * 10 + (c - '0'); // Build multi-digit repetition count
                i++;
            } else if (c == '[') {
                i++; // Skip '['
                string inner = decode(s, i); // Recurse on inner nested expression
                for (int k = 0; k < num; k++) {
                    result += inner; // Append repeated inner string
                }
                num = 0; // Reset count
            } else if (c == ']') {
                i++; // Skip ']'
                return result; // Base-case termination for current scope
            } else {
                result += c; // Append normal character
                i++;
            }
        }
        
        return result;
    }
};

```

---

# Next Greater Element

## Problem
Given two arrays `nums1` and `nums2`, where `nums1` is a subset of unique elements from `nums2`. For each element in `nums1`, locate it in `nums2` and find the first strictly greater element to its right. Return an array of these next greater values, using `-1` if no greater element exists.
```
Input: nums1 = [4,1,2], nums2 = [1,3,4,2]  
Output: [-1,3,-1]  
explaination: 4 has no greater element to its right in nums2, so -1. 1 has 3 as the next greater element. 2 is the last element, so -1.

Input: nums1 = [2,4], nums2 = [1,2,3,4]  
Output: [3,-1]  
explaination: 2 has 3 as the next greater element to its right in nums2. 4 is the maximum element with no greater element to its right, so -1.
```
## Approach
Traverse nums2 using a monotonic decreasing stack paired with a hash map to precompute next greater values.
While the current element is strictly greater than the stack's top, pop the top and map it to the current element.
Push the current element onto the stack, and after the traversal, map any remaining unresolved elements to -1.
Iterate through nums1 and retrieve each precomputed result directly from the hash map in O(1) time.

⭐ In montotonic stack questions once conside to traverse from the reverse this really helps in next greater or smaller elements. 

**Time:** O(N + M) | **Space:** O(N)

---

# Asteroid Collision

## Problem
Given an array `asteroids` where magnitude is size and sign indicates direction (`+` moves right, `-` moves left). When oppositely moving asteroids collide (`+` meets `-`), the smaller one explodes, or both explode if equal in size. Return the final state of the asteroids after all possible collisions have resolved.

```
Input: asteroids = [5,10,-5]  
Output: [5,10]  
explaination: The 10 and -5 collide, destroying -5. The 5 and 10 move in the same direction and never collide.

Input: asteroids = [8,-8]  
Output: []  
explaination: The 8 and -8 collide and destroy each other because they have equal magnitudes.

Input: asteroids = [10,2,-5]  
Output: [10]  
explaination: The 2 and -5 collide, destroying 2 and leaving -5. Then 10 and -5 collide, destroying -5 and leaving 10.

```

## Constraints
- 2 <= asteroids.length <= 10^4
- -1000 <= asteroids[i] <= 1000
- asteroids[i] != 0

## Approach
Traverse the array in reverse (right to left) using two stacks: `n` for unresolved left-moving asteroids and `p` for surviving right-moving asteroids.
When encountering a left-moving asteroid (`< 0`), push its index onto `n` since it can collide with upcoming right-moving asteroids to its left.
When encountering a right-moving asteroid (`> 0`), simulate collisions against the top of `n`: pop smaller negative asteroids, explode both on equal magnitudes, or destroy the current asteroid if the top is larger.
If the right-moving asteroid clears all opposing collisions (`n` becomes empty), push it onto `p`; finally, collect surviving indices from both stacks and reconstruct the answer in original index order.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    std::vector<int> asteroidCollision(std::vector<int>& v) {
        int m = v.size();
        // n stores indices of left-moving asteroids (< 0)
        // p stores indices of surviving right-moving asteroids (> 0)
        std::stack<int> n, p;

        // Traverse from right to left to meet opposing asteroids in collision order
        for (int i = m - 1; i >= 0; i--) {
            if (v[i] < 0) {
                // Negative asteroid moves left; wait for any right-moving asteroids to its left
                n.push(i);
            } else {
                // Positive asteroid moves right; collides with nearest negative asteroids to its right
                while (!n.empty() && std::abs(v[n.top()]) < v[i]) {
                    // Top negative asteroid is smaller and destroyed
                    n.pop();
                } 
                if (!n.empty() && std::abs(v[n.top()]) == v[i]) {
                    // Both asteroids have equal magnitude and destroy each other
                    n.pop();
                    continue;
                }
                if (n.empty()) {
                    // Destroyed all opposing asteroids; safely survives moving right
                    p.push(i);
                }
                // If n is not empty and abs(v[n.top()]) > v[i], current asteroid is destroyed
            }
        }

        // Mark indices of all surviving asteroids from both stacks
        std::vector<int> vis(m, 0);
        // more code of marking....
        
        // Collect surviving asteroids maintaining original left-to-right relative order
        std::vector<int> ans;
        for (int i = 0; i < m; i++) {
            if (vis[i]) ans.push_back(v[i]);
        }
        return ans;
    }
};
```
---

# 402. Remove K Digits


## Problem
Given a numeric string `num` representing a non-negative integer and an integer `k`. Remove `k` digits to form the smallest possible integer value. Return the result as a string stripped of leading zeros, or `"0"` if no digits remain.


```
Input: num = "1432219", k = 3  
Output: "1219"  
explaination: Removing digits 4, 3, and 2 leaves 1219, which is the smallest possible number after 3 removals.

Input: num = "10200", k = 1  
Output: "200"  
explaination: Removing the first digit '1' leaves "0200", which simplifies to "200" after removing leading zeros.
```
## Constraints
- 1 <= k <= num.length <= 10^5
- `num` consists of only digits.
- `num` does not have any leading zeros except for the zero itself.

## Approach
To minimize the integer, digits at higher place values must be as small as possible.
Using a greedy monotonic stack, iterate through the string and pop any larger previous digits whenever a smaller digit is encountered and `k > 0`.
If removals remain after processing all digits (e.g., in already non-decreasing sequences), pop the excess digits from the end.
Finally, strip all leading zeros from the resulting string and return `"0"` if it is empty.

**Time:** O(N) | **Space:** O(N)


## Code
```cpp
class Solution {
public:
    string removeKdigits(string num, int k) {
        string res = ""; // Acts as a monotonic increasing stack

        for (char c : num) {
            // Greedily remove larger preceding digits
            while (!res.empty() && res.back() > c && k > 0) {
                res.pop_back();
                k--;
            }
            res.push_back(c);
        }

        // If removals remain, truncate from the least significant side (end)
        while (k > 0 && !res.empty()) {
            res.pop_back();
            k--;
        }

        // Strip leading zeros
        int nonZeroIdx = 0;
        while (nonZeroIdx < res.size() && res[nonZeroIdx] == '0') {
            nonZeroIdx++;
        }
        res = res.substr(nonZeroIdx);

        return res.empty() ? "0" : res;
    }
};
```

----
# 581. Shortest Unsorted Continuous Subarray

Given an integer array `nums`, you need to find one **continuous subarray** such that if you only sort this subarray in non-decreasing order, then the whole array will be sorted in non-decreasing order.

Return _the shortest such subarray and output its length_.

```
Input: nums = [2,6,4,8,10,9,15]
Output: 5
Explanation: You need to sort [6, 4, 8, 10, 9] in ascending order to make the whole array sorted in ascending order.
```

### Optimal Single-Pass / Two-Pass in $O(n)$ Time and $O(1)$ Space
Suppose the subarray that needs to be sorted starts at index `left` and ends at index `right`.
- For any element at index $i > \text{right}$, it must already be in its correct place. That means it must be greater than or equal to the **maximum element** seen to its left. Thus, the right boundary `right` is the **last (rightmost) index where `nums[i]` is strictly smaller than the maximum element seen so far from the left**.

- Similarly, for any element at index $i < \text{left}$, it must be smaller than or equal to the **minimum element** seen to its right. Thus, the left boundary `left` is the **first (leftmost) index where `nums[i]` is strictly greater than the minimum element seen so far from the right**.
    
If the array is already sorted, no such misplaced elements exist, and the answer is `0`. Otherwise, the length of the shortest subarray is `right - left + 1`.

---

# 907. Sum of Subarray Minimums

## Problem
Given an array of integers `arr`, compute the sum of the minimum elements across all contiguous subarrays. Each element contributes its value multiplied by the number of subarrays in which it serves as the minimum. Return the total accumulated sum modulo $10^9 + 7$.

```
Input: arr = [3,1,2,4]  
Output: 17  
explaination: Subarrays are [3], [1], [2], [4], [3,1], [1,2], [2,4], [3,1,2], [1,2,4], [3,1,2,4]. The minimums are 3, 1, 2, 4, 1, 1, 2, 1, 1, 1, which sum to 17.

Input: arr = [11,81,94,43,3]  
Output: 444  
explaination: Sum of the minimums across all valid subarrays equals 444 modulo 10^9 + 7.
```

## Constraints
- 1 <= arr.length <= 3 * 10^4
- 1 <= arr[i] <= 3 * 10^4

## Approach
Instead of generating subarrays, calculate how many subarrays have `arr[i]` as their minimum using a **Monotonic Stack**.  
For each element, determine the distance to the previous strictly smaller element (PLE) and the next smaller-or-equal element (NLE).  
Using strictly less on one side and less-or-equal on the other avoids double-counting duplicate values across subarrays.  
The number of valid subarrays where `arr[i]` is the minimum is `(i - ple) * (nle - i)`, contributing `arr[i] * (left_span * right_span)` to the total sum.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    int sumSubarrayMins(std::vector<int>& arr) {
        int n = arr.size();
        const int MOD = 1e9 + 7;
        std::vector<int> ple(n), nle(n);
        std::stack<int> st;

        // Find distance to Previous Less Element (strictly smaller)
        for (int i = 0; i < n; ++i) {
            while (!st.empty() && arr[st.top()] > arr[i]) {
                st.pop();
            }
            ple[i] = st.empty() ? (i + 1) : (i - st.top());
            st.push(i);
        }

        while (!st.empty()) st.pop();

        // Find distance to Next Less or Equal Element (to prevent duplicate counting)
        for (int i = n - 1; i >= 0; --i) {
            while (!st.empty() && arr[st.top()] >= arr[i]) {
                st.pop();
            }
            nle[i] = st.empty() ? (n - i) : (st.top() - i);
            st.push(i);
        }

        // Calculate total contribution of each element
        long long total_sum = 0;
        for (int i = 0; i < n; ++i) {
            long long count = (1LL * ple[i] * nle[i]) % MOD;
            total_sum = (total_sum + count * arr[i]) % MOD;
        }

        return total_sum;
    }
};
```
---
# Next Greater Element IV

## Problem
Given a 0-indexed integer array `nums`, find the second greater integer for each element. The second greater integer of `nums[i]` is `nums[j]` such that $j > i$, `nums[j] > nums[i]`, and there is exactly one index $k$ between $i$ and $j$ where `nums[k] > nums[i]`. If no such integer exists, return `-1`.


```
Input: `nums = [2,4,0,9,6]`  
Output: `[9,6,6,-1,-1]`  
explaination: 
- For index 0 (`2`), `4` is the first greater and `9` is the second greater integer.
- For index 1 (`4`), `9` is the first greater and `6` is the second greater integer.
- For index 2 (`0`), `9` is the first greater and `6` is the second greater integer.
- Indices 3 and 4 have no second greater integer, returning `-1`.

Input: `nums = [3,3]`  
Output: `[-1,-1]`  
explaination: Neither element has any integer greater than it to the right.

```


## Constraints
- `1 <= nums.length <= 10^5`
- `0 <= nums[i] <= 10^9`

## Approach
Use two monotonic decreasing stacks: `s1` for indices waiting for their first greater element, and `s2` for indices waiting for their second greater element. For each current value `nums[i]`, resolve elements in `s2` that are smaller than `nums[i]` (since `nums[i]` is their second greater element). Next, pop all elements from `s1` smaller than `nums[i]` and transfer them into `s2` preserving decreasing order, as `nums[i]` is their first greater element. Finally, push index `i` into `s1`.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp

class Solution {
public:
    std::vector<int> secondGreaterElement(std::vector<int>& nums) {
        int n = nums.size();
        std::vector<int> ans(n, -1);
        std::vector<int> s1; // Monotonic stack waiting for the 1st greater element
        std::vector<int> s2; // Monotonic stack waiting for the 2nd greater element

        for (int i = 0; i < n; ++i) {
            int x = nums[i];

            // 1. Resolve 2nd greater element for eligible indices in s2
            while (!s2.empty() && nums[s2.back()] < x) {
                ans[s2.back()] = x;
                s2.pop_back();
            }

            // 2. Identify indices in s1 that found their 1st greater element (x)
            int k = s1.size();
            while (k > 0 && nums[s1[k - 1]] < x) {
                --k;
            }

            // 3. Move indices s1[k..end] to s2 preserving decreasing order
            s2.insert(s2.end(), s1.begin() + k, s1.end());
            s1.erase(s1.begin() + k, s1.end());

            // 4. Push current index to s1 to await its 1st greater element
            s1.push_back(i);
        }

        return ans;
    }
};
```

---

# Find the Number of Subarrays Where Boundary Elements Are Maximum

## Problem
Given an array of positive integers `nums`, find the total number of subarrays where both the first and last elements are equal to the maximum element in that subarray.

```
Input: `nums = [1,4,3,3,2]`  
Output: `6`  
explaination: The 6 valid subarrays are `[1]`, `[4]`, `[3]`, `[3]`, `[2]` (all single elements), and `[3, 3]` (where both boundary elements equal the maximum `3`).

Input: `nums = [3,3,3]`  
Output: `6`  
explaination: Every contiguous subarray has boundary elements equal to the maximum `3`: three of length 1, two of length 2, and one of length 3 ($3 + 2 + 1 = 6$).
```

## Constraints
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`

## Approach
A subarray `nums[l..r]` is valid if and only if `nums[l] == nums[r]` and no element in between is strictly greater than `nums[l]`. We maintain a strictly decreasing monotonic stack of pairs `(value, count)`. For each element `x`, we pop all elements smaller than `x` since `x` blocks them from forming any future valid subarrays. If the top element equals `x`, the current element can pair with all previous unblocked instances plus itself (adding `count + 1` to the answer), after which we increment `count`; otherwise, we push `(x, 1)` and add `1`.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    long long numberOfSubarrays(std::vector<int>& nums) {
        long long ans = 0;
        // Monotonic stack storing pairs of {value, consecutive frequency without greater elements in-between}
        std::stack<std::pair<int, int>> st;

        for (int x : nums) {
            // Remove smaller elements because current element x breaks their validity for future subarrays
            while (!st.empty() && st.top().first < x) {
                st.pop();
            }

            // If current element matches the top, it can form subarrays with all existing counts
            if (!st.empty() && st.top().first == x) {
                ans += ++st.top().second;
            } else {
                st.push({x, 1});
                ans += 1;
            }
        }

        return ans;
    }
};
```
---

# Jump Game VII

## Problem
You are given a 0-indexed binary string `s` starting with `'0'`, and integers `minJump` and `maxJump`. Starting at index `0`, you can jump to index `j` if `s[j] == '0'` and `i + minJump <= j <= min(i + maxJump, s.length - 1)`. Determine if you can reach the last index `s.length - 1`.

```
Input: `s = "011010", minJump = 2, maxJump = 3`  
Output: `true`  
explaination: Index 0 can jump to index 3 (`0 + 3`), and index 3 can jump to index 5 (`3 + 2`), reaching the end.

Input: `s = "01101110", minJump = 2, maxJump = 3`  
Output: `false`  
explaination: You can jump from index 0 to index 3, but from index 3 all reachable indices within `[3 + 2, 3 + 3]` are `'1'`, making further movement impossible.
```

## Constraints
- `2 <= s.length <= 10^5`
- `s[i]` is either `'0'` or `'1'`
- `s[0] == '0'`
- `1 <= minJump <= maxJump < s.length`

## Approach
This problem is solved using Breadth-First Search (BFS) optimized with a sliding boundary to prevent redundant operations. Standard BFS could check the same indices multiple times leading to an $O(N \cdot \text{maxJump})$ bottleneck. By maintaining a pointer `further` that stores the maximum index already inspected, each jump interval's starting point is set to $\max(\text{further} + 1, \text{idx} + \text{minJump})$. This guarantees each index in `s` is examined and enqueued at most once.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    bool canReach(std::string s, int minJump, int maxJump) {
        int n = s.size();
        
        // Base case: if target is blocked, cannot reach
        if (s[n - 1] != '0') return false;

        std::queue<int> q;
        q.push(0);

        // Tracks the furthest index already scanned to avoid redundant visits
        int further = 0;

        while (!q.empty()) {
            int idx = q.front();
            q.pop();

            // Reached the destination
            if (idx == n - 1) return true;

            // Search range: skip already scanned elements up to 'further'
            int l = std::max(further + 1, idx + minJump);
            int r = std::min(idx + maxJump, n - 1);

            for (int k = l; k <= r; ++k) {
                if (s[k] == '0') {
                    q.push(k);
                }
            }

            // Update the furthest reached right boundary
            further = std::max(further, r);
        }

        return false;
    }
};
```

---

# Shortest Subarray with Sum at Least K

## Problem
Given an integer array `nums` and an integer `k`, return the length of the shortest non-empty subarray of `nums` with a sum of at least `k`. If no such subarray exists, return `-1`.

## Example (min 2)
Input: `nums = [2,-1,2], k = 3`  
Output: `3`  
explaination: The entire subarray `[2, -1, 2]` has a sum of 3, which is the shortest valid subarray.

Input: `nums = [1,2], k = 4`  
Output: `-1`  
explaination: There is no subarray with a sum greater than or equal to 4.

## Constraints
- `1 <= nums.length <= 10^5`
- `-10^5 <= nums[i] <= 10^5`
- `1 <= k <= 10^9`

## Approach
Compute the prefix sum array $P$ where subarray sum is $P[j] - P[i]$ for $j > i$. Use a monotonic double-ended queue storing candidate indices $i$ with strictly increasing prefix sums. For each index $j$, pop from the front while $P[j] - P[\text{dq.front()}] \ge k$ to record valid lengths (future endpoints will only produce longer lengths with that same start). Then pop from the back while $P[j] \le P[\text{dq.back()}]$, as $j$ provides a smaller prefix sum at a closer distance, before appending $j$.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    int shortestSubarray(std::vector<int>& nums, int k) {
        int n = nums.size();
        // Use 64-bit integers to prevent overflow in prefix sums
        std::vector<long long> prefix(n + 1, 0);
        for (int i = 0; i < n; ++i) {
            prefix[i + 1] = prefix[i] + nums[i];
        }

        std::deque<int> dq;
        int min_len = n + 1;

        for (int i = 0; i <= n; ++i) {
            // Shrink window from front when sum >= k
            while (!dq.empty() && prefix[i] - prefix[dq.front()] >= k) {
                min_len = std::min(min_len, i - dq.front());
                dq.pop_front();
            }

            // Maintain strictly increasing order of prefix sums in deque
            while (!dq.empty() && prefix[i] <= prefix[dq.back()]) {
                dq.pop_back();
            }

            dq.push_back(i);
        }

        return min_len <= n ? min_len : -1;
    }
};
```

---

# Number of Intersecting Interval Pairs II

## Problem
Given a 2D integer array `intervals` where `intervals[i] = [start_i, end_i]`, return the number of pairs `(i, j)` such that `i < j` and interval `i` intersects interval `j`. Two intervals $[a, b]$ and $[c, d]$ intersect if they share at least one common point (i.e., $\max(a, c) \le \min(b, d)$).

```
Input: intervals = [[1, 4], [2, 3], [5, 6]]  
Output: 1  
Explanation: Interval [1, 4] intersects [2, 3] since they overlap on [2, 3]. Interval [5, 6] does not overlap with any other interval.

Input: intervals = [[90, 98], [98, 98]]  
Output: 1  
Explanation: The two intervals share the endpoint 98, so they intersect at a single point.
```

## Constraints
- $1 \le \text{intervals.length} \le 10^5$
- $\text{intervals}[i].\text{length} == 2$
- $1 \le \text{intervals}[i][0] \le \text{intervals}[i][1] \le 10^9$

## Approach
Two intervals $[l_1, r_1]$ and $[l_2, r_2]$ do not intersect if and only if one is strictly before the other ($r_1 < l_2$ or $r_2 < l_1$). 
- **Complement Counting (`Total - Disjoint`):** The total number of pairs is $n(n - 1) / 2$. A pair $(A, B)$ is disjoint if and only if one finishes before the other starts. Sorting the end coordinates allows finding all intervals with $r < l_i$ using `lower_bound` in $O(\log n)$ per interval, giving the total count of non-overlapping pairs to subtract from total pairs.
- **Direct Counting with Binary Search:** Sort the intervals by their start time. For each interval $i$, any overlapping interval $j > i$ must satisfy $l_j \le r_i$. We locate the furthest candidate $j$ with $l_j \le r_i$ using binary search on start times, then subtract candidates within that range that have already ended before $l_i$ (or by querying start and end times).

**Time:** O(N log N) | **Space:** O(N)

## Code

### Approach 1: Total Pairs Minus Disjoint Pairs (Cleanest)

```cpp
class Solution {
public:
    long long countIntersectingIntervals(vector<vector<int>>& intervals) {
        long long n = intervals.size();
        vector<int> ends;
        ends.reserve(n);

        for (const auto& interval : intervals) {
            ends.push_back(interval[1]);
        }

        // Sort end points to quickly find intervals that finish before a given start time
        sort(ends.begin(), ends.end());

        long long non_intersecting = 0;
        for (int i = 0; i < n; i++) {
            int l = intervals[i][0];
            // Count intervals whose end time is strictly less than intervals[i]'s start time
            long long strictly_left = lower_bound(ends.begin(), ends.end(), l) - ends.begin();
            non_intersecting += strictly_left;
        }

        // Every non-intersecting pair has exactly one interval ending before the other starts
        long long total_pairs = n * (n - 1) / 2;
        return total_pairs - non_intersecting;
    }
};

```

### Approach 2: Direct Counting via Binary Search

```cpp
class Solution {
public:
    long long countIntersectingIntervals(vector<vector<int>>& intervals) {
        int n = intervals.size();
        vector<int> starts, ends;
        starts.reserve(n);
        ends.reserve(n);

        for (const auto& interval : intervals) {
            starts.push_back(interval[0]);
            ends.push_back(interval[1]);
        }

        sort(starts.begin(), starts.end());
        sort(ends.begin(), ends.end());

        long long double_counted_intersections = 0;
        for (int i = 0; i < n; i++) {
            int l = intervals[i][0];
            int r = intervals[i][1];

            // Count intervals strictly to the left: end < l
            int strictly_left = lower_bound(ends.begin(), ends.end(), l) - ends.begin();
            // Count intervals strictly to the right: start > r
            int strictly_right = starts.end() - upper_bound(starts.begin(), starts.end(), r);

            // Intervals overlapping with intervals[i], excluding itself
            int overlapping = (n - 1) - strictly_left - strictly_right;
            double_counted_intersections += overlapping;
        }

        // Each intersecting pair (i, j) is evaluated twice: once at i and once at j
        return double_counted_intersections / 2;
    }
};
```

---

# Count Pairs Whose Sum is Less than Target

## Problem
Given a 0-indexed integer array `nums` of length `n` and an integer `target`, return the number of pairs `(i, j)` such that `0 <= i < j < n` and `nums[i] + nums[j] < target`.

```
Input: nums = [-1, 1, 2, 3, 1], target = 2  
Output: 3  
explaination: The 3 valid pairs are (0, 1), (0, 2), and (0, 4) with sums 0, 1, and 0, which are all strictly less than 2.

Input: nums = [-6, 2, 5, -2, -7, -1, 3], target = -2  
Output: 10  
explaination: There are 10 unique index pairs whose elements sum to a value strictly less than -2.

```


## Constraints
- `1 <= nums.length == n <= 50`
- `-50 <= nums[i], target <= 50`

## Approach
Sort the array in non-decreasing order to apply the two-pointer technique with pointers at both ends (`left = 0`, `right = n - 1`). Since order of indices does not affect pair validity, if `nums[left] + nums[right] < target`, then `nums[left]` paired with any element between `left` and `right` will also produce a sum less than `target`. In that case, add `right - left` to the count and increment `left`; otherwise, decrement `right` to reduce the sum.

**Time:** O(N log N) | **Space:** O(1)

## Code
```cpp
#include <vector>
#include <algorithm>

class Solution {
public:
    int countPairs(std::vector<int>& nums, int target) {
        // Sort to use two-pointer logic; relative index order does not affect pair sums
        std::sort(nums.begin(), nums.end());
        
        int left = 0;
        int right = nums.size() - 1;
        int pair_count = 0;
        
        while (left < right) {
            if (nums[left] + nums[right] < target) {
                // All pairs (left, k) where left < k <= right have sum < target
                pair_count += (right - left);
                left++;
            } else {
                // Sum is too large, reduce the upper bound
                right--;
            }
        }
        
        return pair_count;
    }
};

```
---

# Find K Pairs with Smallest Sums

## Problem
Given two integer arrays `nums1` and `nums2` sorted in non-decreasing order and an integer `k`, return the `k` pairs `(nums1[i], nums2[j])` that have the smallest sums.

```

Input: nums1 = [1,7,11], nums2 = [2,4,6], k = 3  
Output: [[1,2],[1,4],[1,6]]  
explaination: The first 3 pairs with the smallest sums are [1,2] (sum 3), [1,4] (sum 5), and [1,6] (sum 7).

Input: nums1 = [1,1,2], nums2 = [1,2,3], k = 2  
Output: [[1,1],[1,1]]  
explaination: The first 2 pairs with the smallest sums are [1,1] (sum 2) and [1,1] (sum 2).
```


## Constraints
- `1 <= nums1.length, nums2.length <= 10^5`
- `-10^9 <= nums1[i], nums2[i] <= 10^9`
- `nums1` and `nums2` are both sorted in non-decreasing order.
- `1 <= k <= 10^4`
- `k <= nums1.length * nums2.length`

## Approach
Model the problem as a multiway merge of sorted streams using a min-heap (priority queue). Initialize the heap with the first pair of each row: `(nums1[i] + nums2[0], i, 0)` for `0 <= i < min(k, nums1.size())`. Repeatedly extract the minimum pair `(i, j)`, append `[nums1[i], nums2[j]]` to the answer, and push the next column candidate `(nums1[i] + nums2[j + 1], i, j + 1)` if `j + 1 < nums2.size()`. This explores states in strictly non-decreasing sum order without generating unneeded pairs.

**Time:** O(k log(min(k, n))) | **Space:** O(min(k, n))

### What the Concept Is Called
Depending on the context, you will see it referred to under three primary names:

1. **$K$-Way Merge Pattern:** Merging $K$ independent, monotonically non-decreasing streams into a single globally sorted stream using a Min-Heap of size at most $K$.
    
2. **Implicit / Virtual Sorted Matrix Traversal:** When applied to Cartesian products (like $nums1[i] + nums2[j]$), the problem represents an implicit 2D matrix $M$ where every row and every column is sorted:$$M[i][j] \le M[i][j+1] \quad \text{and} \quad M[i][j] \le M[i+1][j]$$
    Instead of materializing all $N \times M$ elements, a min-heap tracks the **active frontier** of candidate minimums.
3. **Dijkstra-Style Frontier Expansion (Best-First Search):** Starting at the minimal source state $(0, 0)$, we extract the cheapest state and relax its strictly increasing neighbors $(i+1, j)$ and $(i, j+1)$ without exploring unreachable/suboptimal branches.
## Code
```cpp
class Solution {
public:
    std::vector<std::vector<int>> kSmallestPairs(const std::vector<int>& nums1, 
                                                 const std::vector<int>& nums2, 
                                                 int k) {
        std::vector<std::vector<int>> result;
        if (nums1.empty() || nums2.empty() || k <= 0) return result;

        int n = nums1.size();
        int m = nums2.size();

        // Tuple represents: {sum, index_in_nums1, index_in_nums2}
        using Element = std::tuple<long long, int, int>;
        std::priority_queue<Element, std::vector<Element>, std::greater<Element>> min_heap;

        // Initialize heap with the first column of the first min(k, n) rows
        int initial_rows = std::min(k, n);
        for (int i = 0; i < initial_rows; ++i) {
            min_heap.emplace(static_cast<long long>(nums1[i]) + nums2[0], i, 0);
        }

        result.reserve(k);

        // Greedily extract the smallest pair and expand to the next element in that row
        while (!min_heap.empty() && result.size() < static_cast<size_t>(k)) {
            auto [sum, i, j] = min_heap.top();
            min_heap.pop();

            result.push_back({nums1[i], nums2[j]});

            // Advance pointer in nums2 for the current row
            if (j + 1 < m) {
                min_heap.emplace(static_cast<long long>(nums1[i]) + nums2[j + 1], i, j + 1);
            }
        }

        return result;
    }
};

```

---

# Furthest Building You Can Reach

## Problem
You are given an integer array `heights` representing building heights, an integer `bricks`, and an integer `ladders`. Moving from building `i` to `i + 1` requires either `heights[i + 1] - heights[i]` bricks or 1 ladder if the next building is taller; return the furthest building index (0-indexed) you can reach optimally.

```
Input: heights = [4,2,7,6,9,14,12], bricks = 5, ladders = 1  
Output: 4  
explaination: Jump to building 2 using 1 ladder (climb of 5), and jump to building 4 using 3 bricks. Remaining bricks (2) are insufficient for the next climb of 5 to reach building 5.

Input: heights = [4,12,2,7,3,18,20,3,19], bricks = 10, ladders = 2  
Output: 7  
explaination: Allocate the 2 ladders to the largest climbs (jumps of 8 and 15) and use 10 bricks across the smaller climbs (5 and 2) to reach building index 7.

```
## Constraints
- `1 <= heights.length <= 10^5`
- `1 <= heights[i] <= 10^6`
- `0 <= bricks <= 10^9`
- `0 <= ladders <= heights.length`

## Approach
Greedily allocate ladders to the largest climbs and bricks to the rest. Iterate through consecutive buildings and push positive height differences into a min-heap representing climbs covered by ladders. When heap size exceeds `ladders`, extract the minimum climb, assign it to bricks by subtracting its value from `bricks`, and terminate when `bricks < 0`. If all transitions are satisfied, the last building index is reached.

**Time:** O(N log(ladders)) | **Space:** O(ladders)

## Code
```cpp
class Solution {
public:
    int furthestBuilding(const std::vector<int>& heights, int bricks, int ladders) {
        // Min-heap to store the largest climbs allocated to ladders
        priority_queue<int, std::vector<int>, std::greater<int>> min_heap;

        for (int i = 0; i < heights.size() - 1; ++i) {
            int diff = heights[i + 1] - heights[i];

            if (diff > 0) {
                min_heap.push(diff);

                // If ladder capacity is exceeded, convert the smallest climb to use bricks
                if (min_heap.size() > ladders) {
                    bricks -= min_heap.top();
                    min_heap.pop();

                    // If bricks run out, we cannot reach building i + 1
                    if (bricks < 0) {
                        return i;
                    }
                }
            }
        }

        return heights.size() - 1;
    }
};

```

---

# Max Consecutive Ones III

## Problem
Given a binary array `nums` and an integer `k`, return the maximum number of consecutive `1`s in the array if you can flip at most `k` zeros to ones. This is equivalent to finding the longest contiguous subarray containing at most `k` zeros.

```
Input: nums = [1,1,1,0,0,0,1,1,1,1,0], k = 2  
Output: 6  
explaination: Flipping the 0s at indices 5 and 10 results in `nums` having 6 consecutive 1s from index 5 to 10 (`[1,1,1,1,1,1]`).

Input: nums = [0,0,1,1,0,0,1,1,1,0,1,1,0,0,0,1,1,1,1], k = 3  
Output: 10  
explaination: Flipping 0s at indices 5, 9, and 12 gives a sequence of 10 consecutive 1s from index 2 to 11.
```

## Constraints
- 1 <= nums.length <= 10^5
- nums[i] is either 0 or 1
- 0 <= k <= nums.length

## Approach
Use a dynamic sliding window with two pointers (`left` and `right`) tracking the count of zeros in `nums[left...right]`. Expand `right` across the array, decrementing `k` whenever a `0` enters the window. Whenever the count of zeros exceeds `k` (i.e., `k < 0`), slide `left` forward by one position, restoring `k` if the ejected element is a `0`. Because the window never shrinks below the maximum valid length found so far, `right - left` yields the maximum valid window size at completion.

**Time:** O(N) | **Space:** O(1)

## Code
```cpp
#include <vector>

class Solution {
public:
    int longestOnes(std::vector<int>& nums, int k) {
        int left = 0;
        int right = 0;
        int n = nums.size();

        for (right = 0; right < n; ++right) {
            // If we encounter a zero, use one flip allowance
            if (nums[right] == 0) {
                k--;
            }

            // If zero count exceeds allowance, shift the left boundary forward once.
            // The window size (right - left + 1) never decreases, preserving the max length.
            if (k < 0) {
                if (nums[left] == 0) {
                    k++;
                }
                left++;
            }
        }

        // The maximum window size achieved is right - left
        return right - left;
    }
};

```
---
# Count Number of Nice Subarrays

## Problem
Given an array of integers `nums` and an integer `k`, return the number of continuous subarrays that contain exactly `k` odd numbers.

```
Input: nums = [1,1,2,1,1], k = 3  
Output: 2  
explaination: The subarrays with 3 odd numbers are [1,1,2,1] and [1,2,1,1].

Input: nums = [2,4,6], k = 1  
Output: 0  
explaination: There are no odd numbers in the array, so no subarray can contain 1 odd number.
```

## Constraints
- 1 <= nums.length <= 50000
- 1 <= nums[i] <= 100000
- 1 <= k <= nums.length

## Approach
The problem asks for subarrays with exactly $k$ odd numbers, which is equivalent to `atMost(k) - atMost(k - 1)`. We use a two-pointer sliding window to count subarrays with at most $k$ odd elements. A left pointer $l$ iterates through the array while a right pointer $r$ expands until the window contains more than $k$ odd numbers. For each starting index $l$, the window contributes $r - l$ valid subarrays ending at or before $r$.

**Time:** O(N) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    // Helper function to count subarrays containing at most k odd numbers
    int atmost(const vector<int>& v, int k) {
        if (k < 0) return 0;
        int n = v.size();
        int r = 0, cnt = 0, ans = 0;

        for (int l = 0; l < n; l++) {
            // Expand right pointer while odd count is within limit
            while (r < n && cnt + (v[r] & 1) <= k) {
                cnt += (v[r] & 1);
                r++;
            }
            // Add all valid subarrays starting at index l
            ans += (r - l);
            // Remove outgoing element from the window
            if (r > l) {
                cnt -= (v[l] & 1);
            } else {
                r = l + 1; // Catch r up if the window is empty
            }
        }
        return ans;
    }

    int numberOfSubarrays(vector<int>& v, int k) {
        // Exactly k = at most k - at most (k - 1)
        return atmost(v, k) - atmost(v, k - 1);
    }
};

```
---
# 713. Subarray Product Less Than K

## Problem
Given an array of positive integers `nums` and an integer `k`, return the number of contiguous subarrays where the product of all elements is strictly less than `k`.

```
Input: nums = [10, 5, 2, 6], k = 100  
Output: 8  
explaination: The 8 valid subarrays with product strictly less than 100 are [10], [5], [2], [6], [10, 5], [5, 2], [2, 6], and [5, 2, 6]. Note that [10, 5, 2] has a product of 100, which is not strictly less than 100.

Input: nums = [1, 2, 3], k = 0  
Output: 0  
explaination: Since all elements are positive integers (>= 1), every subarray has a product of at least 1, so no subarray product is strictly less than 0.
```

## Constraints
- `1 <= nums.length <= 3 * 10^4`
- `1 <= nums[i] <= 1000`
- `0 <= k <= 10^6`

## Approach
Because all array elements are positive integers, subarray products are monotonically non-decreasing as the window expands. We use a sliding window (two pointers): for each left pointer `l`, extend the right pointer `r` as far as possible while keeping the product strictly less than `k`. Every valid window bounded between `l` and `r` yields `r - l + 1` valid contiguous subarrays starting at index `l`. We then divide out `nums[l]` from the product before advancing `l`.

**Time:** O(N) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    int numSubarrayProductLessThanK(vector<int>& v, int k) {
        int n = v.size();
        int r = -1;
        long long mul = 1;
        int ans = 0;
        
        // If k <= 1, no product of positive integers can be strictly less than k
        if (k <= 1) return 0;
        
        for (int l = 0; l < n; l++) {
            // Expand the right boundary while the product remains less than k
            while (r < n && mul < k) {
                r++;
                if (r < n) mul *= v[r];
            }
            // Step back once the product exceeds or reaches k
            if (r < n) mul /= v[r];
            r--;
            
            // Count valid subarrays starting at index l
            ans += max(0, r - l + 1);
            
            // Shrink window from the left for the next iteration
            if (r >= l) {
                mul /= v[l];
            } else {
                r = l; 
            }
        }
        return ans;
    }
};
```

---
# 1695. Maximum Erasure Value

## Problem
Given an array of positive integers `nums`, you want to erase a contiguous subarray containing only unique elements. The score obtained is the sum of its elements; return the maximum score possible among all valid subarrays.

```
Input: nums = [4, 2, 4, 5, 6]  
Output: 17  
explaination: The optimal subarray containing only unique elements is [2, 4, 5, 6] with a sum of 2 + 4 + 5 + 6 = 17.

Input: nums = [5, 2, 1, 2, 5, 2, 1, 2, 5]  
Output: 8  
explaination: The optimal subarrays containing unique elements are [5, 2, 1] or [1, 2, 5], both giving a maximum sum of 8.
```

## Constraints
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^4`

## Approach
We use a sliding window (two pointers) coupled with a hash set to enforce the unique-element condition. For each left boundary `l`, expand the right pointer `r` as far as possible while `nums[r + 1]` does not duplicate any value already in the window, accumulating their values in a running sum. After updating the global maximum sum, we remove `nums[l]` from the set and subtract it from the running sum before advancing `l`.

**Time:** O(N) | **Space:** O(min(N, U)) = O(N) where U is the number of unique elements

## Code
```cpp
class Solution {
public:
    int maximumUniqueSubarray(vector<int>& nums) {
        int n = nums.size();
        int r = -1;
        int sum = 0;
        int ans = 0;
        unordered_set<int> seen;
        
        for (int l = 0; l < n; l++) {
            // Expand right boundary while elements remain unique
            while (r + 1 < n && !seen.count(nums[r + 1])) {
                r++;
                seen.insert(nums[r]);
                sum += nums[r];
            }
            
            // Record maximum sum of unique subarray
            ans = max(ans, sum);
            
            // Shrink window from the left for next iteration
            seen.erase(nums[l]);
            sum -= nums[l];
        }
        return ans;
    }
};

```
---

# 295. Find Median from Data Stream


## Problem
Design a data structure that continuously accepts integers from a dynamic data stream and returns the running median at any point in $O(1)$ time. If the count of inserted numbers is odd, the median is the middle value; if even, it is the average of the two middle values.

```
Input:
["MedianFinder", "addNum", "addNum", "findMedian", "addNum", "findMedian"]
[[], [1], [2], [], [3], []]  
Output:
[null, null, null, 1.5, null, 2.0]  
explaination: After adding 1 and 2, the sorted array is [1, 2], so the median is (1 + 2) / 2 = 1.5. After adding 3, the sorted array is [1, 2, 3], so the median is 2.0.
```

## Constraints
- `-10^5 <= num <= 10^5`
- There will be at least one element in the data structure before calling `findMedian`.
- At most `5 * 10^4` calls will be made to `addNum` and `findMedian`.


## Approach
Divide the sorted stream into two halves using two heaps: a max-heap (`small`) for the lower half and a min-heap (`large`) for the upper half. Each incoming number is filtered through `small` into `large`, then rebalanced back into `small` whenever `large` has more elements. This maintains two invariants: all elements in `small` are $\le$ all elements in `large`, and `small.size()` is either equal to or exactly one greater than `large.size()`. The median is directly retrieved from `small.top()` when odd, or the average of both tops when even.

**Time:** O(log N) for `addNum`, O(1) for `findMedian` | **Space:** O(N)


## Code
```cpp
class MedianFinder {
private:
    // Max-heap stores the smaller half of the numbers
    priority_queue<int> small;
    // Min-heap stores the larger half of the numbers
    priority_queue<int, vector<int>, greater<int>> large;

public:
    MedianFinder() {}

    void addNum(int num) {
        // Step 1: Filter through max-heap to route the largest element to min-heap
        small.push(num);
        large.push(small.top());
        small.pop();

        // Step 2: Maintain size invariant: small.size() >= large.size()
        if (large.size() > small.size()) {
            small.push(large.top());
            large.pop();
        }
    }

    double findMedian() {
        // Odd number of elements: small holds the median
        if (small.size() > large.size()) {
            return small.top();
        }
        // Even number of elements: average of both tops
        return (small.top() + large.top()) / 2.0;
    }
};

```

---

# Sliding Window Median

## Problem
Given an integer array `nums` and a sliding window of size `k` moving from left to right, return the median of the elements inside the window at each step. The median is the middle value after sorting (or the average of the two middle values if `k` is even).

```
Input: nums = [1,3,-1,-3,5,3,6,7], k = 3  
Output: [1.00000,-1.00000,-1.00000,3.00000,5.00000,6.00000]  
explaination: As the window of length 3 slides across the array, elements in each window are sorted to find the middle element.
```

## Constraints
- `1 <= k <= nums.length <= 10^5`
- `-2^31 <= nums[i] <= 2^31 - 1`

## Approach
Maintain two balanced multisets: `s2` (a max-heap equivalent storing the smaller half) and `s1` (a min-heap equivalent storing the larger half).  
Each incoming element is routed between the sets to keep them sorted, and the oldest element leaving the window is removed via `find()` and `erase()`.  
The sets are then rebalanced so that `s2` contains either the same number of elements as `s1` (if `k` is even) or exactly one more (if `k` is odd).  
The median is retrieved in $O(1)$ from the top elements of `s2` and `s1`.

**Time:** O(n log k) | **Space:** O(k)

## Code
```cpp
using namespace std;

class Solution {
public:
    vector<double> medianSlidingWindow(vector<int>& v, int k) {
        int n = v.size();
        multiset<int>s1; // min-heap for the larger half
        multiset<int, greater<int>>s2; // max-heap for the smaller half
        vector<double>ans;
        if(k == 1){
            for(int i = 0; i<n; i++){
                ans.push_back((double)v[i]);
            }
            return ans;
        }
        for(int i = 0; i<n; i++){
            // Insert incoming element through s2 into s1 to keep halves partitioned
            s2.insert(v[i]);
            auto it = s2.begin();
            s1.insert(*it);
            s2.erase(it);

            // Remove the element exiting the sliding window
            if(i >= k){
                int x = v[i - k];
               auto it = s2.find(x);
                if (it != s2.end()) {
                    s2.erase(it);
                } else {
                    s1.erase(s1.find(x));
                }
            }

            // Rebalance sizes so s2 has either size equal to s1 or size + 1
            while(s2.size() > s1.size() + 1){
                auto it = s2.begin();
                s1.insert(*it);
                s2.erase(it);
            }
            while(s1.size() > s2.size()){
                auto it = s1.begin();
                s2.insert(*it);
                s1.erase(it);
            }

            // Record the current window's median
            if (i >= k - 1) {
                if (k % 2 == 1) {
                    ans.push_back((double)*s2.begin());
                } else {
                    ans.push_back(((double)*s2.begin() + *s1.begin()) / 2.0);
                }
            }
        }
        return ans;
    }
};
```

---

# ⭐Range Sum of Sorted Subarray Sums

## Problem
Given an array `nums` of $n$ positive integers, compute the sum of all non-empty continuous subarrays, sort these sums in non-decreasing order, and return the sum of the elements from index `left` to `right` (1-indexed, inclusive) in the sorted array modulo $10^9 + 7$.

```
Input: nums = [1,2,3,4], n = 4, left = 1, right = 5  
Output: 13  
explaination: All continuous subarray sums sorted are [1, 2, 3, 3, 4, 5, 6, 7, 9, 10]. The sum of numbers from index 1 to 5 is 1 + 2 + 3 + 3 + 4 = 13.
```

## Constraints
- n == nums.length
- 1 <= n <= 10^5
- 1 <= nums[i] <= 100
- 1 <= left <= right <= n * (n + 1) / 2

## Approach
Reduce the range query to prefix reductions: $\text{RangeSum}(left, right) = F(right) - F(left - 1)$, where $F(k)$ computes the sum of the $k$ smallest subarray sums. 

To compute $F(k)$:
1. **Binary Search for the $k$-th Smallest Sum ($X$):** Subarray sums range in $[1, \sum \text{nums}]$. Binary search for the minimum value $X$ such that the count of subarrays with sum $\le X$ is at least $k$.
2. **Two Pointers for Count and Sum:** Since all elements are strictly positive, prefix sums $P$ are strictly increasing ($P[0] < P[1] < \dots < P[n]$). For every right boundary $j$, find the smallest left boundary $i$ such that $P[j] - P[i] \le \text{target}$. Every starting index $t \in [i, j-1]$ yields a valid subarray sum $P[j] - P[t] \le \text{target}$, giving $(j - i)$ valid subarrays ending at $j$.
3. **Derivation of the Window Sum Equation:**
This means **all** subarrays ending at $j-1$ that start at any $t \in [i, j-1]$ have a sum $\le \text{target}$.
How many such subarrays exist? Exactly **$(j - i)$** subarrays:
- Starts at $i$: $P[j] - P[i]$
- Starts at $i+1$: $P[j] - P[i+1]$
- Starts at $i+2$: $P[j] - P[i+2]$
- $\dots$
- Starts at $j-1$: $P[j] - P[j-1]$
   Summing all $(j - i)$ valid subarrays ending at $j$:
   $$\sum_{t=i}^{j-1} (P[j] - P[t]) = \sum_{t=i}^{j-1} P[j] - \sum_{t=i}^{j-1} P[t]$$
   Since $P[j]$ is constant across all $(j - i)$ terms of the summation:
   $$\sum_{t=i}^{j-1} P[j] = \underbrace{P[j] + P[j] + \dots + P[j]}_{(j - i) \text{ times}} = (j - i) \cdot P[j]$$
   Substituting back yields:
   $$\sum_{t=i}^{j-1} (P[j] - P[t]) = (j - i) \cdot P[j] - \sum_{t=i}^{j-1} P[t]$$
   $\sum_{t=i}^{j-1} P[t]$ is evaluated in $\mathcal{O}(1)$ using a prefix-sum-of-prefix-sums array $PP$, where $PP[x] = \sum_{m=0}^{x-1} P[m]$, giving $\sum_{t=i}^{j-1} P[t] = PP[j] - PP[i]$.
4. **Handling Duplicates of $X$:** Collect all subarrays with sum $\le X - 1$, then add $(k - \text{count}) \times X$ to account for subarrays having a sum exactly equal to $X$.

**Time:** O(n log(sum(nums))) | **Space:** O(n)

## Code
```cpp
class Solution {
    const int MOD = 1e9 + 7;

    // Returns {count, sum} of all subarrays with sum <= target
    pair<long long, long long> countAndSum(int n, const vector<long long>& P, 
                                           const vector<long long>& PP, long long target) {
        long long count = 0;
        long long total_sum = 0;
        int i = 0;

        for (int j = 1; j <= n; ++j) {
            while (i < j && P[j] - P[i] > target) {
                ++i;
            }
            // All subarrays starting at t in [i, j-1] satisfy P[j] - P[t] <= target
            long long cnt = j - i;
            count += cnt;
            // Evaluate sum_{t=i}^{j-1} P[t] via prefix sum of prefix sums (PP)
            long long sum_P = PP[j] - PP[i];
            total_sum += cnt * P[j] - sum_P;
        }

        return {count, total_sum};
    }

    // Calculates the sum of the first k smallest subarray sums
    long long sumOfFirstK(int n, const vector<long long>& P, 
                         const vector<long long>& PP, long long k) {
        if (k == 0) return 0;

        long long low = 1, high = P[n];
        long long X = high;

        // Binary search for the k-th smallest subarray sum X
        while (low <= high) {
            long long mid = low + (high - low) / 2;
            if (countAndSum(n, P, PP, mid).first >= k) {
                X = mid;
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }

        // Sum of all subarrays strictly smaller than X
        auto [cnt, total_sum] = countAndSum(n, P, PP, X - 1);
        // Include remaining (k - cnt) subarrays that have sum equal to X
        return total_sum + (k - cnt) * X;
    }

public:
    int rangeSum(vector<int>& nums, int n, int left, int right) {
        // Standard prefix sums P: P[k] = sum(nums[0...k-1])
        vector<long long> P(n + 1, 0);
        for (int i = 0; i < n; ++i) {
            P[i + 1] = P[i] + nums[i];
        }

        // Prefix sum of prefix sums PP: PP[x] = sum(P[0...x-1])
        vector<long long> PP(n + 2, 0);
        for (int i = 0; i <= n; ++i) {
            PP[i + 1] = PP[i] + P[i];
        }

        long long right_sum = sumOfFirstK(n, P, PP, right);
        long long left_sum = sumOfFirstK(n, P, PP, left - 1);

        return ((right_sum - left_sum) % MOD + MOD) % MOD;
    }
};

```

----

# Maximum Performance of a Team

## Problem
Given $n$ engineers with given speeds and efficiencies, select at most $k$ engineers to form a team that maximizes performance, defined as the sum of selected engineers' speeds multiplied by the minimum efficiency among them. Return the maximum performance modulo $10^9 + 7$.

```
Input: n = 6, speed = [2,10,3,1,5,8], efficiency = [5,4,3,9,7,2], k = 2  
Output: 60  
explaination: Engineer 2 (speed = 10, efficiency = 4) and Engineer 5 (speed = 5, efficiency = 7) give (10 + 5) * min(4, 7) = 15 * 4 = 60.
```
## Constraints
- 1 <= k <= n <= 10^5
- speed.length == n
- efficiency.length == n
- 1 <= speed[i] <= 10^5
- 1 <= efficiency[i] <= 10^8

## Approach
Sort engineers in descending order of efficiency so that when considering engineer $i$, their efficiency $E_i$ acts as the candidate minimum efficiency, while all previously visited engineers have efficiency $\ge E_i$. Use a min-heap to maintain at most $k$ of the largest speeds seen so far. If the heap size exceeds $k$, pop the smallest speed and subtract it from the running speed sum. 

⭐
Even if the popped speed happens to belong to engineer $i$ itself, the candidate calculation `speed_sum * E_i` remains valid: 
- Because engineers are sorted by efficiency in descending order ($E_0 \ge E_1 \ge \dots \ge E_i$), every single engineer currently in the heap has an efficiency **$\ge E_i$**.
- If $S_i$ is popped, the $k$ engineers left in the heap are the **exact same $k$ engineers** that were in the heap in the previous iteration.
- Let their actual minimum efficiency be $E_{\text{team}}$. Since they were all picked before index $i$, we know:$$E_{\text{team}} \ge E_i$$
- In an earlier iteration, the exact team formed by these $k$ engineers was already evaluated as:$$\text{Earlier Performance} = \text{speed\_sum} \times E_{\text{team}}$$
- When $S_i$ gets popped, our formula computes:$$\text{current\_perf} = \text{speed\_sum} \times E_i$$

Because $E_i \le E_{\text{team}}$
$$\text{current\_perf} = \text{speed\_sum} \times E_i \;\le\; \text{speed\_sum} \times E_{\text{team}} \;\le\; \text{max\_perf}$$

The value calculated is an **underestimate of a valid configuration that was already evaluated and recorded**. It will never exceed `max_perf`, so it can never produce a false answer or corrupt the result.

**Time:** O(n log n) | **Space:** O(n)

## Code
```cpp
class Solution {
public:
    int maxPerformance(int n, vector<int>& speed, vector<int>& efficiency, int k) {
        const int MOD = 1e9 + 7;

        // Pair engineers as {efficiency, speed}
        vector<pair<int, int>> engineers(n);
        for (int i = 0; i < n; ++i) {
            engineers[i] = {efficiency[i], speed[i]};
        }

        // Sort descending by efficiency
        sort(engineers.rbegin(), engineers.rend());

        // Min-heap to maintain the k highest speeds encountered
        priority_queue<int, vector<int>, greater<int>> min_heap;

        long long speed_sum = 0;
        long long max_perf = 0;

        for (const auto& [eff, spd] : engineers) {
            min_heap.push(spd);
            speed_sum += spd;

            // Retain at most k engineers
            if (min_heap.size() > k) {
                speed_sum -= min_heap.top();
                min_heap.pop();
            }

            // eff serves as the minimum efficiency for the current subset
            max_perf = max(max_perf, speed_sum * eff);
        }

        return max_perf % MOD;
    }
};

```

---
## `std::set`, `lower_bound`, and Safe Erasure

#### 1. `lower_bound` in `std::set`
- **Definition:** Finds the first element **$\ge target$** (not strictly less).    
- **Return value:** An iterator to that element, or `s.end()` if no such element exists.
- **Critical Rule:** Always use the member function `s.lower_bound(val)` instead of `std::lower_bound(s.begin(), s.end(), val)`.
 
    - `s.lower_bound(...)`: **$O(\log N)$** (traverses the tree directly).
    - `std::lower_bound(...)`: **$O(N)$** (bidirectional iterators cannot jump; steps node-by-node).        
```cpp
set<int> s = {10, 20, 30};
auto it = s.lower_bound(20); // Points to 20
auto it = s.lower_bound(25); // Points to 30
```

## 2. Compound Types (`pair`, `vector`) in `std::set`
- **Ordering:** Compared **lexicographically** by default:
    - `pair<A, B>`: compares `.first` first; compares `.second` only if `.first` matches.
    - `vector<T>`: compares index-by-index (`a[0]` vs `b[0]`, then `a[1]` vs `b[1]`, etc.).
- **Target Querying (Prefix Match):** To find the first element where the primary field is $\ge X$, use the minimal possible sentinel value (`INT_MIN` or `-1`) for trailing fields.

```cpp
set<pair<int, int>> s; // stores {value, id}

// Find first entry where value >= X:
auto it = s.lower_bound({X, INT_MIN});
```

## 3. Iterator Invalidation & Safe Erasure
- **Under the Hood:** `std::set` is a self-balancing binary search tree (Red-Black tree). Each node is dynamically allocated on the heap.
- **The Problem:** Calling `s.erase(it)` deallocates the current node. The iterator `it` becomes a dangling pointer.
```cpp
s.erase(it); 
it++; // UNDEFINED BEHAVIOR: reading deallocated memory!
```
- **The Solution:** In C++11 and later, `set::erase` returns an iterator to the **immediate next element** in sorted order.    
```cpp
it = s.erase(it); // Erases current node AND advances 'it' to the next
```
### Safe Iteration & Erasure Template

```cpp
auto it = s.lower_bound({L, INT_MIN});

while (it != s.end() && it->first <= R) {
    // Process current element:
    int id = it->second;
    
    // Erase and advance safely (do NOT write it++):
    it = s.erase(it);
}
```
---


# Minimum Interval to Include Each Query


## Problem
Given a list of intervals `[left, right]` and a list of query points, determine the smallest size (`right - left + 1`) of an interval containing each query. If no interval contains a given query point, the answer for that query is -1.

```
Input: intervals = [[1,4],[2,4],[3,6],[4,4]], queries = [2,3,4,5]  
Output: [3,3,1,4]  
explaination: 2 is contained in [2,4] (size 3). 3 is contained in [2,4] (size 3). 4 is contained in [4,4] (size 1). 5 is contained in [3,6] (size 4).
```

## Constraints
- 1 <= intervals.length <= 10^5
- 1 <= queries.length <= 10^5
- intervals[i].length == 2
- 1 <= left_i <= right_i <= 10^7
- 1 <= queries[j] <= 10^7


## Approach
Sort intervals by their start points and sort queries in ascending order while preserving their original indices. Use a min-heap storing `{size, right_bound}` pairs to track valid active intervals. For each query, push all intervals starting at or before the query point, discard expired intervals whose right bound is strictly less than the query, and query the top of the heap for the minimum size.

**Time:** O(N log N + M log M) | **Space:** O(N + M)


## Code
```cpp
#include <vector>
#include <queue>
#include <algorithm>

using namespace std;

class Solution {
public:
    vector<int> minInterval(vector<vector<int>>& intervals, vector<int>& queries) {
        int n = intervals.size();
        int m = queries.size();

        // Sort intervals by start boundary
        sort(intervals.begin(), intervals.end());

        // Pair queries with their original indices and sort by query point
        vector<pair<int, int>> sortedQueries(m);
        for (int i = 0; i < m; ++i) {
            sortedQueries[i] = {queries[i], i};
        }
        sort(sortedQueries.begin(), sortedQueries.end());

        // Min-heap to store active intervals as {interval_size, right_endpoint}
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> minHeap;
        vector<int> ans(m, -1);

        int idx = 0;
        for (const auto& [qVal, origIdx] : sortedQueries) {
            // Add all intervals that start before or at the current query
            while (idx < n && intervals[idx][0] <= qVal) {
                int size = intervals[idx][1] - intervals[idx][0] + 1;
                minHeap.push({size, intervals[idx][1]});
                idx++;
            }

            // Remove intervals from the heap that cannot cover the current query
            while (!minHeap.empty() && minHeap.top().second < qVal) {
                minHeap.pop();
            }

            // The top interval has the minimum size covering the current query
            if (!minHeap.empty()) {
                ans[origIdx] = minHeap.top().first;
            }
        }

        return ans;
    }
};
```

---

# Maximum Fruits Harvested After at Most K Steps

## Problem
You are given a sorted 2D array `fruits` where `fruits[i] = [position, amount]`, a starting coordinate `startPos`, and an integer `k`. You can walk at most `k` steps along an infinite x-axis from `startPos`, collecting all fruits at any visited position. Return the maximum total number of fruits you can harvest.


Input: fruits = `[[2,8],[6,3],[8,6]]`, startPos = 5, k = 4  
![[Pasted image 20261015130656.png]]
Output: 9  
explaination: Move right to position 6 (1 step) to harvest 3 fruits, then right to position 8 (2 steps) to harvest 6 fruits. Total steps = 3 <= 4, total fruits = 9.

Input: fruits =` [[0,9],[4,1],[5,7],[6,2],[7,4],[10,9]]`, startPos = 5, k = 4  
![[Pasted image 20261015130712.png|517]]
Output: 14  
explaination: Harvest 7 fruits at starting position 5, walk left to position 4 (1 step) to harvest 1 fruit, then walk right to position 7 (3 steps) to harvest 2 + 4 fruits. Total steps = 4 <= 4, total fruits = 14.


## Constraints
- `1 <= fruits.length <= 10^5`
- `fruits[i].length == 2`
- `0 <= startPos, position_i <= 2 * 10^5`
- `position_{i-1} < position_i` for any `i > 0`
- `1 <= amount_i <= 10^4`
- `0 <= k <= 2 * 10^5`

## Approach
Any valid movement from `startPos` within at most $k$ steps will cover a continuous range of positions $[L, R]$. To harvest all fruits lying within an interval $[L, R]$:
1. **Both $L$ and $R$ are to the right of `startPos`** ($startPos \le L \le R$):
    $$\text{Steps} = R - startPos$$
    . **Both $L$ and $R$ are to the left of `startPos`** ($L \le R \le startPos$):
    $$\text{Steps} = startPos - L$$
2. **The interval contains `startPos`** ($L \le startPos \le R$):
    You can either walk left to $L$ first and then turn around to $R$, or walk right to $R$ first and turn around to $L$:$$\text{Steps} = (R - L) + \min(startPos - L, R - startPos)$$
All three cases unify cleanly into a single formula for the minimum steps needed to cover $[L, R]$:
$$\text{cost}(L, R) = (R - L) + \min(\vert{}startPos - L\vert{}, \vert{}startPos - R\vert{})$$

because you travel the span once and double back to/from the closer end. Since expanding `r` never decreases the cost and incrementing `l` never increases it, we can maintain the maximum fruit sum using a monotonic sliding window.

**Time:** O(N) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    int maxTotalFruits(vector<vector<int>>& fruits, int startPos, int k) {
        int n = fruits.size();
        int left = 0;
        int currentSum = 0;
        int maxFruits = 0;

        // Calculates minimum steps to cover interval [fruits[l][0], fruits[r][0]]
        auto getCost = [&](int l, int r) -> int {
            int L = fruits[l][0];
            int R = fruits[r][0];
            return (R - L) + min(abs(startPos - L), abs(startPos - R));
        };

        for (int right = 0; right < n; ++right) {
            currentSum += fruits[right][1];

            // Shrink window from the left until the interval is reachable within k steps
            while (left <= right && getCost(left, right) > k) {
                currentSum -= fruits[left][1];
                ++left;
            }

            maxFruits = max(maxFruits, currentSum);
        }

        return maxFruits;
    }
};
```

---

# Insertion in a Singly Linked List
### Problem Summary
Insert a new node with a given value into a singly linked list at one of three positions:
1. **Front/Head:** Insert before the current head, making the new node the new head.
2. **End/Tail:** Traverse to the last node and link it to the new node.
3. **Specific Position:** Traverse to position `pos - 1` and insert the new node between the current node and its successor.

**Time:** O(1) for head insertion, O(N) for insertion at a specific position or end | **Space:** O(1) auxiliary space

## Code
```cpp
// Definition for singly-linked list node
struct Node {
    int data;
    Node* next;
    Node(int val) : data(val), next(nullptr) {}
};

// Optimal O(1) insertion at the front of the list
Node* insertAtHead(Node* head, int val) {
    Node* newNode = new Node(val);
    newNode->next = head;
    return newNode; // New node becomes the new head
}

// Optimal O(N) insertion at the end of the list
Node* insertAtEnd(Node* head, int val) {
    Node* newNode = new Node(val);
    
    // If list is empty, new node becomes the head
    if (!head) return newNode;

    // Traverse to the last node
    Node* curr = head;
    while (curr->next != nullptr) {
        curr = curr->next;
    }
    curr->next = newNode;
    return head;
}

// Optimal O(N) insertion at a specific 1-based position
Node* insertAtPosition(Node* head, int val, int pos) {
    // If inserting at the first position or list is empty
    if (pos <= 1 || !head) {
        return insertAtHead(head, val);
    }

    Node* curr = head;
    // Traverse to the node right before the desired position (pos - 1)
    for (int i = 1; i < pos - 1 && curr->next != nullptr; ++i) {
        curr = curr->next;
    }

    // Insert new node after curr
    Node* newNode = new Node(val);
    newNode->next = curr->next;
    curr->next = newNode;

    return head;
}

```

---

### Problem Summary
Delete a node from a singly linked list at one of three primary locations:
1. **Front/Head:** Advance head to `head->next` and deallocate the old head node.
2. **End/Tail:** Traverse to the second-to-last node, deallocate the last node, and set the second-to-last node's `next` pointer to `nullptr`.
3. **Specific Position:** Traverse to the node at position `pos - 1`, update its `next` pointer to bypass the target node, and deallocate the target node.

**Time:** O(1) for head deletion, O(N) for end or specific position deletion | **Space:** O(1) auxiliary space

## Code
```cpp
// Definition for singly-linked list node
struct Node {
    int data;
    Node* next;
    Node(int val) : data(val), next(nullptr) {}
};

// Optimal O(1) deletion at the front of the list
Node* deleteAtHead(Node* head) {
    if (!head) return nullptr;

    Node* temp = head;
    head = head->next;
    delete temp; // Free memory of the original head

    return head;
}

// Optimal O(N) deletion at the end of the list
Node* deleteAtEnd(Node* head) {
    // Empty list or single node case
    if (!head) return nullptr;
    if (!head->next) {
        delete head;
        return nullptr;
    }

    // Traverse to the second-to-last node
    Node* curr = head;
    while (curr->next->next != nullptr) {
        curr = curr->next;
    }

    // Free the last node and unlink
    delete curr->next;
    curr->next = nullptr;

    return head;
}

// Optimal O(N) deletion at a specific 1-based position
Node* deleteAtPosition(Node* head, int pos) {
    if (!head || pos < 1) return head;

    // Base case: delete head
    if (pos == 1) {
        return deleteAtHead(head);
    }

    // Traverse to the (pos - 1)-th node
    Node* curr = head;
    for (int i = 1; i < pos - 1 && curr->next != nullptr; ++i) {
        curr = curr->next;
    }

    // If pos is out of bounds
    if (!curr->next) return head;

    // Unlink target node and free memory
    Node* target = curr->next;
    curr->next = target->next;
    delete target;

    return head;
}
```

---
## Linked List Fast-Slow Pointers

### 1. Middle of the Linked List
Given the `head` of a singly linked list, return _the middle node of the linked list_.
If there are two middle nodes, return **the second middle** node.

```cpp
ListNode* middleNode(ListNode* head) {
	ListNode *slow = head, *fast = head;
	while(fast && fast->next){
		slow = slow->next;
		fast = fast->next->next;
	}
	return slow;
}
```

## 2.  Linked List Cycle
Given `head`, the head of a linked list, determine if the linked list has a cycle in it.

```cpp
 bool hasCycle(ListNode *head) {
        // slow ptr. fast ptr
        ListNode* slow = head;
        ListNode* fast = head;

        while(fast != NULL  && fast->next != NULL){ // condition on fast only
            slow = slow->next;
            fast = fast->next->next;
            if(slow == fast){
                return true;
            }
        }
        return false;
    }
```

### 2.1 Find Length of the Loop / Cycle

**Concept:** 
1. Use Floyd's algorithm (`slow` moves 1 step, `fast` moves 2 steps).
2. When `slow == fast`, a loop is confirmed.
3. Freeze `fast` (or `slow`) at the meeting point.
4. Traverse a temporary pointer from the meeting point until it returns to the same node, incrementing a counter.

```cpp
int countNodesInLoop(ListNode *head) {
    ListNode *slow = head;
    ListNode *fast = head;

    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;

        // Loop detected
        if (slow == fast) {
            int length = 1;
            ListNode *temp = slow->next;
            while (temp != slow) {
                temp = temp->next;
                length++;
            }
            return length;
        }
    }
    return 0; // No cycle present
}
```


## 2.3 Linked List Cycle II

## Problem
Given the head of a linked list, return the node where the **cycle begins**. If there is no cycle, return `nullptr`. The list structure should not be modified.

### Mathematical Proof
Let the distances be defined as follows:
- $L$: Distance from `head` to the start of the cycle.
- $C$: Total length of the cycle.
- $d$: Distance from the start of the cycle to the meeting point.

```
 head               cycle start
   o------>o------>o ---------> o (meeting point)
           L       |            |
                   \ <--------- /  (cycle length = C)
```
1. **Distance traveled by `slow`:**$$D_{\text{slow}} = L + d$$
2. **Distance traveled by `fast`:**
    Because `fast` moves in circles before meeting `slow`:$$D_{\text{fast}} = L + n \cdot C + d \quad (n \ge 1)$$
3. **Relate the two distances:**
    Since `fast` travels at twice the speed of `slow`:$$D_{\text{fast}} = 2 \cdot D_{\text{slow}}$$$$L + n \cdot C + d = 2(L + d)$$$$L + n \cdot C + d = 2L + 2d$$$$L = n \cdot C - d$$$$L = (n - 1)C + (C - d)$$
**The Insight:**
- $(C - d)$ is the remaining distance from the collision point to complete the cycle and return to the start.
- Walking $L$ steps from `head` is equivalent to making $(n - 1)$ full loops plus walking the remaining $(C - d)$ distance from the meeting point.
- Moving both pointers 1 step at a time guarantees they collide precisely at the cycle entrance after $L$ steps.

**Time:** O(n) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    ListNode *detectCycle(ListNode *head) {
        if (!head || !head->next) return nullptr;

        ListNode *slow = head;
        ListNode *fast = head;

        // Step 1: Detect if a cycle exists
        while (fast && fast->next) {
            slow = slow->next;
            fast = fast->next->next;

            if (slow == fast) {
                // Step 2: Find the entry node of the cycle
                ListNode *entry = head;
                while (entry != slow) {
                    entry = entry->next;
                    slow = slow->next;
                }
                return entry;
            }
        }

        return nullptr; // No cycle detected
    }
};
```

## 3. Intersection of Two Linked Lists

![[Pasted image 20261015165507.png]]

### Two Pointers (Optimal)
#### How It Works
1. Place pointer `pA` at the head of list A and pointer `pB` at the head of list B.
2. Advance both pointers one node at a time.
3. When `pA` reaches the end (`None`), redirect it to `headB`.
4. When `pB` reaches the end (`None`), redirect it to `headA`.
5. If the lists intersect, `pA` and `pB` will meet at the intersection node. If they do not intersect, both will reach `None` at the same time.



---

# 206. Reverse Linked List

## Problem
Given the head of a singly linked list, reverse the direction of all node pointers. Return the head of the reversed list.

```
Input: head = [1,2,3,4,5]  
Output: [5,4,3,2,1]  
explaination: Each pointer is redirected to its preceding node, making node 5 the new head and node 1 point to null.
```

**Time:** O(N) | **Space:** O(1)

## Code
```cpp
ListNode* reverseList(ListNode* head) {
	ListNode* prev = nullptr;
	ListNode* curr = head;

	while (curr != nullptr) {
		ListNode* nextNode = curr->next; // Cache next node before breaking link
		curr->next = prev;              // Reverse current node's pointer
		prev = curr;                    // Step prev forward
		curr = nextNode;                // Step curr forward
	}

	return prev; // prev is now pointing to the new head
}
```

---

# 234. Palindrome Linked List

## Problem
Given the `head` of a singly linked list, determine whether the sequence of node values reads the same forward and backward. Return `true` if it is a palindrome, and `false` otherwise.
## Approach
A singly linked list cannot be traversed backward directly in O(1) space, so we use the **Fast and Slow Pointer** pattern to find the middle of the list. Once `slow` reaches the midpoint, we reverse the second half of the linked list in-place. Finally, we place two pointers—one at the original `head` and one at the head of the reversed second half—and walk them inward simultaneously. If all corresponding values match until the second half is exhausted, the list is a palindrome.

**Time:** O(N) | **Space:** O(1)

## Code
```cpp
bool isPalindrome(ListNode* head) {
	if (!head || !head->next) return true;

	// 1. Find the middle of the linked list using fast & slow pointers
	ListNode *slow = head, *fast = head;
	while (fast && fast->next) {
		slow = slow->next;
		fast = fast->next->next;
	}

	// 2. Reverse the second half of the linked list in-place
	ListNode *prev = nullptr, *cur = slow;
	while (cur) {
		ListNode* nxt = cur->next;
		cur->next = prev;
		prev = cur;
		cur = nxt;
	}

	// 3. Compare the first half and the reversed second half
	ListNode *left = head, *right = prev;
	while (right) {
		if (left->val != right->val) return false;
		left = left->next;
		right = right->next;
	}

	return true;
}

```

---
# Odd Even Linked List

## Problem
Given the head of a singly linked list, group all nodes with odd indices together followed by all nodes with even indices, preserving their relative order. The first node is considered odd (index 1), the second even (index 2), and so on.

```
Input: head = [1,2,3,4,5]  
Output: [1,3,5,2,4]  
explaination: The nodes at odd indices are 1, 3, and 5; nodes at even indices are 2 and 4. Combining the two groups gives [1,3,5,2,4].
```
![[Pasted image 20261015162214.png]]
## Approach
Use two pointers, `odd` and `even`, initialized to `head` and `head->next`, and store `evenHead` to reconnect the lists later. Iterate through the list by linking each node to the one after its neighbor (`odd->next = even->next` and `even->next = odd->next`), advancing each pointer forward. This separates the alternating indices in a single pass in-place. Finally, connect the tail of the odd list to `evenHead`.

**Time:** O(n) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    ListNode* oddEvenList(ListNode* head) {
        // Base case: 0, 1, or 2 nodes require no reordering
        if (!head || !head->next) return head;

        ListNode* odd = head;
        ListNode* even = head->next;
        ListNode* evenHead = even; // Save head of even list to append later

        // Traverse and rewire pointers for odd and even nodes
        while (even && even->next) {
            odd->next = even->next;
            odd = odd->next;
            even->next = odd->next;
            even = even->next;
        }

        // Connect the end of odd list to the head of even list
        odd->next = evenHead;
        return head;
    }
};
```

---

# Reorder List

## Problem
Given the head of a singly linked list `L_0 → L_1 → … → L_{n-1} → L_n`, reorder it in-place to follow the pattern `L_0 → L_n → L_1 → L_{n-1} → L_2 → L_{n-2} → …`. The nodes' values must not be modified; only the node pointers may be changed.

## Example
Input: head = [1,2,3,4,5]  
![[Pasted image 20261015195115.png]]
Output: [1,5,2,4,3]  
explaination: The nodes alternate between the start and the end of the original list until all nodes are merged.

## Approach
Store all node pointers sequentially in an array or vector to enable $O(1)$ random access to symmetric elements. Iterate up to the middle of the array (`cnt / 2`), alternating connections from the front pointer `v[i]` to the matching back pointer `v[cnt - 1 - i]`, and from that back pointer to `v[i + 1]`. Finally, set the `next` pointer of the middle node `v[half]` to `nullptr` to safely terminate the list and prevent cycles.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    void reorderList(ListNode* head) {
        if (!head) return;
        
        // Step 1: Store all node pointers in a vector for O(1) random access
        ListNode* p = head;
        vector<ListNode*> v;
        while (p) {
            v.push_back(p);
            p = p->next;
        }
        
        int cnt = v.size();
        int half = cnt / 2;
        
        // Step 2: Interweave front and back pointers
        for (int i = 0; i < half; i++) {
            v[i]->next = v[cnt - 1 - i];
            v[cnt - 1 - i]->next = v[i + 1];
        }
        
        // Step 3: Terminate the reordered list at the middle node to avoid cycles
        v[half]->next = nullptr;
    }
};
```

---

# 430. Flatten a Multilevel Doubly Linked List


## Problem
Given the `head` of a doubly linked list where nodes contain `next`, `prev`, and an extra `child` pointer (which may point to a separate doubly linked list), flatten the structure into a single-level doubly linked list. Any `child` list must be spliced directly between its parent node and the parent's original `next` node, with all `child` pointers set to `nullptr`.


## Example
Input: head = [1,2,3,4,5,6,null,null,null,7,8,9,10,null,null,11,12]  
![[Pasted image 20261016102147.png|441]]
Output: [1,2,3,7,8,11,12,9,10,4,5,6]
![[Pasted image 20261016102204.png]]
explaination: Node 3 has a child list starting at 7, which is spliced between 3 and 4. Within that list, node 8 has a child list starting at 11, which is spliced between 8 and 9.


## Constraints
- The number of nodes in the list is in the range `[0, 1000]`.
- `1 <= Node.val <= 10^5`
- The depth of the multilevel doubly linked list does not exceed `1000`.

## Approach
Treat the multilevel list like a binary tree where `child` is the left branch and `next` is the right branch, then perform a pre-order DFS traversal (`root -> child -> next`). Maintain a global `head2` (tail) pointer passed by reference (`Node*&`) initialized to a `dummy` node so every recursive frame appends directly to the latest end of the flattened chain. In each call, save `head->next` and `head->child` first, link `head` to `head2`, clear `head->child`, advance `head2`, and recursively process `childNode` before `nextNode`.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
using namespace std;

/*
// Definition for a Node.
class Node {
public:
    int val;
    Node* prev;
    Node* next;
    Node* child;
};
*/

class Solution {
public:
    // Pass head2 by reference (Node*&) so it always tracks the latest tail
    void rec(Node* head, Node*&⭐ head2) {
        if (!head) return;

        // 1. Save original pointers before we modify anything
        Node* nextNode = head->next;
        Node* childNode = head->child;

        // 2. Attach current node to our flattened list tail (head2)
        head2->next = head;
        head->prev = head2;
        head->child = nullptr; // Clear child pointer as required
        head->next = nullptr;  // Cleanly terminate for now
        
        // Advance tail pointer
        head2 = head;

        // 3. Recurse on child first, then on the original next node
        if (childNode) {
            rec(childNode, head2);
        }
        if (nextNode) {
            rec(nextNode, head2);
        }
    }

    Node* flatten(Node* head) {
        if (!head) return nullptr;

        Node* dummy = new Node();
        dummy->val = -1;
        Node* tail = dummy;

        rec(head, tail);

        // Detach dummy so the real head's prev pointer is nullptr
        Node* realHead = dummy->next;
        realHead->prev = nullptr;
        delete dummy; // Good practice to avoid memory leak

        return realHead;
    }
};
```

---

## Recursion pic to keep in mind 

![[Pasted image 20261017153835.png]]

---


### GCD of a and b

```cpp
int gcd(int a, int b)
{
    return b == 0 ? a : gcd(b, a % b);
}
```

---

### BST

1. always try to convert the BST into sorted list using inorder for all kind of searching problems in bst.
2. inserting a node is easy by iterating in Binary seach manner aand inserting at the end of search.
3. while for deleting a node we need to check for successor and predecssor and replace the deleting node with them. **predecessor** (strictly smaller value, `< key`) and **successor** (strictly greater value, `> key`)

```cpp
void findPreSuc(TreeNode* root, TreeNode*& pre, TreeNode*& suc, int key) {
	pre = nullptr;
	suc = nullptr;
	
	// 1. Find Predecessor (largest value strictly smaller than key)
	TreeNode* curr = root;
	while (curr != nullptr) {
		if (curr->val < key) {
			pre = curr;          // Potential predecessor found
			curr = curr->right;  // Try to find a larger value that is still < key
		} else {
			curr = curr->left;   // Value is >= key, must go left
		}
	}
	
	// 2. Find Successor (smallest value strictly greater than key)
	curr = root;
	while (curr != nullptr) {
		if (curr->val > key) {
			suc = curr;          // Potential successor found
			curr = curr->left;   // Try to find a smaller value that is still > key
		} else {
			curr = curr->right;  // Value is <= key, must go right
		}
	}
}
```

```cpp
TreeNode* getSuccessor(TreeNode* curr) {
	curr = curr->right;
	while (curr != nullptr && curr->left != nullptr) {
		curr = curr->left;
	}
	return curr;
}

TreeNode* deleteNode(TreeNode* root, int key) {
	if (!root) return nullptr;

	// 1. Search for the node to be deleted
	if (key < root->val) {
		root->left = deleteNode(root->left, key);
	} else if (key > root->val) {
		root->right = deleteNode(root->right, key);
	} 
	// 2. Node found! Handle the 3 deletion cases
	else {
		// Case 1 & 2: Node has 0 or 1 child
		if (!root->left) {
			TreeNode* temp = root->right;
			delete root;
			return temp;
		}
		if (!root->right) {
			TreeNode* temp = root->left;
			delete root;
			return temp;
		}

		// Case 3: Node has 2 children
		// Get the in-order successor (smallest in the right subtree)
		TreeNode* succ = getSuccessor(root);
		
		// Copy the successor's value to this node
		root->val = succ->val;
		
		// Delete the successor from the right subtree
		root->right = deleteNode(root->right, succ->val);
	}
	return root;
}
```

---

# Path Sum II

## Problem
Given the root of a binary tree and an integer `targetSum`, return all unique root-to-leaf paths where the sum of the node values equals `targetSum`. Each path must start at the root and terminate at a leaf node (a node with no children).

```
Input: root = [5,4,8,11,null,13,4,7,2,null,null,5,1], targetSum = 22  
Output: [[5,4,11,2],[5,8,4,5]] 
```
![[Pasted image 20261019122256.png|252]]

**Time:** O(N²) worst case (O(N) node visits plus O(N) copying overhead per valid path) | **Space:** O(H) auxiliary space for recursion stack and path vector, where H is tree height (up to O(N) for skewed trees, excluding output)

## Code
```cpp
class Solution {
public:
    void findPaths(TreeNode* node, int remainingSum, vector<int>& currentPath, vector<vector<int>>& result) {
        if (!node) return;

        // Include the current node in the path
        currentPath.push_back(node->val);
        remainingSum -= node->val;

        // If it's a leaf and the sum matches, record the path
        if (!node->left && !node->right && remainingSum == 0) {
            result.push_back(currentPath);
        } else {
            findPaths(node->left, remainingSum, currentPath, result);
            findPaths(node->right, remainingSum, currentPath, result);
        }

        // Backtrack to explore alternate branches
        currentPath.pop_back();
    }

    vector<vector<int>> pathSum(TreeNode* root, int targetSum) {
        vector<vector<int>> result;
        vector<int> currentPath;
        findPaths(root, targetSum, currentPath, result);
        return result;
    }
};
````

---

# Subtree with Given Sum in a Binary Tree

## Problem
Given the root of a binary tree and an integer `targetSum`, determine whether there exists any subtree whose total sum of node values equals `targetSum`. A subtree consists of a node and all of its descendants.

**Time:** O(N) | **Space:** O(H) auxiliary space for recursion call stack, where H is the height of the tree (O(N) worst-case for a skewed tree, O(log N) for balanced)

## Code
```cpp

class Solution {
private:
    // Helper function that returns the subtree sum rooted at 'root'
    int checkSubtreeSum(Node* root, int targetSum, bool& found) {
        if (!root || found) return 0;

        // Post-order traversal: compute sum of left and right subtrees
        int leftSum = checkSubtreeSum(root->left, targetSum, found);
        int rightSum = checkSubtreeSum(root->right, targetSum, found);

        int currentSum = root->data + leftSum + rightSum;

        // Check if the current subtree's sum matches the target
        if (currentSum == targetSum) {
            found = true;
        }

        return currentSum;
    }

public:
    bool hasSubtreeWithGivenSum(Node* root, int targetSum) {
        bool found = false;
        checkSubtreeSum(root, targetSum, found);
        return found;
    }
};

```

---

## Binary Tree Right view

**Example:**
**Input:** root = [1,2,3,4,null,null,null,5]
**Output:** [1,3,4,5]
![[Pasted image 20261019123033.png]]

Time : O(n), Space: O(1)

```cpp
class Solution {
public:
    vector<int>ans;
    
    void rec(TreeNode* root, int d){
        if(!root)return;
	    // If first from the right side
	    if(d == ans.size()){
            ans.push_back(root->val);
        }
        
        rec(root->right, d + 1);
        rec(root->left, d + 1);
    }
    
    vector<int> rightSideView(TreeNode* root) {
        rec(root, 0);
        return ans;
    }
};
```

---

### LCA of Binary Tree

```cpp
TreeNode* rec(TreeNode* root, TreeNode*& p, TreeNode*& q){
	if(!root)return nullptr;
	if(root == p || root == q)return root;

	TreeNode* L = rec(root->left, p, q);
	TreeNode* R = rec(root->right, p, q);

	if(!L)return R;
	if(!R)return L;

	if(R == L)return L;
	else return root;
}

TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
	return rec(root, p, q);    
}
```

## Distance between two nodes of a Binary Tree
The shortest path between two nodes always goes through their LCA.

The distance is:
Dist(a, b) = Dist(root, a) + Dist(root, b) - 2 × Dist(root, LCA)


---

# Morris Inorder Traversal

## Approach
Morris Traversal uses threaded binary trees to eliminate the need for a call stack or auxiliary memory. For any node with a left subtree, it locates the inorder predecessor—the rightmost node in that left subtree. If the predecessor's right pointer is null, a temporary thread is created pointing back to the current node, and traversal moves to the left child. When the thread is encountered again, it is broken to restore the tree's original structure, the current node is recorded, and traversal shifts to the right child.

**Time:** O(n) | **Space:** ⭐O(1)

## Code
```cpp

class Solution {
public:
    vector<int> inorderTraversal(TreeNode* root) {
        vector<int> inorder;
        TreeNode* curr = root;

        while (curr != nullptr) {
            if (curr->left == nullptr) {
                // No left child: process current node and move right
                inorder.push_back(curr->val);
                curr = curr->right;
            } else {
                // Find the inorder predecessor (rightmost node in left subtree)
                TreeNode* pred = curr->left;
                while (pred->right != nullptr && pred->right != curr) {
                    pred = pred->right;
                }

                if (pred->right == nullptr) {
                    // Establish temporary bridge back to the current node
                    pred->right = curr;
                    curr = curr->left;
                } else {
                    // Remove bridge, process current node, and move right
                    pred->right = nullptr;
                    inorder.push_back(curr->val);
                    curr = curr->right;
                }
            }
        }

        return inorder;
    }
};
```

---

#  Morris Preorder
## Approach
Morris Preorder Traversal achieves constant auxiliary space by temporarily threading the inorder predecessor (rightmost node of the left subtree) back to the current node. When visiting a node with a left child, locate its predecessor; if the predecessor's right pointer is null, record the current node's value immediately (Root before Left), establish the thread to `curr`, and move left. If the thread already exists, sever it to restore tree structure and traverse right. Nodes without left children are recorded directly before advancing to the right child.

**Time:** O(N) | **Space:** O(1)

## Code
```cpp
class Solution {
public:
    vector<int> preorderTraversal(TreeNode* root) {
        vector<int> result;
        TreeNode* curr = root;

        while (curr != nullptr) {
            if (curr->left == nullptr) {
                result.push_back(curr->val);
                curr = curr->right;
            } else {
                // Find the inorder predecessor
                TreeNode* prev = curr->left;
                while (prev->right != nullptr && prev->right != curr) {
                    prev = prev->right;
                }

                if (prev->right == nullptr) {
                    result.push_back(curr->val); // Visit node before entering left subtree
                    prev->right = curr;          // Establish temporary thread
                    curr = curr->left;
                } else {
                    prev->right = nullptr;       // Remove temporary thread
                    curr = curr->right;
                }
            }
        }

        return result;
    }
};
```

# Morris Postorder (Mirrored pre order)

## Approach
This approach mirrors Morris Preorder to collect nodes in Root -> Right -> Left order, which yields the valid Postorder (Left -> Right -> Root) when reversed. For any node with a right child, find its symmetric predecessor (leftmost node of the right subtree); if its left pointer is null, record the current node's value, thread the predecessor's left pointer to `curr`, and branch right. When the thread already exists, cut it to restore the original tree and branch left. Reversing the final collected list produces postorder traversal without requiring dummy nodes or pointer-reversing routines.

**Time:** O(N) | **Space:** O(1)

## Code
```cpp
#include <vector>
#include <algorithm>

using namespace std;

struct TreeNode {
    int val;
    TreeNode *left;
    TreeNode *right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

class Solution {
public:
    vector<int> postorderTraversal(TreeNode* root) {
        vector<int> result;
        TreeNode* curr = root;

        while (curr != nullptr) {
            if (curr->right == nullptr) {
                result.push_back(curr->val);
                curr = curr->left;
            } else {
                // Find leftmost node in the right subtree
                TreeNode* prev = curr->right;
                while (prev->left != nullptr && prev->left != curr) {
                    prev = prev->left;
                }

                if (prev->left == nullptr) {
                    result.push_back(curr->val); // Visit node before entering right subtree
                    prev->left = curr;           // Establish temporary thread
                    curr = curr->right;
                } else {
                    prev->left = nullptr;        // Remove temporary thread
                    curr = curr->left;
                }
            }
        }

        // Reverse Root -> Right -> Left to obtain Left -> Right -> Root
        reverse(result.begin(), result.end());
        return result;
    }
};
```

---
# Construct Binary Tree from Pre + Inorders


```cpp
class Solution {
public:
    unordered_map<int, int> mp;

    TreeNode* rec(vector<int>& pre, int l, int r, int& preIndex) { // IMPORTANT TO PASS BY REFERENCE THE INDEX VALUE AS SOLVES THE PROBLEM OF RIGHT REC CALL INDEX VALUE ERROR
        if (l > r) return nullptr;

        int rootVal = pre[preIndex++];
        TreeNode* root = new TreeNode(rootVal);
        int mid = mp[rootVal];

        // Left subtree consumes elements from preIndex first
        root->left = rec(pre, l, mid - 1, preIndex);
        // Right subtree picks up exactly where left subtree finished
        root->right = rec(pre, mid + 1, r, preIndex); // IF PASSED BY REFEREBCE THEN THE INDEX AUTOMATICALLY GETS UPDATED UNTILL IT GETS TO HERE.

        return root;
    }

    TreeNode* buildTree(vector<int>& pre, vector<int>& in) {
        for (int i = 0; i < in.size(); ++i) {
            mp[in[i]] = i;
        }
        int preIndex = 0;
        return rec(pre, 0, (int)in.size() - 1, preIndex);
    }
};
```

Same for Post + Inorders just reverse the postorder and got root -> right -> left

for PRE + POST there can be multiple trees possible no unique  can be formed. 

![[Pasted image 20261019194439.png|569]]

Same technique with 4 pointers instead of 3,  2 for both orders and recursion. Use one to make the nodes and one to determine the size of subtrees. 

---
# BST from Preorder

![[Pasted image 20261019194709.png|521]]

```cpp
 TreeNode* rec(int l, int r, int &i, vector<int>& pre){ // use by reference
        if(i >= pre.size()){
            return nullptr;
        }
        if(pre[i] < l || pre[i] > r){ // if val is out of range
            return nullptr;
        }
        TreeNode* newNode = new TreeNode(pre[i++]);
        
        newNode->left = rec(l, newNode->val, i, pre); // make range [l, val]
        newNode->right = rec(newNode->val, r, i, pre); // make range [val, r]
        return newNode;
    }

    TreeNode* bstFromPreorder(vector<int>& preorder) {
        int i = 0;
        return rec(-1e9, 1e9, i, preorder);
    }
```

---
## Distribute Coins in Binary Tree

## Problem
Given the root of a binary tree with `n` nodes where each node contains `node.val` coins and the total number of coins across the tree is `n`. In one move, a coin can be transferred between any two adjacent nodes. Return the minimum number of moves required so that every node has exactly one coin.

## Example
Input: root = [3, 0, 0]  
Output: 2  
![[Pasted image 20261020104858.png]]
explaination: From the root, one coin is moved to the left child and one coin is moved to the right child, totaling 2 moves.

## Constraints
- The number of nodes in the tree is `n`.
- `1 <= n <= 100`
- `0 <= Node.val <= n`
- The sum of all `Node.val` is `n`.

## Approach
Perform a post-order traversal where each node returns two metrics: the total number of nodes and the total number of coins in its subtree. If coins exceed nodes, the subtree must contribute the redundant coins to its parent; if nodes exceed coins, it must take coins from its parent. In either case, the number of coin transfers along the edge connecting the subtree to its parent is `|nodes - coins|`. Accumulating `abs(nodeCount - coinCount)` across all subtrees gives the total minimum moves in a single pass.

**Time:** O(N) | **Space:** O(H) auxiliary space for the recursion stack, where H is tree height (O(N) worst-case, O(log N) average)

## Code
```cpp
class Solution {
private:
    int totalMoves = 0;

    // Helper returns {subtree_node_count, subtree_coin_count}
    pair<int, int> dfs(TreeNode* root) {
        if (!root) return {0, 0};

        // Post-order traversal: collect subtree info from children
        auto [leftNodes, leftCoins] = dfs(root->left);
        auto [rightNodes, rightCoins] = dfs(root->right);

        // Aggregate counts for the current subtree including this node
        int currentNodes = 1 + leftNodes + rightNodes;
        int currentCoins = root->val + leftCoins + rightCoins;

        // Moves across the edge to the parent = |excess/deficit| = |nodes - coins|
        totalMoves += abs(currentNodes - currentCoins);

        return {currentNodes, currentCoins};
    }

public:
    int distributeCoins(TreeNode* root) {
        totalMoves = 0;
        dfs(root);
        return totalMoves;
    }
};

```

---

# Path Sum III

## Problem
Given the root of a binary tree and an integer `targetSum`, return the total number of paths where the sum of the node values equals `targetSum`. The path does not need to start at the root or end at a leaf, but it must go downwards (traveling only from parent nodes to child nodes).

## Example
Input: root = [10,5,-3,3,2,null,11,3,-2,null,1], targetSum = 8  
Output: 3  
![[Pasted image 20261020105503.png]]
explaination: The three paths that sum to 8 are: 5 -> 3, 5 -> 2 -> 1, and -3 -> 11.

## Constraints
- The number of nodes in the tree is in the range `[0, 1000]`.
- `-10^9 <= Node.val <= 10^9`
- `-1000 <= targetSum <= 1000`

## Approach
Use depth-first search (DFS) combined with a prefix sum frequency hash map, analogous to the subarray sum problem. As we traverse from the root, maintain `currentSum` and check how many times `currentSum - targetSum` has appeared along the current root-to-node path; each instance marks a valid sub-path ending at the current node. Increment the frequency of `currentSum` in the map before descending into child subtrees. Crucially, decrement its frequency when backtracking so prefix sums from other branches do not interfere.

**Time:** O(N) | **Space:** O(H) auxiliary space on average for call stack and prefix map, up to O(N) worst-case in skewed trees

## Code
```cpp
class Solution {
private:
    int countPaths(TreeNode* node, long long currentSum, int targetSum, unordered_map<long long, int>& prefixSums) {
        if (!node) return 0;

        currentSum += node->val;

        // Check if there is any sub-path ending at current node summing to targetSum
        int totalPaths = 0;
        if (prefixSums.find(currentSum - targetSum) != prefixSums.end()) {
            totalPaths += prefixSums[currentSum - targetSum];
        }

        // Record the current prefix sum for downstream descendants
        prefixSums[currentSum]++;

        // Recurse into left and right subtrees
        totalPaths += countPaths(node->left, currentSum, targetSum, prefixSums);
        totalPaths += countPaths(node->right, currentSum, targetSum, prefixSums);

        // Backtrack: remove current sum frequency before returning to parent
        prefixSums[currentSum]--;

        return totalPaths;
    }

public:
    int pathSum(TreeNode* root, int targetSum) {
        // Map to store frequency of prefix sums along the current DFS path
        unordered_map<long long, int> prefixSums;

        // Base case: a prefix sum of 0 has occurred once (empty path)
        prefixSums[0] = 1;

        return countPaths(root, 0, targetSum, prefixSums);
    }
};

```

---

# Binary Tree Maximum Path Sum

## Problem
A path in a binary tree is a sequence of nodes where each adjacent pair has an edge connecting them, and each node appears at most once. Given the root of a binary tree, return the maximum path sum of any non-empty path (the path does not need to pass through the root).

## Example
Input: root = [-10, 9, 20, null, null, 15, 7]  
Output: 42  
![[Pasted image 20261020112846.png|299]]
explaination: The optimal path is 15 -> 20 -> 7, which yields a maximum path sum of 15 + 20 + 7 = 42.

## Approach
Perform a bottom-up post-order depth-first traversal (DFS) to compute the maximum one-way branch gain for each subtree. At each node, recursively compute the maximum gains from the left and right subtrees, clamping negative contributions to `0` via `max(0, gain)`. The sum `node->val + leftGain + rightGain` represents the maximum path that turns at the current node, which is used to update the global maximum answer. Finally, return `node->val + max(leftGain, rightGain)` to the parent caller, as an extended path can only continue through one child.

**Time:** O(N) | **Space:** O(H) auxiliary space for recursion call stack, where H is the height of the tree (O(N) worst-case, O(log N) average)

## Code
```cpp
class Solution {
private:
    int maxSum;

    // Computes the maximum single-branch gain extending downward from 'node'
    int maxGain(TreeNode* node) {
        if (!node) return 0;

        // Recursively compute gains; discard negative contributions
        int leftGain = max(0, maxGain(node->left));
        int rightGain = max(0, maxGain(node->right));

        // Evaluate the full path sum where 'node' is the highest turning point
        int currentPathSum = node->val + leftGain + rightGain;
        maxSum = max(maxSum, currentPathSum);

        // Return the best single branch to extend upward to the parent
        return node->val + max(leftGain, rightGain);
    }

public:
    int maxPathSum(TreeNode* root) {
        maxSum = INT_MIN;
        maxGain(root);
        return maxSum;
    }
};
```

---
# Symmetric Tree

## Problem
Given the root of a binary tree, check whether it is a mirror of itself (i.e., symmetric around its center).

## Example
Input: root = [1,2,2,3,4,4,3]  
Output: true  
![[Pasted image 20261020114409.png|217]]
explaination: The left subtree and right subtree are mirror images of each other; the corresponding mirrored nodes have identical values throughout.

**Time:** O(N) | **Space:** O(H) auxiliary space for the recursion stack, where H is tree height (O(N) worst-case, O(log N) for a balanced tree)

## Code
```cpp
class Solution {
private:
    // Helper function to check if two trees are mirror reflections
    bool isMirror(TreeNode* t1, TreeNode* t2) {
        // If both nodes are null, they are symmetric
        if (!t1 && !t2) return true;

        // If only one node is null, symmetry is broken
        if (!t1 || !t2) return false;

        // Values must match, and opposite outer/inner subtrees must mirror each other
        return (t1->val == t2->val) && isMirror(t1->left, t2->right) &&
               isMirror(t1->right, t2->left);
    }

public:
    bool isSymmetric(TreeNode* root) {
        if (!root) return true;
        return isMirror(root->left, root->right);
    }
};
```

---
# Invert Binary Tree

## Problem
Given the root of a binary tree, invert the tree (create its mirror image) and return its root.

## Example
Input: root = [4,2,7,1,3,6,9]  
Output: [4,7,2,9,6,3,1]  
![[Pasted image 20261020114506.png]]
explaination: The left and right children of every node are swapped, transforming the tree into its mirror image.

**Time:** O(N) | **Space:** O(H) auxiliary space for the recursion stack, where H is the height of the tree (O(N) worst-case for a skewed tree, O(log N) for balanced)

## Code
```cpp
class Solution {
public:
    TreeNode* invertTree(TreeNode* root) {
        if (!root) return nullptr;

        // Swap the left and right child pointers
        swap(root->left, root->right);

        // Recursively invert both subtrees
        invertTree(root->left);
        invertTree(root->right);

        return root;
    }
};
```

---

## Count Complete Tree Nodes

Given the `root` of a **complete** binary tree, return the number of the nodes in the tree.

A **complete** binary tree is a binary tree in which every level, _except possibly the last_, is completely filled, and all nodes in the last level are as far left as possible.
CATCH: TIme should be less than O(n).

![[Pasted image 20261020122325.png|289]]

**Time Complexity:** $O(\log^2 N)$.

```cpp
class Solution 
{
public:
    int countNodes(TreeNode* root, int l = 1, int r = 1) 
    {
        if (!root) return 0;

		// calculate height of left and right sides
        TreeNode *left = root, *right = root;
        while (left = left->left)   ++l; 
        while (right = right->right) ++r; 
		
		// if equal heights then add 2 ^ h - 1 and return        
        if (l == r) return (1 << l) - 1;
	    
	    // else recurse for left and right subtree 
        return 1 + countNodes(root->left) + countNodes(root->right);
    }
};
```


# 863. All Nodes Distance K in Binary Tree

## Problem
Given the root of a binary tree, a target node `target`, and an integer `k`, return an array of values of all nodes that are at distance `k` from the target. The distance is defined as the number of edges along the shortest path connecting two nodes in any direction.

## Example
Input: root = [3,5,1,6,2,0,8,null,null,7,4], target = 5, k = 2
![[Pasted image 20261029120814.png]]
Output: [7,4,1]
explaination: The nodes that are at distance 2 from target node 5 have values 7, 4, and 1.

## Constraints
- The number of nodes in the tree is in the range [1, 500].
- 0 <= Node.val <= 500
- All the values Node.val are unique.
- target is the reference of a node in the tree.
- 0 <= k <= 1000

## BFS
Convert the tree traversal into an undirected graph search by first mapping each node to its parent pointer using BFS or DFS. Starting from `target`, run a level-by-level BFS exploring three possible directions: left child, right child, and parent. Track visited nodes using a hash set to prevent cycles, and terminate the search once the BFS level equals $k$; the queue then holds all nodes at exact distance $k$.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
private:
    // Builds parent references using BFS so we can traverse upward
    void mapParents(TreeNode* root, unordered_map<TreeNode*, TreeNode*>& parent_map) {
        queue<TreeNode*> q;
        q.push(root);

        while (!q.empty()) {
            TreeNode* curr = q.front();
            q.pop();

            if (curr->left) {
                parent_map[curr->left] = curr;
                q.push(curr->left);
            }
            if (curr->right) {
                parent_map[curr->right] = curr;
                q.push(curr->right);
            }
        }
    }

public:
    vector<int> distanceK(TreeNode* root, TreeNode* target, int k) {
        if (!root || !target) return {};

        // Step 1: Map child nodes to their respective parent nodes
        unordered_map<TreeNode*, TreeNode*> parent_map;
        mapParents(root, parent_map);

        // Step 2: Radial BFS starting from target node
        unordered_set<TreeNode*> visited;
        queue<TreeNode*> q;

        q.push(target);
        visited.insert(target);
        int current_distance = 0;

        while (!q.empty()) {
            if (current_distance == k) break;
            int size = q.size();

            for (int i = 0; i < size; ++i) {
                TreeNode* curr = q.front();
                q.pop();

                // Explore left child
                if (curr->left && !visited.count(curr->left)) {
                    visited.insert(curr->left);
                    q.push(curr->left);
                }
                // Explore right child
                if (curr->right && !visited.count(curr->right)) {
                    visited.insert(curr->right);
                    q.push(curr->right);
                }
                // Explore parent node
                if (parent_map.count(curr) && !visited.count(parent_map[curr])) {
                    visited.insert(parent_map[curr]);
                    q.push(parent_map[curr]);
                }
            }
            current_distance++;
        }

        // Step 3: Collect all node values present at distance k
        vector<int> result;
        while (!q.empty()) {
            result.push_back(q.front()->val);
            q.pop();
        }

        return result;
    }
};
```

## DFS
Use a two-step pure DFS without building an explicit parent hash map. A helper DFS returns the distance from the current node to `target` (or -1 if `target` is not in its subtree); when `target` is found, a second DFS gathers all nodes in `target`'s subtree at depth $k$. For ancestors of `target`, if `target` lies in one subtree at distance $d$, the ancestor itself is added if $d + 1 == k$, or its opposite subtree is searched for nodes at depth $k - d - 2$.

**Time:** O(N) | **Space:** O(H) auxiliary recursion stack, where H <= N is tree height
## Code
```cpp
class Solution {
private:
    vector<int> result;

    // Collects all nodes in the subtree rooted at 'curr' at a given downward distance
    void collectSubtree(TreeNode* curr, int distance) {
        if (!curr || distance < 0) return;

        if (distance == 0) {
            result.push_back(curr->val);
            return;
        }

        collectSubtree(curr->left, distance - 1);
        collectSubtree(curr->right, distance - 1);
    }

    // Returns distance from curr to target, or -1 if target is not in subtree
    int dfs(TreeNode* curr, TreeNode* target, int k) {
        if (!curr) return -1;

        // Base case: target found
        if (curr == target) {
            collectSubtree(curr, k);
            return 0;
        }

        // Search in the left subtree
        int leftDist = dfs(curr->left, target, k);
        if (leftDist != -1) {
            // Target found in left subtree at distance leftDist
            if (leftDist + 1 == k) {
                result.push_back(curr->val);
            } else {
                // Search right subtree for remaining distance
                collectSubtree(curr->right, k - leftDist - 2);
            }
            return leftDist + 1;
        }

        // Search in the right subtree
        int rightDist = dfs(curr->right, target, k);
        if (rightDist != -1) {
            // Target found in right subtree at distance rightDist
            if (rightDist + 1 == k) {
                result.push_back(curr->val);
            } else {
                // Search left subtree for remaining distance
                collectSubtree(curr->left, k - rightDist - 2);
            }
            return rightDist + 1;
        }

        return -1;
    }

public:
    vector<int> distanceK(TreeNode* root, TreeNode* target, int k) {
        result.clear();
        dfs(root, target, k);
        return result;
    }
};
```

---

# 277. Find the Celebrity

## Problem
Given a helper function `bool knows(a, b)` and $n$ people labeled from $0$ to $n - 1$, find the unique celebrity if one exists. A celebrity is defined as someone who is known by all other $n - 1$ people, but does not know anyone at the party.

Input: graph = [[1,1,0],[0,1,0],[1,1,1]]
Output: 1
explaination: Person 1 is known by both 0 and 2, but 1 does not know 0 or 2. Hence, 1 is the celebrity.

## Constraints
- $n == \text{graph.length} == \text{graph}[i].\text{length}$
- $2 \le n \le 100$
- $\text{graph}[i][j]$ is $0$ or $1$.
- $\text{graph}[i][i] == 1$
- Minimize the total calls to `knows(a, b)`.

## Approach
Use a two-pass elimination pattern. In the first pass, maintain a `candidate` initialized to 0 and iterate through everyone else; if `knows(candidate, i)` is true, the current candidate cannot be a celebrity, so update `candidate = i` (otherwise `i` cannot be a celebrity). After $n - 1$ comparisons, at most one valid candidate survives. In the second pass, verify that this surviving candidate knows no one else and that everyone else knows them.

**Time:** O(n) | **Space:** O(1)

## Code
```cpp
using namespace std;

/* The knows API is defined for you.
      bool knows(int a, int b); */

class Solution {
public:
    int findCelebrity(int n) {
        int candidate = 0;

        // Step 1: Eliminate non-celebrities to find a single potential candidate
        for (int i = 1; i < n; ++i) {
            if (knows(candidate, i)) {
                candidate = i; // candidate knows i, so candidate cannot be a celebrity
            }
        }

        // Step 2: Verify the candidate against all other people
        for (int i = 0; i < n; ++i) {
            if (i == candidate) continue;
            // Celebrity must not know anyone, and everyone must know the celebrity
            if (knows(candidate, i) || !knows(i, candidate)) {
                return -1;
            }
        }

        return candidate;
    }
};
```

---

# ⭐ Minimum Increments to Equalize Leaf Paths

## Problem
Given an undirected tree of $n$ nodes rooted at node 0 and an array `cost` where `cost[i]` is the traversal cost of node $i$, find the minimum number of nodes whose costs must be increased (by any non-negative amount) so that all root-to-leaf paths have equal total cost.

## Example
Input: n = 3, edges = [[0,1],[0,2]], cost = [2,1,3]
![[Pasted image 20261029115717.png]]
Output: 1
explaination: Path 0 -> 1 has sum 3 and path 0 -> 2 has sum 5. Increasing cost[1] by 2 equalizes both paths to 5, requiring only 1 node increment.

## Constraints
- $2 \le n \le 10^5$
- $\text{edges.length} == n - 1$
- $\text{edges}[i] = [u_i, v_i]$
- $0 \le u_i, v_i < n$
- $\text{cost.length} == n$
- $1 \le \text{cost}[i] \le 10^9$
- The input is generated such that `edges` represents a valid tree.

## Approach
Use a bottom-up post-order DFS (tree dynamic programming) to balance leaf path sums at each subtree. For every internal node, all child branches must have their leaf path sums equalized to the maximum child path sum; any child branch falling short of this maximum can be equalized by incrementing the child node itself, costing exactly 1 node increment per lagging branch. The current node then passes its own cost plus the maximum child branch sum up to its parent.

**Time:** O(n) | **Space:** O(n)

## Code
```cpp
using namespace std;

class Solution {
private:
    int ans = 0;

    // Returns the maximum path sum from node u down to any leaf in its subtree
    long long dfs(int u, int p, const vector<vector<int>>& adj, const vector<int>& cost) {
        long long maxChildCost = 0;
        int maxCount = 0;
        int childCount = 0;

        for (int v : adj[u]) {
            if (v == p) continue;
            childCount++;
            long long childCost = dfs(v, u, adj, cost);
            if (childCost > maxChildCost) {
                maxChildCost = childCost;
                maxCount = 1;
            } else if (childCost == maxChildCost) {
                maxCount++;
            }
        }

        // Base case: leaf node returns its own cost
        if (childCount == 0) {
            return cost[u];
        }

        // Each child branch strictly below the maximum must have a node incremented
        ans += (childCount - maxCount);

        return cost[u] + maxChildCost;
    }

public:
    int minIncrease(int n, vector<vector<int>>& edges, vector<int>& cost) {
        vector<vector<int>> adj(n);
        for (const auto& e : edges) {
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }

        ans = 0;
        dfs(0, -1, adj, cost);
        return ans;
    }
};
```

---

# 1466. Reorder Routes to Make All Paths Lead to the City Zero

## Problem
Given $n$ cities forming a tree network with $n - 1$ directed roads, reorient the minimum number of roads so that every city has a directed path to the capital (city 0). Return the total number of edge reversals required.

Input: n = 6, connections = [[0,1],[1,3],[2,3],[4,0],[4,5]]
![[Pasted image 20261029154838.png]]
Output: 3
explaination: Change the direction of roads [0,1], [1,3], and [4,5] so that every city can reach city 0.

## Constraints
- 2 <= n <= 5 * 10^4
- connections.length == n - 1
- connections[i].length == 2
- 0 <= ai, bi <= n - 1
- ai != bi

## Approach
Model the network as an undirected tree to enable traversing outward from root city 0 using DFS. For every directed road `u -> v`, store `(v, 1)` at `u` (moving away from 0 along an original road requires a flip) and `(u, 0)` at `v` (moving against an original road means it already points toward 0). Traversing outward from node 0 and accumulating the edge weights directly counts the total number of roads pointing away from the capital that must be reversed.

**Time:** O(n) | **Space:** O(n)

## Code
```cpp
class Solution {
public:
    int minReorder(int n, vector<vector<int>>& connections) {
        // adj[u] stores {neighbor, cost}
        // cost = 1: original edge u -> neighbor (points away from 0, must reverse)
        // cost = 0: reverse edge neighbor -> u (already points toward 0)
        vector<vector<pair<int, int>>> adj(n);
        for (const auto& edge : connections) {
            adj[edge[0]].push_back({edge[1], 1});
            adj[edge[1]].push_back({edge[0], 0});
        }

        int reversals = 0;
        dfs(0, -1, adj, reversals);
        return reversals;
    }

private:
    void dfs(int curr, int parent, const vector<vector<pair<int, int>>>& adj, int& reversals) {
        for (const auto& [next, cost] : adj[curr]) {
            if (next != parent) {
                reversals += cost;
                dfs(next, curr, adj, reversals);
            }
        }
    }
};
```

---

# Nearest Exit from Entrance in Maze

## Problem
Given an `m x n` grid `maze` of empty cells `'.'` and walls `'+'`, and starting coordinates `entrance`, find the minimum steps to reach any exit. An exit is defined as any empty cell located on the boundary of the maze other than the entrance itself. Return `-1` if no exit is reachable.

Input: maze = [["+","+",".","+"],[".",".",".","+"],["+","+","+","."]], entrance = [1,2]
![[Pasted image 20261029190702.png|240]]
Output: 1
explaination: There are exits at [1,0], [0,2], and [2,3]. The exit at [0,2] is nearest and takes 1 step to reach from [1,2].

## Constraints
- 1 <= m, n <= 100

## Approach
Use Breadth-First Search (BFS) starting from the `entrance` to find the shortest path in an unweighted grid. Traverse level-by-level across the four cardinal directions, marking visited cells as walls (`'+'`) in-place to avoid duplicate processing. The first boundary cell reached is guaranteed to be the nearest exit due to BFS properties. If the queue is exhausted without reaching any boundary cell, no exit is reachable.


**Time:** O(m * n)

⭐ NOTE IMP: If you are facing TLE you probably made the mistake.

**Correct Way**: When pushing a coordinate to the queue immediately mark it `+` or add it to your visited hashset.

**Incorrect Way**: Mark `+` or add to visited hashset after popping from queue. If we implement this way we mistakenly add many duplicate coordinates to the queue.




```cpp
int nearestExit(vector<vector<char>>& maze, vector<int>& entrance) {
	int m = maze.size();
	int n = maze[0].size();

	queue<pair<int, int>> q;
	q.push({entrance[0], entrance[1]});
	
	// Mark the entrance as visited so it is not treated as an exit
	maze[entrance[0]][entrance[1]] = '+';

	int dirs[4][2] = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
	int steps = 0;

	while (!q.empty()) {
		int sz = q.size();
		steps++;

		for (int i = 0; i < sz; ++i) {
			auto [r, c] = q.front();
			q.pop();
			for (auto& dir : dirs) {
				int nr = r + dir[0];
				int nc = c + dir[1];

				// Check bounds and ensure the cell is unvisited and open
				if (nr >= 0 && nr < m && nc >= 0 && nc < n && maze[nr][nc] == '.') 
					// If cell is on the border, it is an exit
					if (nr == 0 || nr == m - 1 || nc == 0 || nc == n - 1) {
						return steps;
					}
					// Mark as visited in-place and enqueue
					maze[nr][nc] = '+';
					q.push({nr, nc});
				}
			}
		}
	}

	return -1;
}

```

---

# Open the Lock

## Problem
You have a 4-wheel lock starting at `"0000"`, where each wheel turns digits `'0'` through `'9'` with cyclic wraparound. Given a list of forbidden `deadends` and a `target` combination, return the minimum number of rotations required to reach the target without visiting any dead end, or return `-1` if it is impossible.

## Example
Input: deadends = ["0201","0101","0102","1212","2002"], target = "0202"
Output: 6
explaination: A shortest sequence of valid turns is "0000" -> "1000" -> "1100" -> "1200" -> "1201" -> "1202" -> "0202".

## Constraints
- 1 <= deadends.length <= 500
- deadends[i].length == 4
- target.length == 4
- target will not be in the list deadends.
- target and deadends[i] consist of digits only.

## Approach
The problem models finding the shortest path in an unweighted graph where each lock state has 8 adjacent neighbors (rotating each of the 4 wheels by $\pm 1$). Standard Breadth-First Search (BFS) is optimal for finding the minimum moves level by level. A hash set converts `deadends` into $O(1)$ lookups and tracks visited states to avoid cycles. The search halts and returns the level depth as soon as the target state is dequeued.

**Time:** O(D + 10^4) | **Space:** O(D + 10^4)

## Code
```cpp
class Solution {
public:
    int openLock(vector<string>& deadends, string target) {
        unordered_set<string> dead(deadends.begin(), deadends.end());

        // Base cases: cannot begin or start is already target
        if (dead.count("0000")) return -1;
        if (target == "0000") return 0;

        queue<string> q;
        unordered_set<string> visited;

        q.push("0000");
        visited.insert("0000");
        int turns = 0;

        while (!q.empty()) {
            int levelSize = q.size();

            for (int i = 0; i < levelSize; ++i) {
                string curr = q.front();
                q.pop();

                if (curr == target) return turns;

                // Check all 8 neighboring states (4 wheels * 2 directions)
                for (int wheel = 0; wheel < 4; ++wheel) {
                    char orig = curr[wheel];

                    // Forward turn (+1) with wrap-around
                    curr[wheel] = (orig == '9') ? '0' : orig + 1;
                    if (!dead.count(curr) && !visited.count(curr)) {
                        visited.insert(curr);
                        q.push(curr);
                    }
                    // Backward turn (-1) with wrap-around
                    curr[wheel] = (orig == '0') ? '9' : orig - 1;
                    if (!dead.count(curr) && !visited.count(curr)) {
                        visited.insert(curr);
                        q.push(curr);
                    }
                    // Restore wheel character before next iteration
                    curr[wheel] = orig;
                }
            }
            ++turns;
        }

        return -1;
    }
};
```

---
# Bipartite Graph

## Problem
Given an undirected graph with $V$ vertices represented as an adjacency list, determine if the graph is bipartite. A graph is bipartite if its vertices can be partitioned into two independent sets such that every edge connects a vertex in one set to a vertex in the other set (i.e., 2-colorable with no two adjacent vertices having the same color).

## Example
Input: V = 4, adj = [[1, 3], [0, 2], [1, 3], [0, 2]]
Output: true
explaination: The graph can be partitioned into two disjoint sets {0, 2} and {1, 3} such that every edge connects a vertex from the first set to the second set.

## Constraints
- 1 <= V <= 10^5
- 0 <= E <= 10^5
## Approach
A graph is bipartite if and only if it contains no odd-length cycles, which is verified using 2-coloring via Depth-First Search (DFS). Maintain an array `color` initialized to `-1` (uncolored) and iterate through every node from `0` to `V - 1` to process disconnected components. For each unvisited component, start a DFS coloring the root with `0`, then recursively assign opposite colors (`1 - color`) to all adjacent neighbors. If any neighbor is already colored with the same color as the current vertex, an odd cycle is detected and the graph is not bipartite.

**Time:** O(V + E) | **Space:** O(V)

## Code
```cpp
class Solution {
private:
    // Helper function to color the graph using DFS
    bool dfs(int node, int currentColor, vector<int>& color, const vector<vector<int>>& adj) {
        color[node] = currentColor;

        for (int neighbor : adj[node]) {
            // If the neighbor is uncolored, recursively color it with the opposite color
            if (color[neighbor] == -1) {
                if (!dfs(neighbor, 1 - currentColor, color, adj)) {
                    return false;
                }
            }
            // If the neighbor already shares the same color, an odd cycle exists
            else if (color[neighbor] == currentColor) {
                return false;
            }
        }
        return true;
    }

public:
    bool isBipartite(int V, const vector<vector<int>>& adj) {
        // -1 represents uncolored; 0 and 1 represent the two partitions
        vector<int> color(V, -1);

        // Check each component to handle disconnected graphs
        for (int i = 0; i < V; ++i) {
            if (color[i] == -1) {
                if (!dfs(i, 0, color, adj)) {
                    return false;
                }
            }
        }
        return true;
    }
};
```

---

- **Yes**, Dijkstra's algorithm works correctly on graphs that contain cycles, provided that all edge weights are **non-negative**.
- **Positive/Zero Cycles**: Cycles with non-negative total weights do not affect the algorithm's correctness. The greedy nature of Dijkstra's ensures that once a node is visited, its shortest distance is finalized; revisiting a node via a cycle would only increase the path cost, so those paths are ignored.

---

# Number of Ways to Arrive at Destination

## Problem
You are given an integer `n` and a list of bidirectional roads connecting intersections, each with a travel time. Find the number of distinct ways to travel from intersection `0` to intersection `n - 1` in the minimum possible time. Return the answer modulo $10^9 + 7$.

## Example
Input: n = 7, roads = [[0,6,7],[0,1,2],[1,2,3],[1,3,3],[6,3,3],[3,5,1],[6,5,1],[2,5,1],[0,4,5],[4,6,2]]
Output: 4
![[Pasted image 20261029230235.png]]
explaination: The minimum travel time to reach intersection 6 from 0 is 7 minutes. The 4 distinct paths achieving this minimal time are 0->6, 0->4->6, 0->1->2->5->6, and 0->1->3->5->6.

## Constraints
- 1 <= n <= 200
- n - 1 <= roads.length <= n * (n - 1) / 2
- There is at most one road between any two intersections, and all intersections are connected.

## Approach
This problem is solved using a modified Dijkstra's algorithm that computes the shortest path while tracking path counts. We maintain `dist[u]` (minimum time to reach node `u`) and `ways[u]` (number of ways to reach `u` in that minimum time), initialized with `dist[0] = 0` and `ways[0] = 1`. A min-priority queue extracts the vertex with the smallest distance. When evaluating neighbor `v` of node `u`: if a strictly shorter path is discovered (`dist[u] + time < dist[v]`), we update `dist[v]`, set `ways[v] = ways[u]`, and push `v` into the queue; if an equally short path is found (`dist[u] + time == dist[v]`), we accumulate `ways[v] = (ways[v] + ways[u]) % MOD`.

**Time:** O(E log V) | **Space:** O(V + E)

## Code
```cpp
class Solution {
public:
    int countPaths(int n, vector<vector<int>>& roads) {
        const int MOD = 1e9 + 7;

        // Build adjacency list: {neighbor, travel_time}
        vector<vector<pair<int, int>>> adj(n);
        for (const auto& road : roads) {
            int u = road[0], v = road[1], time = road[2];
            adj[u].push_back({v, time});
            adj[v].push_back({u, time});
        }

        // dist[i] stores the minimum time to reach node i
        // ways[i] stores the number of shortest paths to reach node i
        vector<long long> dist(n, LLONG_MAX);
        vector<long long> ways(n, 0);

        // Min-priority queue stores pairs of {current_distance, node}
        priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<pair<long long, int>>> pq;

        dist[0] = 0;
        ways[0] = 1;
        pq.push({0, 0});

        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();

            // Skip outdated pairs with longer distances
            if (d > dist[u]) continue;

            for (const auto& [v, time] : adj[u]) {
                long long newDist = d + time;

                // Found a strictly shorter path to neighbor v
                if (newDist < dist[v]) {
                    dist[v] = newDist;
                    ways[v] = ways[u];
                    pq.push({newDist, v});
                }
                // Found an alternative path with the identical minimum distance
                else if (newDist == dist[v]) {
                    ways[v] = (ways[v] + ways[u]) % MOD;
                }
            }
        }

        return ways[n - 1];
    }
};
```

---

# Minimum Cost to Reach City With Discounts

## Problem
You are given an integer `n` representing cities from `0` to `n - 1` connected by bidirectional `highways` with tolls, and an integer `discounts`. You can use at most `discounts` coupons, each halving a highway's toll (`toll / 2` via integer division). Return the minimum cost to travel from city `0` to city `n - 1`, or return `-1` if it is impossible to reach.

## Example
Input: n = 5, highways = [[0,1,4],[2,1,3],[1,4,11],[3,2,3],[3,4,2]], discounts = 1
Output: 9
explaination: Go from 0 to 1 with cost 4. Then go from 1 to 4 using 1 discount, reducing the toll from 11 to 11 / 2 = 5. The minimum total cost is 4 + 5 = 9.

## Constraints
- 2 <= n <= 1000
- 1 <= highways.length <= 1000
- highways[i].length == 3
- 0 <= city1_i, city2_i <= n - 1
- 0 <= discounts <= 500
- There are no duplicate highways.

## Approach
This problem extends single-source shortest paths by tracking both current location and coupons used as a 2D state `(city, discounts_used)`. We run Dijkstra's algorithm on this state space using a min-priority queue storing tuples of `(cost, city, discounts_used)`. From any state `(u, d)`, traversing an adjacent highway to `v` with toll `w` branches into two valid transitions: traverse without a coupon paying `w` to reach `(v, d)`, or traverse with a coupon paying `w / 2` to reach `(v, d + 1)` (if `d < discounts`). Because all edge tolls are non-negative, the first time city `n - 1` is popped from the priority queue, the extracted cost is guaranteed to be optimal.

**Time:** O(E * k * log(V * k)) | **Space:** O(V * k + E)

## Code
```cpp
class Solution {
public:
    int minimumCost(int n, vector<vector<int>>& highways, int discounts) {
        // Build adjacency list: {neighbor, toll}
        vector<vector<pair<int, int>>> adj(n);
        for (const auto& h : highways) {
            int u = h[0], v = h[1], toll = h[2];
            adj[u].push_back({v, toll});
            adj[v].push_back({u, toll});
        }

        // dist[city][discounts_used] tracks the minimum cost to reach a state
        vector<vector<int>> dist(n, vector<int>(discounts + 1, INT_MAX));

        // Min-priority queue stores tuples of {cost, city, discounts_used}
        priority_queue<tuple<int, int, int>, vector<tuple<int, int, int>>, greater<tuple<int, int, int>>> pq;

        dist[0][0] = 0;
        pq.push({0, 0, 0});

        while (!pq.empty()) {
            auto [cost, u, dUsed] = pq.top();
            pq.pop();

            // Destination reached with minimal possible cost
            if (u == n - 1) return cost;

            // Skip suboptimal states
            if (cost > dist[u][dUsed]) continue;

            for (const auto& [v, toll] : adj[u]) {
                // Option 1: Move without using a discount
                int nextCost = cost + toll;
                if (nextCost < dist[v][dUsed]) {
                    dist[v][dUsed] = nextCost;
                    pq.push({nextCost, v, dUsed});
                }

                // Option 2: Move using a discount (if available)
                if (dUsed < discounts) {
                    int discountedCost = cost + toll / 2;
                    if (discountedCost < dist[v][dUsed + 1]) {
                        dist[v][dUsed + 1] = discountedCost;
                        pq.push({discountedCost, v, dUsed + 1});
                    }
                }
            }
        }

        return -1;
    }
};

```

---
# Minimum Weight Path with at Most K Consecutive Identical Characters

## Problem
Given a directed weighted graph with $n$ nodes, a string `labels` where each node $i$ has character `labels[i]`, and an integer $k$, find the minimum total edge weight of a path from node $0$ to node $n - 1$. The concatenated string of node labels along the path must not contain more than $k$ consecutive identical characters. Return `-1` if no such path exists.

## Example
Input: n = 3, edges = [[0,1,1],[1,2,1],[0,2,3]], labels = "aab", k = 1
Output: 3
Explanation: The direct path 0 -> 2 has total weight 3 and yields label sequence "ab", which has at most 1 consecutive identical character. Path 0 -> 1 -> 2 has total weight 2 but produces "aab" with 2 consecutive 'a's, violating the limit k = 1.

## Constraints
- 1 <= n == labels.length <= 5 * 10^4
- 0 <= edges.length <= 5 * 10^4
- edges[i] == [ui, vi, wi]
- 0 <= ui, vi <= n - 1
- ui != vi
- 1 <= wi <= 10^4
- labels consists of lowercase English letters
- 1 <= k <= 50

## Approach
We model the problem as shortest path on an expanded state graph where each state is `(u, count)`, representing being at node `u` with `count` consecutive identical labels ending at `u` (since the current character is fixed as `labels[u]`). When traversing an edge $(u, v, w)$, if `labels[v] == labels[u]`, the next count becomes `count + 1` (valid only if `count + 1 <= k`), otherwise the streak resets to `1`. Since edge weights are non-negative ($w_i \ge 1$), we use Dijkstra's algorithm with a min-heap initialized at state `(0, 1)` with distance 0. The first time any state with node $n - 1$ is popped from the priority queue, its distance is guaranteed to be minimal.

**Time:** O(k · (n + m) log(n · k)) | **Space:** O(n · k + m)

## Code
```cpp
class Solution {
public:
    int minCost(int n, vector<vector<int>>& edges, string labels, int k) {
        // Base case: already at destination
        if (n == 1) return 0;

        // Build adjacency list: u -> {v, weight}
        vector<vector<pair<int, int>>> adj(n);
        for (const auto& edge : edges) {
            adj[edge[0]].push_back({edge[1], edge[2]});
        }

        // dist[u][count]: minimum weight to reach node u with `count` consecutive identical labels
        const long long INF = 1e18;
        vector<vector<long long>> dist(n, vector<long long>(k + 1, INF));

        // Min-heap storing: {distance, current_node, consecutive_count}
        priority_queue<tuple<long long, int, int>, 
                       vector<tuple<long long, int, int>>, 
                       greater<tuple<long long, int, int>>> pq;

        // Start at node 0 with consecutive label count 1
        dist[0][1] = 0;
        pq.push({0, 0, 1});

        while (!pq.empty()) {
            auto [d, u, count] = pq.top();
            pq.pop();

            // First time reaching node n - 1 guarantees optimal distance
            if (u == n - 1) return d;

            // Skip outdated state
            if (d > dist[u][count]) continue;

            // Traverse outgoing edges
            for (const auto& [v, w] : adj[u]) {
                int next_count = (labels[v] == labels[u]) ? count + 1 : 1;

                // Move only if consecutive limit is satisfied and path weight improves
                if (next_count <= k && d + w < dist[v][next_count]) {
                    dist[v][next_count] = d + w;
                    pq.push({d + w, v, next_count});
                }
            }
        }

        return -1; // No valid path satisfies the condition
    }
};
```

---

# Design HashMap

## Problem
Design a hash map from scratch without using built-in map libraries. Implement `put(key, value)` to store or update a value, `get(key)` to find a value (or return `-1` if absent), and `remove(key)` to delete a key-value pair.

## Constraints
- 0 <= key, value <= 10^6
- At most 10^4 operations
## Approach
Create an array of head pointers for simple singly-linked lists (separate chaining). A modulo hash function maps each key to an index in the array. For `put`, search the linked list at that index to update the value, or add a new node to the front if not found. For `get` and `remove`, traverse the simple linked list to read or unlink the node.

**Time:** O(1) average, O(N) worst case | **Space:** O(K + N) where K is number of buckets (1000) and N is stored keys
## Code
```cpp
// Simple Node for singly linked list
struct Node {
    int key;
    int val;
    Node* next;
    Node(int k, int v, Node* n = nullptr) : key(k), val(v), next(n) {}
};

class MyHashMap {
private:
    static const int SIZE = 1000;
    Node* buckets[SIZE];

    // Simple hash function using modulo
    int getHash(int key) {
        return key % SIZE;
    }

public:
    MyHashMap() {
        for (int i = 0; i < SIZE; i++) {
            buckets[i] = nullptr;
        }
    }

    // Insert or update key-value pair
    void put(int key, int value) {
        int idx = getHash(key);
        Node* curr = buckets[idx];

        // Check if key already exists
        while (curr) {
            if (curr->key == key) {
                curr->val = value; // Update value
                return;
            }
            curr = curr->next;
        }

        // Insert new node at the beginning
        buckets[idx] = new Node(key, value, buckets[idx]);
    }

    // Get value for the key
    int get(int key) {
        int idx = getHash(key);
        Node* curr = buckets[idx];

        while (curr) {
            if (curr->key == key) {
                return curr->val;
            }
            curr = curr->next;
        }
        return -1; // Not found
    }

    // Remove key-value pair
    void remove(int key) {
        int idx = getHash(key);
        Node* curr = buckets[idx];
        Node* prev = nullptr;

        while (curr) {
            if (curr->key == key) {
                if (prev) {
                    prev->next = curr->next;
                } else {
                    buckets[idx] = curr->next;
                }
                delete curr;
                return;
            }
            prev = curr;
            curr = curr->next;
        }
    }
};
```

---

# Design Tic-Tac-Toe

Design a Tic-tac-toe game that is played between two players on a _n_ x _n_ grid.

You may assume the following rules:

1. A move is guaranteed to be valid and is placed on an empty block.
2. Once a winning condition is reached, no more moves is allowed.
3. A player who succeeds in placing _n_ of their marks in a horizontal, vertical, or diagonal row wins the game.

**Follow up:**  
Could you do better than O(_n_2) per `move()` operation?

### Approach
A naive approach would inspect the entire board after every move ($O(n^2)$) or scan the affected row, column, and diagonals ($O(n)$).

To achieve **$O(1)$ time per move**:
1. Assign a numeric value to each player:
    - **Player 1**: $+1$
    - **Player 2**: $-1$
2. Maintain counters:
    - `rows[n]`: net sum for each row.
    - `cols[n]`: net sum for each column.
    - `diagonal`: net sum for the main diagonal ($row == col$).
    - `antiDiagonal`: net sum for the anti-diagonal ($row + col == n - 1$).
3. When a player makes a move at `(row, col)`:
    - Add the player's value ($+1$ or $-1$) to `rows[row]` and `cols[col]`.
    - If on the main diagonal ($row == col$), add to `diagonal`
    - If on the anti-diagonal ($row + col == n - 1$), add to `antiDiagonal`.
4. **Winning Condition:**
    - If any of these four updated values reaches $+n$, **Player 1 wins**.
    - If any reaches $-n$, **Player 2 wins**.
    - Otherwise, no one has won yet (return `0`).

---

# Design Most Recently Used Queue
Design a queue-like data structure that moves the most recently used element to the end of the queue.

Implement the `MRUQueue` class:
- `MRUQueue(int n)` constructs the `MRUQueue` with `n` elements: `[1,2,3,...,n]`.
- `fetch(int k)` moves the `k-th` element **(1-indexed)** to the end of the queue and returns it.

One Approach is to shift the element in the array in O(n) time for each fetch() call.

An optimal implementation of `MRUQueue` uses either a Fenwick Tree / segement tree, achieving **$O(\log(n + m))$** time complexity per `fetch` call, where $n$ is the initial size and $m$ is the total number of `fetch` operations.

- Allocate an array of size $N = n + m$, where $m$ is the maximum expected number of `fetch` operations (typically $2000$).
- Place the initial elements $1, \dots, n$ at indices $1, \dots, n$.
- Maintain a **Fenwick Tree (BIT)** tracking which indices currently contain active elements: `bit[i] = 1` if index $i$ has an active element, `0` if it has been fetched/removed.

- When `fetch(k)` is called:
    - Find the index `idx` such that the prefix sum in the BIT equals $k$. This can be done in $O(\log N)$ using binary lifting directly over the Fenwick tree.
    - Retrieve `val = elements[idx]`.
    - Remove the element at `idx` by updating the Fenwick tree with `-1`.
    - Append `val` to a new index at the end (`curr_idx`), set `elements[curr_idx] = val`, and update the Fenwick tree with `+1`.

---

# Design a Text Editor

Design a text editor with a cursor that can do the following:

- **Add** text to where the cursor is.
- **Delete** text from where the cursor is (simulating the backspace key).
- **Move** the cursor either left or right.
When deleting text, only characters to the left of the cursor will be deleted. The cursor will also remain within the actual text and cannot be moved beyond it. More formally, we have that `0 <= cursor.position <= currentText.length` always holds.

**Constraints:**
- `1 <= text.length, k <= 40`
- `text` consists of lowercase English letters.
- At most `2 * 104` calls **in total** will be made to `addText`, `deleteText`, `cursorLeft` and `cursorRight`.

**Follow-up:** Could you find a solution with time complexity of `O(k)` per call?

SOL: 
**Always maintain the left part of string in left stack and right part of the string in right stack which are divided by the cursor**

**1)** **Add operation:** Push string character by character to the left stack.  
**2)** **Deletion operation:** Pop characters from the left stack and return the number of characters popped.  
**3)** **Cursor movement to left:** Pop elements from left stack and push in right stack.  
**4)** **Cursor movement to right:** Pop elements from right stack and push in left stack.

**Time Complexity of each operation:**  
`addText(string text) : O(n) {where n == length of text}`  
`deleteText(int k) : O(k)`  
`cursorLeft(int k) : O(k)`  
`cursorRight(int k) : O(k)`

---

# Design Browser History

## Problem
Design a browser history system initialized with a homepage. Support visiting new URLs (which clears all forward history), navigating `back` by up to $k$ steps, and moving `forward` by up to $k$ steps.
## Constraints
- `1 <= homepage.length <= 20`
- `1 <= url.length <= 20`
- `1 <= steps <= 100`
- `homepage` and `url` consist of lowercase English letters and `'.'`
- At most `5000` calls in total will be made to `visit`, `back`, and `forward`.

## Approach
Use two stacks: `history` to store past visited URLs (with the current page on top) and `future` to store pages available for forward navigation. Visiting a new URL pushes it onto `history` and completely clears `future`. Back navigation pops URLs from `history` into `future` (retaining at least one base URL in `history`), while forward navigation pops from `future` back into `history`, both stopping early if fewer than $k$ steps are available.

**Time:** O(1) for `visit`, O(min(k, N)) for `back` and `forward` | **Space:** O(N) where N is the total number of unique visited URLs stored

## Code
```cpp
#include <string>
#include <stack>
#include <algorithm>

using namespace std;

class BrowserHistory {
private:
    stack<string> history; // Stores current and past URLs (top is current)
    stack<string> future;  // Stores forward URLs

public:
    // Initialize browser with the homepage
    BrowserHistory(string homepage) {
        history.push(homepage);
    }
    
    // Visit a URL: push to history and clear all forward history
    void visit(string url) {
        history.push(url);
        while (!future.empty()) {
            future.pop();
        }
    }
    
    // Move back at most steps, keeping at least the homepage in history
    string back(int steps) {
        while (steps > 0 && history.size() > 1) {
            future.push(history.top());
            history.pop();
            steps--;
        }
        return history.top();
    }
    
    // Move forward at most steps using available future history
    string forward(int steps) {
        while (steps > 0 && !future.empty()) {
            history.push(future.top());
            future.pop();
            steps--;
        }
        return history.top();
    }
};

```

---

# Design Twitter

## Problem
Design a simplified Twitter service supporting tweet posting, following/unfollowing users, and retrieving the 10 most recent tweets in a user's news feed. The feed contains tweets posted by the user and anyone they follow, ordered from newest to oldest.

## Constraints
- 1 <= userId, followerId, followeeId <= 500
- 0 <= tweetId <= 10^4
- All tweet IDs are unique.
- At most 3 * 10^4 calls will be made to postTweet, getNewsFeed, follow, and unfollow.
- A user cannot follow themselves.

## Approach
The optimal design treats each user's tweet history as a reverse-chronologically sorted linked list and models feed generation as the classic **Merge K Sorted Lists** pattern using a **Max-Heap (Priority Queue)**.

![[Pasted image 20261102153056.png]]

- **Global Clock:** A monotonic counter increments on every `postTweet` call to assign a unique timestamp, establishing a total order across all tweets.
- **Tweet Storage:** Prepending each new tweet to a user's head pointer forms a linked list sorted from newest to oldest in O(1) time.
- **Social Graph:** An adjacency list using hash sets (`unordered_set<int>`) maintains followed accounts, enabling O(1) insertions and deletions for `follow` and `unfollow`.
- **Feed Generation (K-Way Merge):** Insert the latest tweet (`tweet_head`) of the user and every followee into a max-heap keyed by timestamp. In each iteration, pop the most recent tweet, record its ID, and push its preceding tweet (`next`) into the heap. Terminate once 10 tweets are retrieved or the heap is empty, avoiding the need to traverse full tweet histories.

**Time:** 
- `postTweet`: O(1)
- `follow` / `unfollow`: O(1) average
- `getNewsFeed`: O(F + k log F), where F is the number of followees and k <= 10 is the feed limit
**Space:** O(U + T + F) overall, where U is the number of users, T is total tweets stored, and auxiliary space for the heap is O(F)

## Code
```cpp
class Twitter {
private:
    int globalTime;

    // Node representing a single tweet in a user's reverse-chronological list
    struct Tweet {
        int id;
        int time;
        Tweet* next;
        Tweet(int id, int time, Tweet* next = nullptr) : id(id), time(time), next(next) {}
    };

    // User record maintaining their follow list and the head of their tweet list
    struct User {
        int id;
        unordered_set<int> followed;
        Tweet* tweet_head;

        User(int id) : id(id), tweet_head(nullptr) {
            followed.insert(id); // Follow self so own tweets appear in the feed
        }

        void post(int tweetId, int time) {
            tweet_head = new Tweet(tweetId, time, tweet_head);
        }
    };

    // Comparator to order priority queue by latest timestamp first (Max-Heap)
    struct TweetComparator {
        bool operator()(const Tweet* a, const Tweet* b) const {
            return a->time < b->time;
        }
    };

    unordered_map<int, User*> userMap;

    // Helper to fetch or create a user on demand
    User* getOrCreateUser(int userId) {
        if (userMap.find(userId) == userMap.end()) {
            userMap[userId] = new User(userId);
        }
        return userMap[userId];
    }

public:
    Twitter() : globalTime(0) {}

    void postTweet(int userId, int tweetId) {
        User* user = getOrCreateUser(userId);
        user->post(tweetId, globalTime++);
    }

    vector<int> getNewsFeed(int userId) {
        vector<int> feed;
        if (userMap.find(userId) == userMap.end()) {
            return feed;
        }

        priority_queue<Tweet*, vector<Tweet*>, TweetComparator> maxHeap;

        // Push the most recent tweet of the user and each followee
        for (int followeeId : userMap[userId]->followed) {
            if (userMap.find(followeeId) != userMap.end()) {
                Tweet* head = userMap[followeeId]->tweet_head;
                if (head != nullptr) {
                    maxHeap.push(head);
                }
            }
        }

        // K-way merge: extract at most 10 most recent tweets
        while (!maxHeap.empty() && feed.size() < 10) {
            Tweet* topTweet = maxHeap.top();
            maxHeap.pop();

            feed.push_back(topTweet->id);

            if (topTweet->next != nullptr) {
                maxHeap.push(topTweet->next);
            }
        }

        return feed;
    }

    void follow(int followerId, int followeeId) {
        User* follower = getOrCreateUser(followerId);
        getOrCreateUser(followeeId); // Ensure followee exists in registry
        follower->followed.insert(followeeId);
    }

    void unfollow(int followerId, int followeeId) {
        // Users cannot unfollow themselves
        if (userMap.find(followerId) != userMap.end() && followerId != followeeId) {
            userMap[followerId]->followed.erase(followeeId);
        }
    }
};
```

---


# LRU Cache

## Problem
Design a data structure that follows the constraints of a Least Recently Used (LRU) cache. Implement `get(key)` to retrieve a value and `put(key, value)` to update or insert a key-value pair, both in $O(1)$ average time. When the cache reaches its `capacity`, invalidate and remove the least recently used key before inserting a new item.

## Constraints
- 1 <= capacity <= 3000
- 0 <= key <= 10^4
- 0 <= value <= 10^5
- At most 2 * 10^5 calls will be made to get and put.

## Approach
Combine a doubly linked list with a hash map (`unordered_map`) to achieve $O(1)$ time complexity for both operations. Pseudo-nodes (dummy head and dummy tail) eliminate edge cases when inserting and deleting nodes. The hash map stores keys mapped to their corresponding doubly linked list node pointers for direct $O(1)$ access. On every access or update (`get` or existing `put`), detach the target node and move it right after the dummy head (Most Recently Used position). When capacity is exceeded during an insertion, remove the node directly preceding the dummy tail (Least Recently Used) from both the list and the hash map.

**Time:** O(1) for both `get` and `put` operations | **Space:** O(capacity) for storing at most `capacity` entries in the hash map and list

## Code
```cpp
class LRUCache {
private:
    struct Node {
        int key;
        int val;
        Node* prev;
        Node* next;
        Node(int k, int v) : key(k), val(v), prev(nullptr), next(nullptr) {}
    };

    int cap;
    unordered_map<int, Node*> cache;
    Node* head; // Dummy head: MRU is next to head
    Node* tail; // Dummy tail: LRU is prev to tail

    // Helper to insert a node right after dummy head (mark as most recently used)
    void addNode(Node* node) {
        node->next = head->next;
        node->prev = head;
        head->next->prev = node;
        head->next = node;
    }

    // Helper to remove an existing node from the doubly linked list
    void removeNode(Node* node) {
        Node* prevNode = node->prev;
        Node* nextNode = node->next;
        prevNode->next = nextNode;
        nextNode->prev = prevNode;
    }

    // Move an accessed/updated node to the front (MRU position)
    void moveToHead(Node* node) {
        removeNode(node);
        addNode(node);
    }

    // Evict the least recently used node right before dummy tail
    Node* popTail() {
        Node* lru = tail->prev;
        removeNode(lru);
        return lru;
    }

public:
    LRUCache(int capacity) : cap(capacity) {
        head = new Node(-1, -1);
        tail = new Node(-1, -1);
        head->next = tail;
        tail->prev = head;
    }

    int get(int key) {
        if (cache.find(key) == cache.end()) {
            return -1;
        }
        Node* node = cache[key];
        moveToHead(node);
        return node->val;
    }

    void put(int key, int value) {
        if (cache.find(key) != cache.end()) {
            Node* node = cache[key];
            node->val = value;
            moveToHead(node);
        } else {
            Node* newNode = new Node(key, value);
            cache[key] = newNode;
            addNode(newNode);

            if (cache.size() > cap) {
                Node* evicted = popTail();
                cache.erase(evicted->key);
                delete evicted;
            }
        }
    }
};
```

---

# LFU Cache

## Problem
Design an LFU (Least Frequently Used) cache supporting `get` and `put` operations in O(1) average time.
When eviction is required, remove the key with the lowest frequency. If multiple keys have the same frequency, evict the least recently used key.

## Constraints
- 1 <= capacity <= 10^4
- 0 <= key <= 10^5
- 0 <= value <= 10^9
- At most 2 * 10^5 calls to get and put.

## Approach
Use two hash maps and frequency-based doubly linked lists.
- `nodes` stores each key's value, frequency, and iterator to its position in the frequency list.
- `freqKeys` maps each frequency to a list of keys, maintaining MRU at the front and LRU at the back.
- `minFreq` tracks the minimum frequency currently present in the cache.
- On every get or update, move the key to the front of the next frequency list.
- When capacity is reached, evict the key at the back of the `minFreq` list.

**Time:** O(1) average per operation | **Space:** O(capacity)

## Code
```cpp
class LFUCache {
    struct Node {
        int value, freq;
        list<int>::iterator it; // IMP pointer ayti not complete list

        Node(int v, int f, list<int>::iterator iter)
            : value(v), freq(f), it(iter) {}
    };

    int capacity, minFreq;

    // key -> {value, frequency, iterator}
    unordered_map<int, Node> nodes;

    // frequency -> keys (MRU at front, LRU at back)
    unordered_map<int, list<int>> freqKeys;

    void increaseFreq(int key) {
        Node& node = nodes[key];
        int f = node.freq;

        // Remove key from its current frequency list
        freqKeys[f].erase(node.it);

        // Update minimum frequency if the list becomes empty
        if (freqKeys[f].empty()) {
            freqKeys.erase(f);

            if (minFreq == f) {
                minFreq++;
            }
        }

        // Move key to the next frequency list
        node.freq++;
        freqKeys[node.freq].push_front(key);
        node.it = freqKeys[node.freq].begin();
    }

public:
    LFUCache(int capacity) {
        this->capacity = capacity;
        minFreq = 0;
    }

    int get(int key) {
        if (nodes.find(key) == nodes.end()) {
            return -1;
        }

        increaseFreq(key);
        return nodes[key].value;
    }

    void put(int key, int value) {
        if (capacity == 0) return;

        // Update existing key
        if (nodes.find(key) != nodes.end()) {
            nodes[key].value = value;
            increaseFreq(key);
            return;
        }

        // Evict LFU key; break ties using LRU
        if (nodes.size() == capacity) {
            int victim = freqKeys[minFreq].back();

            freqKeys[minFreq].pop_back();
            nodes.erase(victim);

            if (freqKeys[minFreq].empty()) {
                freqKeys.erase(minFreq);
            }
        }

        // Insert new key with frequency 1
        freqKeys[1].push_front(key);

        nodes.emplace(
            key,
            Node(value, 1, freqKeys[1].begin())
        );

        minFreq = 1;
    }
};
```

---

# 415. Add Strings

## Problem
Given two non-negative integers represented as strings `num1` and `num2`, return the sum of `num1` and `num2` as a string. You must solve the problem without using any built-in BigInteger library or directly converting the inputs to integers.

## Example
Input: num1 = "456", num2 = "77"
Output: "533"
explaination: Starting from the least significant digits: 6 + 7 = 13 (digit 3, carry 1), then 5 + 7 + 1 = 13 (digit 3, carry 1), then 4 + 1 = 5 (digit 5, carry 0). Combining them from right to left gives "533".

**Time:** O(max(N, M)) | **Space:** O(1)

## Code
```cpp
using namespace std;

class Solution {
public:
    string addStrings(string num1, string num2) {
        int i = num1.length() - 1;
        int j = num2.length() - 1;
        int carry = 0;
        string ans = "";

        // Traverse both strings from right to left while digits or carry remain
        while (i >= 0 || j >= 0 || carry) {
            int sum = carry;

            if (i >= 0) {
                sum += num1[i] - '0';
                i--;
            }
            if (j >= 0) {
                sum += num2[j] - '0';
                j--;
            }

            // Append current digit and compute new carry
            ans += (sum % 10) + '0';
            carry = sum / 10;
        }

        // Reverse to restore most significant digit first
        reverse(ans.begin(), ans.end());
        return ans;
    }
};
```

---


# 647. Palindromic Substrings

## Problem
Given a string `s`, return the total number of palindromic substrings in it. A substring is a contiguous sequence of characters within the string, and a palindrome reads the same backward as forward.

## Example
Input: s = "aaa"
Output: 6
explaination: Six palindromic substrings: "a", "a", "a", "aa", "aa", "aaa".

## Constraints
- 1 <= s.length <= 1000
- s consists of lowercase English letters.

## Approach
Every palindrome expands symmetrically around its center. In a string of length `N`, there are `2N - 1` potential centers: `N` single-character centers for odd-length palindromes and `N - 1` two-character gaps for even-length palindromes. We iterate through each center and expand outward with two pointers as long as characters match and indices stay within bounds. Each successful match denotes a valid palindromic substring, yielding an optimal in-place solution with constant space.

**Time:** O(N^2) | **Space:** O(1)

## Code
```cpp
using namespace std;

class Solution {
    int count = 0;

    void extendPalindrome(const string& s, int left, int right) {
        // Expand outward from the center while characters match
        while (left >= 0 && right < s.length() && s[left] == s[right]) {
            count++;
            left--;
            right++;
        }
    }

public:
    int countSubstrings(string s) {
        if (s.empty()) return 0;

        // Check all 2N - 1 possible palindrome centers
        for (int i = 0; i < s.length(); i++) {
            extendPalindrome(s, i, i);     // Odd-length palindromes (single-character center)
            extendPalindrome(s, i, i + 1); // Even-length palindromes (two-character center)
        }

        return count;
    }
};
```

---

# ⭐Next Permutation / Next Greater Element III

## Problem
Given an array of integers (or a positive 32-bit integer $n$), rearrange the elements (or digits) to form the lexicographically next greater permutation. If no such rearrangement is possible (the sequence is in descending order), wrap to the lowest possible order (for arrays) or return `-1` (for a 32-bit integer, including 32-bit signed overflow).

## Example
Input: nums = [1, 2, 3] / n = 123  
Output: [1, 3, 2] / 132  
explaination: The next lexicographically larger permutation of sequence (1, 2, 3) is (1, 3, 2).

## Constraints
- Next Permutation: $1 \le \text{nums.length} \le 100$, $0 \le \text{nums}[i] \le 100$
- Next Greater Element III: $1 \le n \le 2^{31} - 1$

![[Pasted image 20261104074918.png]]
## Approach
Scan right-to-left to find the first index $i$ where $A[i] < A[i+1]$ (the first decrease from the back). If no such $i$ exists, the sequence is maximally sorted, so reverse the entire sequence (or return `-1` for an integer). Otherwise, scan from the right again to find the smallest element $A[j] > A[i]$, swap $A[i]$ and $A[j]$, and reverse the suffix starting at $i + 1$ to minimize its order. For 32-bit integers, convert to a string, perform the algorithm, and return `-1` if the parsed result exceeds `INT_MAX`.

**Time:** O(N) | **Space:** O(1) auxiliary (O(log₁₀ n) space for integer digit conversion)

## Code
```cpp
// Part 1: LeetCode 31 - Next Permutation
class SolutionNextPermutation {
public:
    void nextPermutation(vector<int>& nums) {
        int n = nums.size();
        int i = n - 2;

        // Step 1: Find the first decreasing element from the right
        while (i >= 0 && nums[i] >= nums[i + 1]) {
            i--;
        }

        // Step 2: If found, find the element just larger than nums[i] from the right
        if (i >= 0) {
            int j = n - 1;
            while (nums[j] <= nums[i]) {
                j--;
            }
            swap(nums[i], nums[j]);
        }

        // Step 3: Reverse the suffix to obtain the smallest lexicographical order
        reverse(nums.begin() + i + 1, nums.end());
    }
};

// Part 2: LeetCode 556 - Next Greater Element III
class SolutionNextGreaterElementIII {
public:
    int nextGreaterElement(int n) {
        string s = to_string(n);
        int len = s.length();
        int i = len - 2;

        // Step 1: Find the first decreasing digit from the right
        while (i >= 0 && s[i] >= s[i + 1]) {
            i--;
        }

        // If digits are in descending order, no larger permutation exists
        if (i < 0) return -1;

        // Step 2: Find the smallest digit to the right that is greater than s[i]
        int j = len - 1;
        while (s[j] <= s[i]) {
            j--;
        }
        swap(s[i], s[j]);

        // Step 3: Reverse the suffix
        reverse(s.begin() + i + 1, s.end());

        // Step 4: Handle 32-bit signed integer overflow
        long long res = stoll(s);
        return (res > INT_MAX) ? -1 : static_cast<int>(res);
    }
};
```

---

# Can Make Palindrome from Substring

## Problem
Given a string `s` and an array of queries `[left, right, k]`, determine if the substring `s[left...right]` can be rearranged and modified into a palindrome. You can rearrange the substring in any order and replace at most `k` characters with any lowercase English letter.

## Example
Input: s = "abcda", queries = [[3,3,0],[1,2,0],[0,3,1],[0,3,2],[0,4,1]]  
Output: [true,false,false,true,true]  

## Constraints
- $1 \le s.\text{length}, \text{queries}.\text{length} \le 10^5$
- $0 \le \text{left}_i \le \text{right}_i < s.\text{length}$

## Approach
Any two identical characters can be rearranged into symmetric pairs on both sides of a palindrome, leaving only characters with odd occurrences to resolve. At most one odd-count character can sit in the center, so pairing up the remaining odd characters requires at least $\lfloor \text{odd\_count} / 2 \rfloor$ replacements. By building a prefix sum table of character counts for each prefix of `s`, the frequency of each character $c$ in substring `s[left...right]` is obtained via `cnt[right + 1][c] - cnt[left][c]`. For each query, iterate through the 26 lowercase English letters to sum the odd frequencies and check if $\text{odd\_count} / 2 \le k$.

**Time:** O(26N + 26Q) = O(N + Q) | **Space:** O(26N) = O(N)

## Code
```cpp
using namespace std;

class Solution {
public:
    vector<bool> canMakePaliQueries(string s, vector<vector<int>>& queries) {
        int n = s.length();
        // cnt[i][c] stores the frequency of character c in prefix s[0...i-1]
        vector<vector<int>> cnt(n + 1, vector<int>(26, 0));

        // Step 1: Precompute prefix frequencies for each character
        for (int i = 0; i < n; ++i) {
            cnt[i + 1] = cnt[i];
            cnt[i + 1][s[i] - 'a']++;
        }

        vector<bool> ans;
        ans.reserve(queries.size());

        // Step 2: Answer each query using the difference in prefix counts
        for (const auto& q : queries) {
            int left = q[0], right = q[1], k = q[2];
            int oddCount = 0;

            for (int c = 0; c < 26; ++c) {
                // Count characters appearing an odd number of times in s[left...right]
                oddCount += (cnt[right + 1][c] - cnt[left][c]) % 2;
            }

            // Replacing half of the odd-count characters is sufficient
            ans.push_back((oddCount / 2) <= k);
        }

        return ans;
    }
};

```

---

# 1202. Smallest String With Swaps

## Problem
Given a string `s` and pairs of indices that can be swapped any number of times, return the lexicographically smallest string possible.

Swaps are transitive, meaning all indices belonging to the same connected component can exchange their characters freely.

## ExampleA
Input: s = "dcab", pairs = [[0,3],[1,2]]

Output: "bacd"

explaination: 
- Component 1: indices {0, 3}, characters {d, b} → sorted: {b, d}.
- Component 2: indices {1, 2}, characters {c, a} → sorted: {a, c}.
- Place the sorted characters at their corresponding indices in increasing order.
- Result: "bacd".

## Constraints
- 1 <= s.length <= 10^5
- 0 <= pairs.length <= 10^5

## Approach
- Use **DSU (Union-Find)** to group indices into connected components. Merge components using union by size and path compression.
- For every index, find its component root and insert its character into a min heap associated with that root.
- The min heap ensures that the smallest available character in each component is selected first.
- Traverse indices from left to right, extract the smallest character from the corresponding component's heap, and place it in the answer.
- Since characters can be rearranged freely within a connected component, this greedy assignment produces the lexicographically smallest string.

**Time:** O((n + m) α(n) + n log n) | **Space:** O(n)

## Code
```cpp
class Solution {
public:
    vector<int> parent, sz;

    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);

        return parent[x];
    }

    void unite(int a, int b) {
        a = find(a);
        b = find(b);

        if (a == b) return;

        // Union by size
        if (sz[a] < sz[b])
            swap(a, b);

        parent[b] = a;
        sz[a] += sz[b];
    }

    string smallestStringWithSwaps(
        string s,
        vector<vector<int>>& pairs
    ) {
        int n = s.size();

        // Initialize DSU
        parent.resize(n);
        sz.assign(n, 1);
        iota(parent.begin(), parent.end(), 0);

        // Build connected components
        for (auto& p : pairs) {
            unite(p[0], p[1]);
        }

        // Group characters using min heaps
        vector<priority_queue<char,
            vector<char>, greater<char>>> pq(n);

        for (int i = 0; i < n; i++) {
            int root = find(i);
            pq[root].push(s[i]);
        }

        // Construct lexicographically smallest string
        string ans = s;

        for (int i = 0; i < n; i++) {
            int root = find(i);

            ans[i] = pq[root].top();
            pq[root].pop();
        }

        return ans;
    }
};
```

---

# Longest Consecutive Sequence


## Problem
Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence. The algorithm must run in $O(n)$ runtime complexity.


## ExampleA
Input: nums = [100,4,200,1,3,2]
Output: 4
explaination: The longest consecutive elements sequence is [1, 2, 3, 4], which has a length of 4.

## Constraints
- 0 <= nums.length <= 10^5
- -10^9 <= nums[i] <= 10^9

## Approach
Insert all elements into an `unordered_set` to enable $O(1)$ average-time lookups. Iterate through the set and check if `num - 1` exists; if it does not, `num` is the beginning of a sequence. From each sequence start, repeatedly check for `num + 1` to compute streak length. Because each number is only traversed as part of an inner loop once, total traversal is linear.

**Time:** O(n) | **Space:** O(n)

## Code
```cpp

class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        unordered_set<int> numSet(nums.begin(), nums.end());
        int longestStreak = 0;

        for (int num : numSet) {
	        if (numSet.count(num - 1))continue;
	        
            // Only start counting if 'num' is the beginning of a sequence
			int currentNum = num;
			int currentStreak = 1;

			// Count consecutive numbers in the streak
			while (numSet.count(currentNum + 1)) {
				currentNum++;
				currentStreak++;
			}

			longestStreak = max(longestStreak, currentStreak);
        }

        return longestStreak;
    }
};
```

---

# Min Cost to Connect All Points


## Problem
You are given an array `points` representing integer coordinates of points on a 2D plane. Connecting any two points costs their Manhattan distance, $|x_i - x_j| + |y_i - y_j|$. Return the minimum total cost to connect all points such that there is a path between every pair.


## ExampleA
Input: points = [[0,0],[2,2],[3,10],[5,2],[7,0]]
Output: 20
explaination: Connect the points using 4 edges: (0,0)-(2,2) cost 4, (2,2)-(5,2) cost 3, (5,2)-(7,0) cost 4, and (2,2)-(3,10) cost 9, giving a minimum total cost of 20.
![[Pasted image 20261104120257.png|254]]

## Constraints
- 1 <= points.length <= 1000
- -10^6 <= xi, yi <= 10^6
- All pairs (xi, yi) are distinct.

## Approach
Model the problem as finding a Minimum Spanning Tree (MST) on a complete graph where each edge represents the Manhattan distance between two points. Build a list of all $V(V - 1) / 2$ edges and sort them in non-decreasing order of cost. Using Kruskal's algorithm with a Disjoint Set Union (DSU) structure that applies path compression and union by rank, greedily add the lowest-cost edge that connects two previously unconnected components until $V - 1$ edges are included.

**Time:** O(V^2 log V) | **Space:** O(V^2)

## Code
```cpp
// Disjoint Set Union (DSU) with path compression and rank optimization
class DSU {
private:
    vector<int> parent;
    vector<int> rank;

public:
    DSU(int n) : parent(n), rank(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int node) {
        if (parent[node] == node)
            return node;
        return parent[node] = find(parent[node]); // Path compression
    }

    bool unite(int u, int v) {
        int rootU = find(u);
        int rootV = find(v);
        if (rootU == rootV) return false;

        // Union by rank
        if (rank[rootU] < rank[rootV]) {
            parent[rootU] = rootV;
        } else if (rank[rootU] > rank[rootV]) {
            parent[rootV] = rootU;
        } else {
            parent[rootV] = rootU;
            rank[rootU]++;
        }
        return true;
    }
};

class Solution {
public:
    int minCostConnectPoints(vector<vector<int>>& points) {
        int n = points.size();
        vector<tuple<int, int, int>> edges;

        // Generate all edges with their Manhattan distances
        for (int i = 0; i < n; ++i) {
            for (int j = i + 1; j < n; ++j) {
                int dist = abs(points[i][0] - points[j][0]) + abs(points[i][1] - points[j][1]);
                edges.emplace_back(dist, i, j);
            }
        }

        // Sort edges by weight in ascending order
        sort(edges.begin(), edges.end());

        DSU dsu(n);
        int totalCost = 0;
        int edgesConnected = 0;

        // Greedily select the minimum-weight valid edges
        for (const auto& [cost, u, v] : edges) {
            if (dsu.unite(u, v)) {
                totalCost += cost;
                edgesConnected++;
                if (edgesConnected == n - 1) {
                    break;
                }
            }
        }

        return totalCost;
    }
};
```

---
# Minimum Time for K Connected Components

## Problem
You are given an integer `n` representing nodes in an undirected graph, an array of weighted edges where each edge is `[u, v, time]`, and an integer `k`. At any time $t$, all edges with weight greater than $t$ are removed; find the minimum time $t$ such that the graph has at least $k$ connected components.

Input: n = 5, edges = [[0,1,4],[1,2,3],[2,3,2],[3,4,1]], k = 3
Output: 2
explaination: Removing edges with time > 2 leaves edges with weights 2 and 1. The resulting components are {0}, {1}, and {2, 3, 4}, totaling 3 components with the maximum remaining edge weight being 2.

## Constraints
- 1 <= n <= 10^5
- 1 <= edges.length <= 10^5
- edges[i].length == 3

## Approach
With no edges present (time $t = 0$), there are $n$ isolated components. By processing edges in descending order of weight (reverse sorting), adding edges sequentially decreases the number of connected components. Using Disjoint Set Union (DSU) to merge endpoints, we track when the total component count drops strictly below $k$; the weight of that very edge is the minimum time threshold where at least $k$ components still exist.

**Time:** O(E log E + E * α(V)) | **Space:** O(V + E)

## Code
```cpp
// Disjoint Set Union (DSU) with path compression and rank optimization
class DSU {
private:
    vector<int> parent;
    vector<int> rank;

public:
    DSU(int n) : parent(n), rank(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int node) {
        if (parent[node] == node) {
            return node;
        }
        return parent[node] = find(parent[node]); // Path compression
    }

    bool unite(int u, int v) {
        int rootU = find(u);
        int rootV = find(v);
        if (rootU == rootV) return false;

        // Union by rank
        if (rank[rootU] < rank[rootV]) {
            parent[rootU] = rootV;
        } else if (rank[rootU] > rank[rootV]) {
            parent[rootV] = rootU;
        } else {
            parent[rootV] = rootU;
            rank[rootU]++;
        }
        return true;
    }
};

class Solution {
public:
    int minTimeForKComponents(int n, vector<vector<int>>& edges, int k) {
        // If graph already needs n components or more, no edges need to remain
        if (k >= n) {
            return 0;
        }

        // Sort edges in descending order based on time weight
        sort(edges.begin(), edges.end(), [](const vector<int>& a, const vector<int>& b) {
            return a[2] > b[2];
        });

        DSU dsu(n);
        int components = n;

        // Add edges from largest weight to smallest
        for (const auto& edge : edges) {
            int u = edge[0];
            int v = edge[1];
            int weight = edge[2];

            if (dsu.unite(u, v)) {
                components--;
                // If adding this edge reduces components below k, 
                // this edge's weight is the minimum time needed.
                if (components < k) {
                    return weight;
                }
            }
        }

        return 0;
    }
};
```

---
#  Palindromic Substrings
## Problem
Given a string `s`, return the total number of palindromic substrings within it. A substring is a contiguous sequence of characters inside the string, and substrings with different start or end indices are counted as distinct even if they consist of identical characters.


## ExampleA
Input: s = "aaa"
Output: 6
explaination: Six palindromic strings: "a", "a", "a", "aa", "aa", "aaa".

## Constraints
- `1 <= s.length <= 1000`
- `s` consists of lowercase English letters.

## Approach
The cleanest practical approach for the given constraints (`n <= 1000`) is the **Expand Around Center** technique. Every palindrome mirrors around a center, which can be a single character (for odd-length palindromes) or the space between two adjacent characters (for even-length palindromes), yielding `2n - 1` possible centers. For each center, we expand two pointers outward (`left` moving left, `right` moving right) as long as the characters match and stay within bounds. Each valid expansion step forms a new palindrome and increments our count, avoiding DP table overhead entirely.

**Time:** O(n^2) | **Space:** O(1)

## Code
```cpp
#include <string>

using namespace std;

class Solution {
public:
    int countSubstrings(string s) {
        int totalCount = 0;
        int n = s.length();
        
        for (int i = 0; i < n; ++i) {
            // Count odd-length palindromes centered at index i
            totalCount += expandAroundCenter(s, i, i);
            
            // Count even-length palindromes centered between i and i + 1
            totalCount += expandAroundCenter(s, i, i + 1);
        }
        
        return totalCount;
    }

private:
    int expandAroundCenter(const string& s, int left, int right) {
        int count = 0;
        // Expand outward while within bounds and characters match
        while (left >= 0 && right < s.length() && s[left] == s[right]) {
            count++;
            left--;
            right++;
        }
        return count;
    }
};
```

---

# 556. Next Greater Element III

## Problem
Given a positive integer `n`, find the smallest integer which has the exact same digits existing in the integer `n` and is greater in value than `n`. If no such positive integer exists, or if the returned integer does not fit in a 32-bit signed integer (`INT_MAX`), return `-1`.

Input: n = 12
Output: 21
explaination: Using the same digits (1 and 2), the next greater number after 12 is 21.

## Constraints
- `1 <= n <= 2^31 - 1`

## Approach
This problem is equivalent to finding the **Next Lexicographical Permutation** of the digits of `n`. Convert `n` to a string and scan from right to left to find the first digit that is smaller than the digit immediately to its right (the pivot). If no such digit exists, the digits are in descending order and no greater permutation is possible, so return `-1`. Otherwise, find the smallest digit to the right of the pivot that is strictly greater than the pivot, swap them, and reverse the suffix after the pivot index to minimize the increase. Finally, convert the string back to a `long long` and verify it fits within the 32-bit signed integer limit (`INT_MAX`).

**Time:** O(D) | **Space:** O(D) *(where D <= 10 is the number of digits in `n`, which is effectively O(1))*

## Code
```cpp
class Solution {
public:
    int nextGreaterElement(int n) {
        string s = to_string(n);
        
        // Step 1-3: std::next_permutation rearranges the string into the next 
        // lexicographically greater permutation in O(D) time, or returns false if none exists.
        if (!next_permutation(s.begin(), s.end())) {
            return -1;
        }
        
        // Convert back to numeric value using 64-bit integer to safely check for 32-bit overflow
        long long ans = stoll(s);
        
        // Return -1 if the result exceeds the 32-bit signed integer maximum
        return (ans > INT_MAX) ? -1 : static_cast<int>(ans);
    }
};
```

---

#  Find Maximum Number of Non Intersecting Substrings

## Problem
Given a string `word`, return the maximum number of non-intersecting substrings that are at least four characters long and start and end with the same letter.

Input: word = "abcdeafdef"
Output: 2
explaination: The two non-intersecting valid substrings are "abcdea" and "fdef".

## Constraints
- `1 <= word.length <= 2 * 10^5`
- `word` consists only of lowercase English letters.

## Approach
This is an **Interval Scheduling (Greedy)** problem where we want to select the maximum number of disjoint valid intervals. By standard greedy principles, always picking the valid substring that ends as early as possible leaves the maximum remaining characters for future substrings. As we iterate through the string, we record the first seen index of each character since the end of the last chosen substring in a fixed-size array of size 26. Whenever the current character `word[i]` has been seen at `firstSeen[c]` and the length `i - firstSeen[c] + 1 >= 4`, we greedily form a substring, increment our count, and reset all recorded positions to `-1` so subsequent substrings cannot intersect with the one just formed.

**Time:** O(N) | **Space:** O(1) *(26-element array for lowercase English letters)*

## Code
```cpp
#include <iostream>
#include <string>
#include <vector>
#include <algorithm>

using namespace std;

class Solution {
public:
    int maxSubstrings(string word) {
        int ans = 0;
        // Stores the earliest index of each character in the current active segment
        vector<int> firstSeen(26, -1);
        
        for (int i = 0; i < word.length(); ++i) {
            int c = word[i] - 'a';
            
            // Record the first occurrence of the character in the current window
            if (firstSeen[c] == -1) {
                firstSeen[c] = i;
            } 
            // If a valid substring of length >= 4 can be formed, take it greedily
            else if (i - firstSeen[c] + 1 >= 4) {
                ++ans;
                // Reset seen indices so future substrings do not overlap with this one
                fill(firstSeen.begin(), firstSeen.end(), -1);
            }
        }
        
        return ans;
    }
};
```

---

#  Can Make Palindrome from Substring

## Problem
Given a string `s` and an array of `queries` where `queries[i] = [left, right, k]`, determine for each query if the substring `s[left..right]` can be rearranged and have at most `k` characters replaced to form a palindrome. Return a boolean array of answers for all queries.


Input: s = "abcda", queries = [[3,3,0],[1,2,0],[0,3,1],[0,3,2],[0,4,1]]
Output: [true,false,false,true,true]
explaination: For query [0,3,2], substring "abcd" has 4 characters with odd frequencies; replacing 2 characters (e.g., changing 'c' to 'a' and 'd' to 'b') allows rearranging into "abba".

## Constraints
- `1 <= s.length, queries.length <= 10^5`
- `0 <= left <= right < s.length`
- `0 <= k <= s.length`
- `s` consists of lowercase English letters.

## Approach
Since characters in the substring can be freely rearranged, only the parity (odd or even count) of each character's frequency matters. A substring can be rearranged into a palindrome if at most one character appears an odd number of times, and each replacement can fix two odd-frequency characters by turning one into the other (thus needing `odd_count / 2` replacements). We can represent the frequency parity of the 26 lowercase letters using a 26-bit integer **Prefix XOR Bitmask**, where the $i$-th bit is `1` if the $i$-th letter has an odd count in the prefix. For each query `[left, right, k]`, we compute the substring's parity mask in $O(1)$ time via `prefix[right + 1] ^ prefix[left]`, count the set bits (`odd_count`), and check if `odd_count / 2 <= k`.

**Time:** O(N + Q) | **Space:** O(N) *(where N is the length of `s` and Q is the number of queries, excluding the output array)*

## Code
```cpp
class Solution {
public:
    vector<bool> canMakePaliQueries(string s, vector<vector<int>>& queries) {
        int n = s.length();
        // prefix[i] stores the 26-bit parity mask for s[0..i-1]
        vector<int> prefix(n + 1, 0);
        
        for (int i = 0; i < n; ++i) {
            int bit = 1 << (s[i] - 'a');
            prefix[i + 1] = prefix[i] ^ bit;
        }
        
        vector<bool> ans;
        ans.reserve(queries.size());
        
        for (const auto& q : queries) {
            int left = q[0], right = q[1], k = q[2];
            
            // XOR gives characters with odd frequencies in s[left..right]
            int mask = prefix[right + 1] ^ prefix[left];
            int odd_count = __builtin_popcount(mask);
            
            // Each replacement fixes 2 odd counts; 1 odd count can sit in the middle
            ans.push_back((odd_count / 2) <= k);
        }
        
        return ans;
    }
};
```

---

# Rabin Karp / Rolling Hash

Code:
```cpp
void rabinKarp(string &text, string &pattern) {
    int n = text.size();
    int m = pattern.size();

    if (m > n) return;

    const int base = 256;
    const int mod = 1e9 + 7;

    long long pHash = 0, tHash = 0;
    long long power = 1;

    // Calculate base^(m-1)
    for (int i = 0; i < m - 1; i++)
        power = (power * base) % mod;

    // Calculate initial hashes
    for (int i = 0; i < m; i++) {
        pHash = (pHash * base + pattern[i]) % mod;
        tHash = (tHash * base + text[i]) % mod;
    }

    // Slide pattern over text
    for (int i = 0; i <= n - m; i++) {

        // Hash matches
        if (pHash == tHash) {
            if (text.substr(i, m) == pattern)
                cout << "Pattern found at index " << i << '\n';
        }

        // Calculate next window hash
        if (i < n - m) {
            tHash = (tHash - (text[i] * power) % mod + mod) % mod;
            tHash = (tHash * base + text[i + m]) % mod;
        }
    }
}

int main() {
    string text = "ababcabcabc";
    string pattern = "abc";

    rabinKarp(text, pattern);

    return 0;
}
```

# KMP

Code:
```cpp
// Build LPS array
vector<int> computeLPS(string &pat) {
    int m = pat.size();
    vector<int> lps(m, 0);

    int len = 0;
    int i = 1;

    while (i < m) {
        if (pat[i] == pat[len]) {
            lps[i] = ++len;
            i++;
        }
        else {
            if (len != 0) {
                len = lps[len - 1];
            }
            else {
                lps[i] = 0;
                i++;
            }
        }
    }

    return lps;
}

// KMP Search
void KMP(string &text, string &pat) {
    int n = text.size();
    int m = pat.size();

    vector<int> lps = computeLPS(pat);

    int i = 0, j = 0;

    while (i < n) {
        if (text[i] == pat[j]) {
            i++;
            j++;
        }

        if (j == m) {
            cout << "Pattern found at index " << i - j << '\n';
            j = lps[j - 1];
        }
        else if (i < n && text[i] != pat[j]) {
            if (j != 0)
                j = lps[j - 1];
            else
                i++;
        }
    }
}

int main() {
    string text = "ababcabcabc";
    string pat = "abc";

    KMP(text, pat);

    return 0;
}
```

---

# Repeated Substring Pattern

## Problem
Given a string `s`, determine whether it can be constructed by repeating one of its substrings multiple times.

Return `true` if possible, otherwise return `false`.

## ExampleA
Input: s = "abab"

Output: true

explaination: The substring "ab" repeated twice gives "abab".

## Constraints
- 1 <= s.length <= 10^4
- `s` consists of lowercase English letters.

## Approach
Use KMP to construct the LPS (Longest Prefix Suffix) array.
- `lps[n-1]` gives the length of the longest proper prefix that is also a suffix of the entire string.
- Calculate the potential repeating substring length: `len = n - lps[n-1]`.
- The string is formed by repeating a substring if `lps[n-1] > 0` and `n % len == 0`.
- Otherwise, return `false`.

**Time:** O(n) | **Space:** O(n)

## Code
```cpp
class Solution {
public:
    bool repeatedSubstringPattern(string s) {
        int n = s.size();
        vector<int> lps(n, 0);

        int len = 0;
        int i = 1;

        // Build LPS array
        while (i < n) {
            if (s[i] == s[len]) {
                lps[i++] = ++len;
            }
            else {
                if (len != 0) {
                    len = lps[len - 1];
                }
                else {
                    lps[i++] = 0;
                }
            }
        }

        int longest = lps[n - 1];
        int patternLen = n - longest;

        return longest > 0 && n % patternLen == 0;
    }
};
```

---

# Longest Repeating and Non-Overlapping Substring

## Problem
Given a string `s`, find the longest substring that appears at least twice without overlapping.
Return `"-1"` if no such substring exists. If multiple answers exist, return the one whose first occurrence is earliest.

## ExampleA
Input: s = "acdcdacdc"

Output: "acdc"

explaination: The substring "acdc" appears twice, starting at indices 0 and 5. The occurrences do not overlap.

## Constraints
- The input is a string `s`.
- The two occurrences must not overlap.

## Approach
Use Binary Search on the length of the repeating substring.
- For each candidate length, use Rabin-Karp rolling hash to calculate hashes of all windows.
- Store previous starting indices for each hash in an unordered_map.
- Check whether two windows have the same hash and their starting indices differ by at least the substring length.
- Verify actual substring equality to handle hash collisions.
- Track the earliest starting position and binary search for the maximum valid length.

**Time:** Expected O(n log n), Worst O(n² log n) due to hash collisions | **Space:** O(n)

## Code
```cpp
string longestSubstring(string s) {
    int n = s.size();

    const long long MOD1 = 1e9 + 7;
    const long long MOD2 = 1e9 + 9;
    const long long BASE = 31;

    // Returns the earliest starting index for a given length.
    // Returns -1 if no valid non-overlapping pair exists.
    auto check = [&](int len) -> int {

        long long power1 = 1, power2 = 1;

        for (int i = 1; i < len; i++) {
            power1 = power1 * BASE % MOD1;
            power2 = power2 * BASE % MOD2;
        }

        auto val = [&](int i) {
            return (int)(char)s[i] + 1;
        };

        long long h1 = 0, h2 = 0;

        // Initial window hash
        for (int i = 0; i < len; i++) {
            h1 = (h1 * BASE + val(i)) % MOD1;
            h2 = (h2 * BASE + val(i)) % MOD2;
        }

        unordered_map<long long, vector<int>> seen;
        seen.reserve(n * 2);

        int bestStart = n;

        for (int i = 0; i + len <= n; i++) {

            // Combine both hashes into one key
            long long key =
                (long long)h1 * MOD2 + h2;

            auto it = seen.find(key);

            if (it != seen.end()) {
                for (int j : it->second) {

                    // Ensure the two substrings do not overlap
                    if (j + len > i)
                        break;

                    // Verify equality to handle hash collisions
                    if (s.compare(j, len, s, i, len) == 0) {
                        bestStart = min(bestStart, j);
                        break;
                    }
                }
            }

            // Store current starting position
            seen[key].push_back(i);

            // Calculate rolling hash for next window
            if (i + len < n) {
                h1 = (h1 - val(i) * power1 % MOD1 + MOD1) % MOD1;
                h1 = (h1 * BASE + val(i + len)) % MOD1;

                h2 = (h2 - val(i) * power2 % MOD2 + MOD2) % MOD2;
                h2 = (h2 * BASE + val(i + len)) % MOD2;
            }
        }

        return bestStart == n ? -1 : bestStart;
    };

    // Binary search on substring length
    int low = 1, high = n / 2;
    int bestLen = 0, bestStart = -1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        int start = check(mid);

        if (start != -1) {
            bestLen = mid;
            bestStart = start;
            low = mid + 1;
        }
        else {
            high = mid - 1;
        }
    }

    if (bestLen == 0)
        return "-1";

    return s.substr(bestStart, bestLen);
}
```

---

# 1062. Longest Repeating Substring

## Problem
Given a string `S`, find the maximum length of a substring that appears at least twice in the string.
Return `0` if no repeating substring exists. Overlapping occurrences are allowed.

## ExampleA
Input: `S = "abbaba"`  
Output: `2`  
explaination: The longest repeating substrings are `"ab"` and `"ba"`, each appearing twice.

## Constraints
- `1 <= S.length <= 1500`
- `S` consists of lowercase English letters.

## Approach
Use **Dynamic Programming** to find the longest common prefix between every pair of suffixes starting at different positions.
Let `dp[j]` represent the common prefix length of suffixes starting at `i` and `j`.
If `s[i] == s[j]`, update `dp[j] = 1 + dp[j + 1]`; otherwise, set it to `0`.
Process `i` in decreasing order and `j` in increasing order so that `dp[j + 1]` retains the previous row's value.
Track the maximum length across all pairs. This also handles overlapping occurrences.

**Time:** O(n²) | **Space:** O(n)

## Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int longestRepeatingSubstring(string s) {
        int n = s.size();
        vector<int> dp(n + 1, 0);
        int ans = 0;

        for (int i = n - 1; i >= 0; i--) {
            for (int j = i + 1; j < n; j++) {
                if (s[i] == s[j]) {
                    dp[j] = 1 + dp[j + 1];
                    ans = max(ans, dp[j]);
                } else {
                    dp[j] = 0;
                }
            }
        }

        return ans;
    }
};
```

---
# Shortest Palindrome

## Problem
Given a string `s`, add characters only to its beginning to make it a palindrome.
Return the shortest palindrome that can be formed.

## ExampleA
Input: `s = "aacecaaa"`  
Output: `"aaacecaaa"`  
explaination: Adding `"a"` to the beginning produces the shortest palindrome.

## Constraints
- `0 <= s.length <= 5 * 10^4`
- `s` consists of lowercase English letters.

## Approach
Use the **KMP (Knuth-Morris-Pratt) algorithm** to find the longest palindromic prefix of `s`.
Construct a string by concatenating `s`, a separator, and `reverse(s)`.
Compute the LPS (Longest Prefix Suffix) array for this combined string.
The last LPS value gives the length of the longest prefix of `s` that is also a palindrome.
Reverse the remaining suffix and prepend it to `s` to obtain the shortest palindrome.

**Time:** O(n) | **Space:** O(n)

## Code
```cpp
class Solution {
public:
    string shortestPalindrome(string s) {
        string rev = s;
        reverse(rev.begin(), rev.end());

        // Combine original string, separator, and reversed string.
        string str = s + "#" + rev;
        int n = str.size();

        // Build the LPS array.
        vector<int> lps(n, 0);

        for (int i = 1; i < n; i++) {
            int j = lps[i - 1];

            while (j > 0 && str[i] != str[j]) {
                j = lps[j - 1];
            }

            if (str[i] == str[j]) {
                j++;
            }

            lps[i] = j;
        }

        // Longest palindromic prefix length.
        int len = lps[n - 1];

        // Add the reversed non-palindromic suffix to the beginning.
        return rev.substr(0, s.size() - len) + s;
    }
};
```

---

# Lexicographically Smallest Equivalent String

## Problem
Given two strings `s1` and `s2` of the same length, `s1[i]` and `s2[i]` are equivalent characters, where equivalence follows reflexivity, symmetry, and transitivity. Using this equivalence information, return the lexicographically smallest equivalent string of `baseStr`.

## ExampleA
Input: s1 = "parker", s2 = "morris", baseStr = "parser"
Output: "makkek"
explaination: Based on the equivalence groups [m,p], [a,o], [k,r,s], and [e,i], replacing each character in "parser" with the smallest character in its group yields "makkek".

## Constraints
- `1 <= s1.length, s2.length, baseStr.length <= 1000`
- `s1.length == s2.length`
- `s1`, `s2`, and `baseStr` consist of lowercase English letters.

## Approach
Character equivalence forms connected components, which can be efficiently managed using the **Disjoint Set Union (Union-Find)** data structure over the 26 lowercase English letters. For each pair `(s1[i], s2[i])`, we union their respective sets by always attaching the larger character's root to the smaller character's root. This guarantees that the representative (root) of any connected component is always its lexicographically smallest character. Finally, we transform `baseStr` by replacing each character with the root of its equivalence group using path compression.

**Time:** O((N + M) * α(26)) ≈ O(N + M) | **Space:** O(1) *(where N is the length of `s1`, M is the length of `baseStr`, and we use a fixed 26-element array)*

## Code
```cpp
class Solution {
    int parent[26];

    // Find the root of the component with path compression
    int find(int x) {
        if (parent[x] == x) return x;
        return parent[x] = find(parent[x]);
    }

    // Union two components, always keeping the smaller character as the root
    void unite(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);
        if (rootX != rootY) {
            if (rootX < rootY) {
                parent[rootY] = rootX;
            } else {
                parent[rootX] = rootY;
            }
        }
    }

public:
    string smallestEquivalentString(string s1, string s2, string baseStr) {
        // Initially, each character is its own representative
        iota(begin(parent), end(parent), 0);

        // Merge equivalence classes for corresponding characters in s1 and s2
        for (int i = 0; i < s1.length(); ++i) {
            unite(s1[i] - 'a', s2[i] - 'a');
        }

        // Replace each character in baseStr with its smallest equivalent representative
        for (char& c : baseStr) {
            c = 'a' + find(c - 'a');
        }

        return baseStr;
    }
};
```

---

# 128. Longest Consecutive Sequence

## Problem
Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence. You must write an algorithm that runs in `O(n)` time.

## ExampleA
Input: nums = [100,4,200,1,3,2]
Output: 4
explaination: The longest consecutive elements sequence is [1, 2, 3, 4]. Therefore its length is 4.

## Constraints
- `0 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

## Approach
Insert all elements into an **Unordered Hash Set** to eliminate duplicates and enable $O(1)$ average-time lookups. Iterate through each unique number `num` in the set and check if `num - 1` exists in the set. If `num - 1` is absent, `num` must be the starting element of a new consecutive sequence; only then do we count upwards (`num + 1`, `num + 2`, ...) until the sequence breaks. Skipping numbers that have a predecessor ensures each element is visited at most twice across the entire execution, achieving strict $O(N)$ linear time.

**Time:** O(N) | **Space:** O(N)

## Code
```cpp
class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        // Store unique elements for O(1) average lookup
        unordered_set<int> numSet(nums.begin(), nums.end());
        int longest = 0;

        for (int num : numSet) {
            // Only start counting if 'num' is the beginning of a sequence
            if (numSet.find(num - 1) == numSet.end()) {
                int currentNum = num;
                int currentStreak = 1;

                // Count consecutive numbers following 'num'
                while (numSet.find(currentNum + 1) != numSet.end()) {
                    currentNum++;
                    currentStreak++;
                }

                longest = max(longest, currentStreak);
            }
        }

        return longest;
    }
};
```

## DSU Approach
We can treat each unique number as a node in a graph and use **Disjoint Set Union (Union-Find)** with a **Hash Map** to group consecutive numbers into connected components. First, map each unique number to a contiguous index `[0, U - 1]` in an `unordered_map` to avoid duplicate work and handle large/negative values cleanly. Then, iterate through each unique number `val`: if `val + 1` exists in the map, union their respective indices and update the component size. Using path compression and union by size ensures nearly $O(1)$ amortized time per operation, and the size of the largest connected component gives the answer.

**Time:** O(N * α(N)) ≈ O(N) | **Space:** O(N)

## Code
```cpp
class DSU {
    vector<int> parent;
    vector<int> sz;
    int maxSz;

public:
    DSU(int n) : parent(n), sz(n, 1), maxSz(n > 0 ? 1 : 0) {
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int i) {
        if (parent[i] == i) return i;
        return parent[i] = find(parent[i]); // Path compression
    }

    void unite(int i, int j) {
        int rootI = find(i);
        int rootJ = find(j);
        if (rootI != rootJ) {
            // Union by size
            if (sz[rootI] < sz[rootJ]) swap(rootI, rootJ);
            parent[rootJ] = rootI;
            sz[rootI] += sz[rootJ];
            maxSz = max(maxSz, sz[rootI]);
        }
    }

    int getMaxSize() const {
        return maxSz;
    }
};

class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        if (nums.empty()) return 0;

        // Map each unique number to a 0-based DSU node index
        unordered_map<int, int> valToIndex;
        int id = 0;
        for (int num : nums) {
            if (valToIndex.find(num) == valToIndex.end()) {
                valToIndex[num] = id++;
            }
        }

        DSU dsu(id);

        // Union each unique number with (num + 1) if it exists
        for (const auto& [num, idx] : valToIndex) {
            // Check num < INT_MAX to prevent signed integer overflow
            if (num < 2147483647 && valToIndex.find(num + 1) != valToIndex.end()) {
                dsu.unite(idx, valToIndex[num + 1]);
            }
        }

        return dsu.getMaxSize();
    }
};
```

---

# Process Restricted Friend Requests

## Problem
Given `n` people, a 2D array `restrictions` where `[x, y]` means person `x` and person `y` cannot become friends directly or indirectly, and a 2D array `requests`, process each request `[u, v]` in sequential order. A friend request succeeds if merging the friend groups of `u` and `v` does not place any restricted pair in the same connected component; return a boolean array indicating whether each request is successful.

## ExampleA
Input: n = 3, restrictions = [[0,1]], requests = [[0,2],[2,1]]
Output: [true,false]
explaination: Request 0 merges 0 and 2 into group {0, 2}. Request 1 fails because merging 2 and 1 would form group {0, 1, 2}, violating the restriction between 0 and 1.

## Constraints
- `2 <= n <= 1000`
- `0 <= restrictions.length <= 1000`
- `1 <= requests.length <= 1000`

## Approach
Model the friend groups as connected components using **Disjoint Set Union (Union-Find)**. For each request `[u, v]`, find the component roots `rootU` and `rootV`. If they already share the same root, the request is trivially valid. Otherwise, before uniting them, iterate through all pairs `[x, y]` in `restrictions` and find their roots `rootX` and `rootY`; if `{rootX, rootY}` matches `{rootU, rootV}`, uniting `u` and `v` would place `x` and `y` in the same component, so the request must be rejected. If no restriction is violated, unite `rootU` and `rootV` and mark the request as `true`.

**Time:** O(N + Q * R * α(N)) | **Space:** O(N) *(where N is the number of people, Q is `requests.length`, and R is `restrictions.length`, excluding the output array)*

## Code
```cpp
class DSU {
    vector<int> parent;
    vector<int> sz;

public:
    DSU(int n) : parent(n), sz(n, 1) {
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int x) {
        if (parent[x] == x) return x;
        return parent[x] = find(parent[x]); // Path compression
    }

    void unite(int rootX, int rootY) {
        if (rootX != rootY) {
            if (sz[rootX] < sz[rootY]) swap(rootX, rootY); // Union by size
            parent[rootY] = rootX;
            sz[rootX] += sz[rootY];
        }
    }
};

class Solution {
public:
    vector<bool> friendRequests(int n, vector<vector<int>>& restrictions, vector<vector<int>>& requests) {
        DSU dsu(n);
        vector<bool> ans;
        ans.reserve(requests.size());

        for (const auto& req : requests) {
            int rootU = dsu.find(req[0]);
            int rootV = dsu.find(req[1]);

            // Already in the same friend group
            if (rootU == rootV) {
                ans.push_back(true);
                continue;
            }

            bool valid = true;
            // Verify that merging rootU and rootV doesn't violate any restriction
            for (const auto& res : restrictions) {
                int rootX = dsu.find(res[0]);
                int rootY = dsu.find(res[1]);

                if ((rootX == rootU && rootY == rootV) || (rootX == rootV && rootY == rootU)) {
                    valid = false;
                    break;
                }
            }

            if (valid) {
                dsu.unite(rootU, rootV);
            }
            ans.push_back(valid);
        }

        return ans;
    }
};
```

---

# Find All People With Secret

## Problem
You are given `n` people and a list of meetings, where `meetings[i] = [xi, yi, timei]` indicates that people `xi` and `yi` meet at `timei`.
Person `0` initially knows a secret and shares it with `firstPerson`. Whenever a meeting occurs, anyone who knows the secret can share it with others meeting at the same time. Return all people who know the secret after all meetings.

## ExampleA
Input: n = 6, meetings = [[1,2,5],[2,3,8],[1,5,10]], firstPerson = 1

Output: [0,1,2,3,5]

explaination: 
Initially, persons 0 and 1 know the secret. At time 5, person 1 shares it with person 2. At time 8, person 2 shares it with person 3. At time 10, person 1 shares it with person 5. Hence, [0,1,2,3,5] know the secret.

## Constraints
- 2 <= n <= 10^5
- 1 <= meetings.length <= 10^5

## Approach
- Initialize DSU with persons 0 and `firstPerson` connected, representing initial secret sharing.
- Sort meetings by their timestamps and process all meetings having the same timestamp together.
- Union all participants of meetings occurring at that timestamp.
- After processing the group, check each participant's component: if it is not connected to person 0, disconnect it by resetting its parent to itself.
- This ensures secret sharing propagates through all simultaneous meetings while preventing connections between different timestamps from incorrectly spreading the secret.

**Time:** O(M log M + M α(N)) | **Space:** O(N + M)

## Code
```cpp
class Solution {
public:
    vector<int> parent, sz;

    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    void unite(int a, int b) {
        a = find(a);
        b = find(b);

        if (a == b) return;

        if (sz[a] < sz[b])
            swap(a, b);

        parent[b] = a;
        sz[a] += sz[b];
    }

    vector<int> findAllPeople(int n, vector<vector<int>>& meetings,
                              int firstPerson) {
        parent.resize(n);
        sz.assign(n, 1);
        iota(parent.begin(), parent.end(), 0);

        unite(0, firstPerson);

        sort(meetings.begin(), meetings.end(),
             [](const vector<int>& a, const vector<int>& b) {
                 return a[2] < b[2];
             });

        int m = meetings.size();

        for (int i = 0; i < m;) {
            int j = i;
            vector<int> people;

            // Process all meetings at the same timestamp.
            while (j < m && meetings[j][2] == meetings[i][2]) {
                int u = meetings[j][0];
                int v = meetings[j][1];

                unite(u, v);

                people.push_back(u);
                people.push_back(v);

                j++;
            }

            // Reset components that do not contain person 0.
            for (int p : people) {
                if (find(p) != find(0)) {
                    parent[p] = p; // Reset ⭐
                    sz[p] = 1;
                }
            }

            i = j;
        }

        vector<int> ans;

        for (int i = 0; i < n; i++) {
            if (find(i) == find(0))
                ans.push_back(i);
        }

        return ans;
    }
};
```

---

# 952. Largest Component Size by Common Factor

## Problem
Given an array of unique positive integers, consider each number as a graph node.
Two nodes are connected if their corresponding numbers share a common factor greater than 1.
Return the size of the largest connected component.

## ExampleA
Input: nums = [4,6,15,35]
![[Pasted image 20261105112639.png]]
Output: 4

explaination: 
4 and 6 share factor 2, 6 and 15 share factor 3, and 15 and 35 share factor 5. Therefore, all four numbers belong to the same connected component.

## Constraints
- 1 <= nums.length <= 2 * 10^4
- 1 <= nums[i] <= 10^5
- All values in nums are unique.

## Approach
- Use DSU with indices representing number values from 0 to max(nums).
- Two numbers share a common factor greater than 1 if and only if they share at least one prime factor.
- Factorize each number using trial division and union the number with each of its distinct prime factors.
- Numbers sharing a prime factor automatically belong to the same DSU component.
- Finally, count the original array elements belonging to each component and return the maximum frequency.

**Time:** O(M + N√M + Nα(M)) | **Space:** O(M)

Here, N = nums.size() and M = max(nums).

## Code
```cpp
class Solution {
    vector<int> parent, sz;

    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);

        return parent[x];
    }

    void unite(int a, int b) {
        a = find(a);
        b = find(b);

        if (a == b) return;

        if (sz[a] < sz[b])
            swap(a, b);

        parent[b] = a;
        sz[a] += sz[b];
    }

public:
    int largestComponentSize(vector<int>& nums) {
        int mx = *max_element(nums.begin(), nums.end());

        parent.resize(mx + 1);
        sz.assign(mx + 1, 1);

        iota(parent.begin(), parent.end(), 0);

        // Connect each number with its distinct prime factors.
        for (int x : nums) {
            int num = x;

            for (int p = 2; p * p <= num; p++) {
                if (num % p == 0) {
                    unite(x, p);

                    // Remove all occurrences of this factor.
                    while (num % p == 0)
                        num /= p;
                }
            }

            // Remaining factor, if greater than 1, is prime.
            if (num > 1)
                unite(x, num);
        }

        // Count only original array elements.
        unordered_map<int, int> freq;
        int ans = 1;

        for (int x : nums) {
            int root = find(x);
            ans = max(ans, ++freq[root]);
        }

        return ans;
    }
};
```

---

# Remove Max Number of Edges to Keep Graph Fully Traversable

## Problem
You are given an undirected graph with `n` nodes and three types of edges:
- Type 1: Alice only.
- Type 2: Bob only.
- Type 3: Both Alice and Bob.

Remove the maximum number of edges while ensuring both Alice and Bob can independently traverse the entire graph. Return `-1` if it is impossible.

## ExampleA
Input: n = 4, edges = [[3,1,2],[3,2,3],[1,1,3],[1,2,4],[1,1,2],[2,3,4]]
![[Pasted image 20261105115304.png]]
Output: 2

explaination: 
The two type-3 edges connect nodes 1-2 and 2-3 for both Alice and Bob. Alice can use the type-1 edge [1,2,4], while Bob can use the type-2 edge [2,3,4]. The remaining two type-1 edges are redundant and can be removed.

## Constraints
- 1 <= n <= 10^5
- 1 <= edges.length <= 10^5
- edges[i].length == 3

## Approach
- Maintain two separate DSUs, one for Alice and one for Bob.
- Process type-3 edges first because both can use them. Union their endpoints in both DSUs.
- Count a type-3 edge as useful if it connects components in at least one DSU; otherwise, it is removable.
- Process type-1 edges for Alice and type-2 edges for Bob, counting only successful unions.
- If either DSU has more than one component, return -1; otherwise, return total edges minus useful edges.

**Time:** O(E α(N)) | **Space:** O(N)

## Code
```cpp
class DSU {
    vector<int> parent, sz;
    int components;

public:
    DSU(int n) {
        parent.resize(n + 1);
        sz.assign(n + 1, 1);
        iota(parent.begin(), parent.end(), 0);
        components = n;
    }

    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);

        return parent[x];
    }

    bool unite(int a, int b) {
        a = find(a);
        b = find(b);

        if (a == b) return false;

        if (sz[a] < sz[b])
            swap(a, b);

        parent[b] = a;
        sz[a] += sz[b];
        components--;

        return true;
    }

    bool isConnected() {
        return components == 1;
    }
};

class Solution {
public:
    int maxNumEdgesToRemove(int n, vector<vector<int>>& edges) {
        DSU alice(n), bob(n);

        int used = 0;

        // Process shared edges first.
        for (auto& e : edges) {
            int type = e[0];
            int u = e[1];
            int v = e[2];

            if (type == 3) {
                bool a = alice.unite(u, v);
                bool b = bob.unite(u, v);

                if (a || b)
                    used++;
            }
        }

        // Process Alice-only and Bob-only edges.
        for (auto& e : edges) {
            int type = e[0];
            int u = e[1];
            int v = e[2];

            if (type == 1) {
                if (alice.unite(u, v))
                    used++;
            }
            else if (type == 2) {
                if (bob.unite(u, v))
                    used++;
            }
        }

        // Both graphs must be fully connected.
        if (!alice.isConnected() || !bob.isConnected())
            return -1;

        return edges.size() - used;
    }
};
```

---
# Graph Connectivity With Threshold

## Problem
You are given `n` cities labeled from `1` to `n` and an integer `threshold`.
Two cities are directly connected if they share a common divisor strictly greater than `threshold`.
For each query `[a, b]`, determine whether the two cities are connected directly or indirectly.

## ExampleA
Input: n = 6, threshold = 2, queries = [[1,4],[2,5],[3,6]]
![[Pasted image 20261105115420.png]]
Output: [false,false,true]

explaination: 
Only divisor 3 is greater than the threshold and divides multiple cities (3 and 6). Therefore, cities 3 and 6 are connected, while the other queried pairs are disconnected.

## Constraints
- 2 <= n <= 10^4
- 0 <= threshold <= n
- 1 <= queries.length <= 10^5

## Approach
- Use DSU to maintain connected components of cities.
- Iterate over every possible divisor `d` from `threshold + 1` to `n`.
- Connect all multiples of `d` using DSU, since they share a common divisor greater than the threshold.
- After preprocessing, two cities are connected if their DSU representatives are equal.
- Answer each query using `find(a) == find(b)`.

**Time:** O(n log n + q α(n)) | **Space:** O(n)

## Code
```cpp
class DSU {
    vector<int> parent, sz;

public:
    DSU(int n) {
        parent.resize(n + 1);
        sz.assign(n + 1, 1);
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);

        return parent[x];
    }

    void unite(int a, int b) {
        a = find(a);
        b = find(b);

        if (a == b) return;

        if (sz[a] < sz[b])
            swap(a, b);

        parent[b] = a;
        sz[a] += sz[b];
    }

    bool connected(int a, int b) {
        return find(a) == find(b);
    }
};

class Solution {
public:
    vector<bool> areConnected(int n, int threshold,
                              vector<vector<int>>& queries) {
        DSU dsu(n);

        // Connect all multiples of every valid divisor.
        for (int d = threshold + 1; d <= n; d++) {
            for (int j = 2 * d; j <= n; j += d) {
                dsu.unite(d, j);
            }
        }

        vector<bool> ans;

        // Answer connectivity queries.
        for (auto& q : queries) {
            ans.push_back(dsu.connected(q[0], q[1]));
        }

        return ans;
    }
};
```

---

#  Process Restricted Friend Requests

## Problem
Given `n` people, a 2D array `restrictions` where `[x, y]` means person `x` and person `y` cannot become friends directly or indirectly, and a 2D array `requests`, process each request `[u, v]` in sequential order. A friend request succeeds if merging the friend groups of `u` and `v` does not place any restricted pair in the same connected component; return a boolean array indicating whether each request is successful.

## ExampleA
Input: n = 3, restrictions = [[0,1]], requests = [[0,2],[2,1]]
Output: [true,false]
explaination: Request 0 merges 0 and 2 into group {0, 2}. Request 1 fails because merging 2 and 1 would form group {0, 1, 2}, violating the restriction between 0 and 1.

## Constraints
- `2 <= n <= 1000`
- `0 <= restrictions.length <= 1000`
- `1 <= requests.length <= 1000`
- `restrictions[i].length == 2`
- `requests[j].length == 2`

## Approach
Model the friend groups as connected components using **Disjoint Set Union (Union-Find)**. For each request `[u, v]`, find the component roots `rootU` and `rootV`. If they already share the same root, the request is trivially valid. Otherwise, before uniting them, iterate through all pairs `[x, y]` in `restrictions` and find their roots `rootX` and `rootY`; if `{rootX, rootY}` matches `{rootU, rootV}`, uniting `u` and `v` would place `x` and `y` in the same component, so the request must be rejected. If no restriction is violated, unite `rootU` and `rootV` and mark the request as `true`.

**Time:** O(N + Q * R * α(N)) | **Space:** O(N) *(where N is the number of people, Q is `requests.length`, and R is `restrictions.length`, excluding the output array)*

## Code
```cpp
class DSU {
    vector<int> parent;
    vector<int> sz;

public:
    DSU(int n) : parent(n), sz(n, 1) {
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int x) {
        if (parent[x] == x) return x;
        return parent[x] = find(parent[x]); // Path compression
    }

    void unite(int rootX, int rootY) {
        if (rootX != rootY) {
            if (sz[rootX] < sz[rootY]) swap(rootX, rootY); // Union by size
            parent[rootY] = rootX;
            sz[rootX] += sz[rootY];
        }
    }
};

class Solution {
public:
    vector<bool> friendRequests(int n, vector<vector<int>>& restrictions, vector<vector<int>>& requests) {
        DSU dsu(n);
        vector<bool> ans;
        ans.reserve(requests.size());

        for (const auto& req : requests) {
            int rootU = dsu.find(req[0]);
            int rootV = dsu.find(req[1]);

            // Already in the same friend group
            if (rootU == rootV) {
                ans.push_back(true);
                continue;
            }

            bool valid = true;
            // Verify that merging rootU and rootV doesn't violate any restriction
            for (const auto& res : restrictions) {
                int rootX = dsu.find(res[0]);
                int rootY = dsu.find(res[1]);

                if ((rootX == rootU && rootY == rootV) || (rootX == rootV && rootY == rootU)) {
                    valid = false;
                    break;
                }
            }

            if (valid) {
                dsu.unite(rootU, rootV);
            }
            ans.push_back(valid);
        }

        return ans;
    }
};
```

---
# 924. Minimize Malware Spread

## Problem

You are given an undirected graph represented by an adjacency matrix `graph` and an array `initial` containing initially infected nodes.

Removing an initially infected node prevents it from spreading malware. Return the node whose removal minimizes the total number of infected nodes. If multiple answers exist, return the smallest index.

## Example

Input: graph = [[1,1,0],[1,1,0],[0,0,1]], initial = [0,1]

Output: 0

explaination: Nodes 0 and 1 form one connected component of size 2, containing both infected nodes. Removing either one still allows the other to infect the component. Both choices save 0 nodes, so return the smaller index, 0.

**Time:** O(N² α(N)) | **Space:** O(N)

## Code
```cpp
class DSU {
    vector<int> parent, sz;

public:
    DSU(int n) {
        parent.resize(n);
        sz.assign(n, 1);
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);

        return parent[x];
    }

    void unite(int a, int b) {
        a = find(a);
        b = find(b);

        if (a == b) return;

        if (sz[a] < sz[b])
            swap(a, b);

        parent[b] = a;
        sz[a] += sz[b];
    }

    int getSize(int x) {
        return sz[find(x)];
    }
};

class Solution {
public:
    int minMalwareSpread(vector<vector<int>>& graph,
                         vector<int>& initial) {
        int n = graph.size();
        DSU dsu(n);

        // Build connected components.
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (graph[i][j] == 1)
                    dsu.unite(i, j);
            }
        }

        // Count infected nodes in each component.
        vector<int> malwareCount(n, 0);

        for (int node : initial) {
            malwareCount[dsu.find(node)]++;
        }

        // Sort to ensure the smallest index wins ties.
        sort(initial.begin(), initial.end());

        int ans = initial[0];
        int maxSaved = 0;

        for (int node : initial) {
            int root = dsu.find(node);

            // Removing this node saves its component
            // only if it is the sole infected node.
            if (malwareCount[root] == 1) {
                int saved = dsu.getSize(root);

                if (saved > maxSaved) {
                    maxSaved = saved;
                    ans = node;
                }
            }
        }

        return ans;
    }
}; 
````

---

#  Bricks Falling When Hit

## Problem
Given an `m x n` grid of bricks where stable bricks must connect to the top row either directly or via adjacent stable bricks, find how many bricks fall after each hit in a sequence of erasures. Bricks that lose connection to the top immediately fall and disappear.

## ExampleA
Input: grid = [[1,0,0,0],[1,1,1,0]], hits = [[1,0]]
Output: [2]
explaination: Erasing the brick at (1,0) leaves bricks at (1,1) and (1,2) disconnected from the top row without any stable path, causing both to fall.

## Constraints
- m == grid.length
- n == grid[i].length
- 1 <= m, n <= 200

## Approach
Reversing the process turns destructive component splits into constructive additions via Disjoint Set Union (DSU). First, apply all hits to the grid and unite the remaining stable bricks with each other and a virtual roof node (index 0). Then, iterate through `hits` backwards, restoring the removed brick and uniting it with adjacent present bricks and the roof if on the top row. The number of dropped bricks for that hit equals the increase in the roof component's size minus one (excluding the hit brick itself).

**Time:** O((m * n + k) * α(m * n)) | **Space:** O(m * n)

## Code
```cpp
class DSU {
public:
    vector<int> parent;
    vector<int> sz;

    DSU(int n) {
        parent.resize(n);
        iota(parent.begin(), parent.end(), 0);
        sz.assign(n, 1);
    }

    int find(int i) {
        if (parent[i] == i)
            return i;
        return parent[i] = find(parent[i]);
    }

    void unite(int i, int j) {
        int root_i = find(i);
        int root_j = find(j);
        if (root_i != root_j) {
            // Keep root node 0 (virtual roof) as the set representative
            if (root_j == 0) swap(root_i, root_j);
            parent[root_j] = root_i;
            sz[root_i] += sz[root_j];
        }
    }

    int getRoofSize() {
        return sz[find(0)];
    }
};

class Solution {
public:
    vector<int> hitBricks(vector<vector<int>>& grid, vector<vector<int>>& hits) {
        int m = grid.size();
        int n = grid[0].size();
        int k = hits.size();

        // Mark bricks to be erased: 1 -> 2 (hit brick), 0 stays 0 (empty)
        for (const auto& hit : hits) {
            int r = hit[0], c = hit[1];
            if (grid[r][c] == 1) {
                grid[r][c] = 2;
            }
        }

        DSU dsu(m * n + 1); // 0 is the virtual roof
        auto getIndex = [&](int r, int c) { return r * n + c + 1; };

        // Connect remaining intact bricks (value == 1)
        for (int r = 0; r < m; ++r) {
            for (int c = 0; c < n; ++c) {
                if (grid[r][c] == 1) {
                    int u = getIndex(r, c);
                    if (r == 0) dsu.unite(0, u);
                    if (r > 0 && grid[r - 1][c] == 1) dsu.unite(u, getIndex(r - 1, c));
                    if (c > 0 && grid[r][c - 1] == 1) dsu.unite(u, getIndex(r, c - 1));
                }
            }
        }

        vector<int> result(k, 0);
        const int dr[] = {-1, 1, 0, 0};
        const int dc[] = {0, 0, -1, 1};

        // Process erasures in reverse order
        for (int i = k - 1; i >= 0; --i) {
            int r = hits[i][0], c = hits[i][1];
            if (grid[r][c] == 0) continue; // Hit an empty spot

            int prevRoof = dsu.getRoofSize();
            int u = getIndex(r, c);

            // Connect restored brick to the top or active neighbors
            if (r == 0) dsu.unite(0, u);
            for (int d = 0; d < 4; ++d) {
                int nr = r + dr[d], nc = c + dc[d];
                if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                    dsu.unite(u, getIndex(nr, nc));
                }
            }

            grid[r][c] = 1; // Mark brick as restored

            // Count newly supported bricks if the restored brick attaches to roof
            if (dsu.find(u) == dsu.find(0)) {
                result[i] = max(0, dsu.getRoofSize() - prevRoof - 1);
            }
        }

        return result;
    }
};
```

---

# Minimum Weighted Subgraph With the Required Paths

## Problem
Given a directed, weighted graph with $n$ nodes and three distinct vertices $src1$, $src2$, and $dest$, find the minimum total weight of a subgraph containing directed paths from both $src1$ and $src2$ to $dest$. Return $-1$ if no such subgraph exists.

## Example
Input: n = 6, edges = [[0,2,2],[0,5,6],[1,0,3],[1,4,5],[2,1,1],[2,3,3],[2,3,4],[3,4,2],[4,5,1]], src1 = 0, src2 = 1, dest = 5
![[Pasted image 20261106101006.png]]
Output: 9
explaination: The optimal subgraph uses edges (0->2), (1->2), (2->3), (3->4), and (4->5). The total weight is 2 + 1 + 3 + 2 + 1 = 9.

## Constraints
- $3 \le n \le 10^5$
- $0 \le \text{edges.length} \le 10^5$
- $0 \le src1, src2, dest \le n - 1$ ($src1$, $src2$, and $dest$ are pairwise distinct)

## Approach
Any valid subgraph merges the paths from $src1$ and $src2$ at some intermediate meeting node $x$ (which can be $src1$, $src2$, or $dest$), sharing the path from $x$ to $dest$. The total minimum weight is $\min_{0 \le x < n} (\text{dist}(src1, x) + \text{dist}(src2, x) + \text{dist}(x, dest))$. We run Dijkstra's algorithm three times: from $src1$ and $src2$ on the original graph, and from $dest$ on the reversed graph to compute all $\text{dist}(x, dest)$ simultaneously. Finally, iterate through all nodes $x$ to find the minimal sum of the three distances.
![[Pasted image 20261106100935.png|436]]

**Time:** O((V + E) \log V) | **Space:** O(V + E)

## Code
```cpp

class Solution {
private:
    // Standard Dijkstra returning shortest paths from a source to all nodes
    vector<long long> dijkstra(int n, int src, const vector<vector<pair<int, int>>>& adj) {
        vector<long long> dist(n, -1);
        priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<pair<long long, int>>> pq;
        
        dist[src] = 0;
        pq.push({0, src});
        
        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();
            
            if (d > dist[u]) continue;
            
            for (const auto& [v, w] : adj[u]) {
                if (dist[v] == -1 || d + w < dist[v]) {
                    dist[v] = d + w;
                    pq.push({dist[v], v});
                }
            }
        }
        return dist;
    }

public:
    long long minimumWeight(int n, vector<vector<int>>& edges, int src1, int src2, int dest) {
        vector<vector<pair<int, int>>> adj(n), revAdj(n);
        
        // Build forward and reverse graphs
        for (const auto& edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            adj[u].push_back({v, w});
            revAdj[v].push_back({u, w});
        }
        
        // d1[x]: dist(src1 -> x), d2[x]: dist(src2 -> x), d3[x]: dist(x -> dest)
        vector<long long> d1 = dijkstra(n, src1, adj);
        vector<long long> d2 = dijkstra(n, src2, adj);
        vector<long long> d3 = dijkstra(n, dest, revAdj);
        
        long long minTotalWeight = -1;
        
        // Find optimal meeting vertex x
        for (int i = 0; i < n; ++i) {
            if (d1[i] != -1 && d2[i] != -1 && d3[i] != -1) {
                long long current = d1[i] + d2[i] + d3[i];
                if (minTotalWeight == -1 || current < minTotalWeight) {
                    minTotalWeight = current;
                }
            }
        }
        
        return minTotalWeight;
    }
};
```

---

# Minimum Cost to Make at Least One Valid Path in a Grid


## Problem
Given an `m x n` grid where each cell contains a direction sign (1: right, 2: left, 3: down, 4: up), find the minimum cost to create a valid path from `(0, 0)` to `(m - 1, n - 1)`. Moving in the direction of the sign costs 0, while modifying any cell's sign to point in a different direction costs 1.


## ExampleA
Input: grid = [[1,1,1,1],[2,2,2,2],[1,1,1,1],[2,2,2,2]]
Output: 3
![[Pasted image 20261106113028.png|243]]
explaination: Follow (0, 0) to (0, 3) at cost 0, change direction to down (cost 1) to reach (1, 3), follow left to (1, 0) at cost 0, change direction to down (cost 1) to reach (2, 0), follow right to (2, 3) at cost 0, and change to down (cost 1) to reach (3, 3). Total cost is 3.

## Constraints
- m == grid.length
- n == grid[i].length
- 1 <= m, n <= 100
- 1 <= grid[i][j] <= 4

## Approach
Model the grid as a directed graph where moving along the existing sign has an edge weight of 0 and moving to any other adjacent cell has an edge weight of 1. Because all edge weights are strictly 0 or 1, we solve the single-source shortest path using 0-1 BFS via a double-ended queue (`std::deque`). Transitions with weight 0 are pushed to the front of the deque to be processed immediately, while weight 1 transitions are pushed to the back. This preserves monotonic distance ordering and achieves optimal linear time without priority queue overhead.

main advantage of dq based is time complexity it saves the log factor

**Time:** O(m * n) | **Space:** O(m * n)

## Code
```cpp
class Solution {
public:
    int minCost(vector<vector<int>>& grid) {
        int m = grid.size();
        int n = grid[0].size();

        // Direction deltas mapped to sign values: 1: Right, 2: Left, 3: Down, 4: Up
        const int dr[4] = {0, 0, 1, -1};
        const int dc[4] = {1, -1, 0, 0};

        vector<vector<int>> dist(m, vector<int>(n, 1e9));
        deque<pair<int, int>> dq;

        dist[0][0] = 0;
        dq.push_back({0, 0});

        while (!dq.empty()) {
            auto [r, c] = dq.front();
            dq.pop_front();

            // Destination reached with guaranteed minimal cost
            if (r == m - 1 && c == n - 1) {
                return dist[r][c];
            }

            for (int i = 0; i < 4; ++i) {
                int nr = r + dr[i];
                int nc = c + dc[i];

                if (nr >= 0 && nr < m && nc >= 0 && nc < n) {
                    // Sign index i + 1 matches grid direction => cost 0, otherwise 1
                    int weight = (grid[r][c] == i + 1) ? 0 : 1;

                    if (dist[r][c] + weight < dist[nr][nc]) {
                        dist[nr][nc] = dist[r][c] + weight;
                        // 0-weight edges go to the front, 1-weight edges to the back
                        if (weight == 0) {
                            dq.push_front({nr, nc});
                        } else {
                            dq.push_back({nr, nc});
                        }
                    }
                }
            }
        }

        return dist[m - 1][n - 1];
    }
};
```

Or DIJKSTRA Time = $O(m* n * \log (m * n))$

```cpp
class Solution {
public:
    int minCost(vector<vector<int>>& v) {
        int n = v.size();
        int m = v[0].size();
        
        vector<vector<int>> dist(n, vector<int>(m, 1e9));
        // min-heap storing {cost, {x, y}}
        priority_queue<pair<int, pair<int, int>>, 
                       vector<pair<int, pair<int, int>>>, 
                       greater<pair<int, pair<int, int>>>> pq;
        
        dist[0][0] = 0;
        pq.push({0, {0, 0}});
        
        int dx[] = {0, 0, 1, -1};
        int dy[] = {1, -1, 0, 0};

        while (!pq.empty()) {
            auto [w, cell] = pq.top();
            auto [x, y] = cell;
            pq.pop();

            if (w > dist[x][y]) continue;
            if (x == n - 1 && y == m - 1) return w;

            for (int i = 0; i < 4; i++) {
                int nx = x + dx[i];
                int ny = y + dy[i];

                if (nx >= 0 && ny >= 0 && nx < n && ny < m) {
                    int c = w + (v[x][y] - 1 == i ? 0 : 1);
                    // Only push if a strictly cheaper path is found
                    if (c < dist[nx][ny]) {
                        dist[nx][ny] = c;
                        pq.push({c, {nx, ny}});
                    }
                }
            }
        }
        return dist[n - 1][m - 1];
    }
};
```

---

# Minimum Height Trees


## Problem
Given an undirected tree of `n` nodes labeled `0` to `n - 1` and a list of `n - 1` edges, find all possible root nodes that minimize the tree's height. Return a list of all such root labels in any order.


## ExampleA
Input: n = 4, edges = [[1,0],[1,2],[1,3]]
Output: [1]
![[Pasted image 20261106174656.png]]
explaination: Rooting the tree at node 1 yields a minimum height of 1, whereas rooting at any other node results in a height of 2.

## Constraints
- 1 <= n <= 2 * 10^4
- edges.length == n - 1
## Approach
The problem is equivalent to finding the graph centroid(s); any tree has at most two centroids that minimize maximum distance to all nodes. Using a leaf-trimming strategy analogous to Kahn's algorithm, we iteratively remove all leaves (degree-1 nodes) layer by layer. Updating adjacent node degrees at each step exposes the next inner layer of leaves. The process stops when 1 or 2 nodes remain, which represent the optimal roots for Minimum Height Trees.

**Time:** O(n) | **Space:** O(n)

## Code
```cpp
class Solution {
public:
    vector<int> findMinHeightTrees(int n, vector<vector<int>>& edges) {
        // Base case: A single node tree has root 0
        if (n == 1) return {0};

        vector<vector<int>> adj(n);
        vector<int> degree(n, 0);

        // Build adjacency list and compute degree of each node
        for (const auto& edge : edges) {
            adj[edge[0]].push_back(edge[1]);
            adj[edge[1]].push_back(edge[0]);
            degree[edge[0]]++;
            degree[edge[1]]++;
        }

        // Initialize queue with all initial leaf nodes (degree == 1)
        queue<int> leaves;
        for (int i = 0; i < n; ++i) {
            if (degree[i] == 1) {
                leaves.push(i);
            }
        }

        // Trim leaves layer-by-layer until at most 2 centroid nodes remain
        int remainingNodes = n;
        while (remainingNodes > 2) {
            int leafCount = leaves.size();
            remainingNodes -= leafCount;

            for (int i = 0; i < leafCount; ++i) {
                int leaf = leaves.front();
                leaves.pop();

                for (int neighbor : adj[leaf]) {
                    if (--degree[neighbor] == 1) {
                        leaves.push(neighbor);
                    }
                }
            }
        }

        // The remaining nodes in the queue are the MHT roots
        vector<int> result;
        while (!leaves.empty()) {
            result.push_back(leaves.front());
            leaves.pop();
        }

        return result;
    }
};
```

---

# Longest Increasing Path in a Matrix

## Problem
Given an `m x n` integers matrix, return the length of the longest increasing path. You can move in four directions (up, down, left, right) to strictly greater adjacent cells, with no wrapping or diagonal movement.

## ExampleA
Input: matrix = [[9,9,4],[6,6,8],[2,1,1]]
Output: 4
![[Pasted image 20261106175314.png]]
explaination: The longest increasing path is [1, 2, 6, 9].

## Constraints
- 1 <= m, n <= 200
- 0 <= matrix[i][j] <= 2^31 - 1

## Approach
Model the matrix as a Directed Acyclic Graph (DAG) where a directed edge exists from cell $u$ to cell $v$ if $u$ is adjacent to $v$ and `matrix[u] < matrix[v]`. Compute the in-degree of every cell, then enqueue all cells with an in-degree of 0 (local minima). Using Kahn's algorithm, process the graph level-by-level in BFS order, decrementing neighbor in-degrees and queueing newly freed cells. The total number of BFS levels traversed represents the length of the longest increasing path.

**Time:** O(m * n) | **Space:** O(m * n)

## Code
```cpp
class Solution {
public:
    int longestIncreasingPath(vector<vector<int>>& matrix) {
        int m = matrix.size();
        int n = matrix[0].size();

        vector<vector<int>> indegree(m, vector<int>(n, 0));
        int dirs[4][2] = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};

        // Step 1: Calculate in-degree for every cell.
        // A directed edge u -> v exists if matrix[u] < matrix[v].
        for (int r = 0; r < m; ++r) {
            for (int c = 0; c < n; ++c) {
                for (auto& d : dirs) {
                    int nr = r + d[0];
                    int nc = c + d[1];
                    if (nr >= 0 && nr < m && nc >= 0 && nc < n && matrix[nr][nc] < matrix[r][c]) {
                        indegree[r][c]++;
                    }
                }
            }
        }

        // Step 2: Push all sources (in-degree == 0, i.e., local minima) into the queue.
        queue<pair<int, int>> q;
        for (int r = 0; r < m; ++r) {
            for (int c = 0; c < n; ++c) {
                if (indegree[r][c] == 0) {
                    q.push({r, c});
                }
            }
        }

        int pathLength = 0;

        // Step 3: Kahn's algorithm - traverse layer by layer.
        while (!q.empty()) {
            int levelSize = q.size();
            pathLength++;

            for (int i = 0; i < levelSize; ++i) {
                auto [r, c] = q.front();
                q.pop();

                for (auto& d : dirs) {
                    int nr = r + d[0];
                    int nc = c + d[1];
                    if (nr >= 0 && nr < m && nc >= 0 && nc < n && matrix[nr][nc] > matrix[r][c]) {
                        // Reduce in-degree of the outgoing neighbor.
                        if (--indegree[nr][nc] == 0) {
                            q.push({nr, nc});
                        }
                    }
                }
            }
        }

        return pathLength;
    }
};
```

---

## Network Recovery Pathways

## Problem
Given a Directed Acyclic Graph (DAG) of `n` nodes, weighted directed edges, and a boolean `online` array, find a valid path from node `0` to `n - 1` using only online nodes such that the total edge weight does not exceed `k`. Return the maximum possible path score (defined as the minimum edge weight along the path), or `-1` if no valid path exists.


## ExampleA
Input: edges = [[0,1,5],[1,3,10],[0,2,3],[2,3,4]], online = [true,true,true,true], k = 10
Output: 3
![[Pasted image 20261113130355.png|201]]
explaination: Path 0 -> 1 -> 3 has total cost 5 + 10 = 15 > k (invalid). Path 0 -> 2 -> 3 has total cost 3 + 4 = 7 <= k (valid), with minimum edge cost min(3, 4) = 3.

## Constraints
- `2 <= n <= 5 * 10^4`
- `0 <= k <= 5 * 10^13`
- `online[0]` and `online[n - 1]` are `true`, and the graph is a DAG.

## Approach
The problem asks us to maximize the minimum edge weight on a valid path, which exhibits monotonicity and allows **Binary Search on Answer** over the sorted unique edge weights. For a candidate minimum edge weight `mid`, we need to check if there is a path from `0` to `n - 1` using only online nodes and edges with `cost >= mid` whose total cost is at most `k`. Because the graph is a DAG, we can precompute the topological order once using Kahn's algorithm and find the minimum-cost path for each binary search check in linear `O(V + E)` time via Dynamic Programming, avoiding the extra logarithmic factor of Dijkstra's algorithm.

**Time:** O((V + E) log E) | **Space:** O(V + E)

## Code
```cpp
class Solution {
public:
    int findMaxPathScore(vector<vector<int>>& edges, vector<bool>& online, long long k) {
        int n = online.size();
        vector<vector<pair<int, int>>> adj(n);
        vector<int> indegree(n, 0);
        vector<int> weights;

        // Build adjacency list considering only online nodes
        for (const auto& e : edges) {
            int u = e[0], v = e[1], w = e[2];
            if (online[u] && online[v]) {
                adj[u].push_back({v, w});
                indegree[v]++;
                weights.push_back(w);
            }
        }

        // Precompute topological ordering of the DAG using Kahn's algorithm
        queue<int> q;
        for (int i = 0; i < n; ++i) {
            if (online[i] && indegree[i] == 0) {
                q.push(i);
            }
        }

        vector<int> topo;
        topo.reserve(n);
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            topo.push_back(u);
            for (const auto& [v, w] : adj[u]) {
                if (--indegree[v] == 0) {
                    q.push(v);
                }
            }
        }

        // Sort and deduplicate edge weights for binary search
        sort(weights.begin(), weights.end());
        weights.erase(unique(weights.begin(), weights.end()), weights.end());

        const long long INF = k + 1;
        auto canReach = [&](int minWeight) -> bool {
            vector<long long> dist(n, INF);
            dist[0] = 0;
            for (int u : topo) {
                if (dist[u] == INF) continue;
                for (const auto& [v, w] : adj[u]) {
                    if (w >= minWeight && dist[u] + w < dist[v]) {
                        dist[v] = dist[u] + w;
                    }
                }
            }
            return dist[n - 1] <= k;
        };

        // Binary search for the maximum valid minimum-edge weight
        int low = 0, high = (int)weights.size() - 1;
        int ans = -1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (canReach(weights[mid])) {
                ans = weights[mid];
                low = mid + 1; // Try to find a larger bottleneck weight
            } else {
                high = mid - 1;
            }
        }

        return ans;
    }
};
```

---

![[Pasted image 20261111152631.png]]

---
# Tries

# Implement Trie (Prefix Tree)

## Problem
Design and implement a **Trie** (pronounced as "try") or **prefix tree** data structure to efficiently store and retrieve keys in a dataset of strings consisting of lowercase English letters (`a-z`).

Implement the `Trie` class:
- `Trie()` Initializes the trie object.
- `void insert(String word)` Inserts the string `word` into the trie.
- `boolean search(String word)` Returns `true` if the string `word` is in the trie (i.e., was inserted before), and `false` otherwise.
- `boolean startsWith(String prefix)` Returns `true` if there is a previously inserted string `word` that has the prefix `prefix`, and `false` otherwise.

**Time:** O(L) per operation (where L is the length of the word/prefix) | **Space:** O(N * L) total (where N is the number of inserted words and L is the average word length; O(L) per `insert` and O(1) for `search` and `startsWith`)

## Code
```cpp
class Trie {
    struct Node {
        Node* child[26];
        int end;
        Node() {
            end = 0;
            for (int i = 0; i < 26; i++) child[i] = nullptr;
        }
    };

public:
    Node* root;

    Trie() {
        root = new Node();
    }

    // Inserts a word into the trie: O(L) time, O(L) space
    void insert(string s) {
        Node* n = root;
        for (int i = 0; i < s.length(); i++) {
            int j = s[i] - 'a';
            if (!n->child[j]) {
                n->child[j] = new Node();
            }
            n = n->child[j];
        }
        n->end++; // Mark the last node as the end of a valid word
    }

    // Returns true if the exact word is in the trie: O(L) time, O(1) space
    bool search(string s) {
        Node* n = root;
        for (int i = 0; i < s.length(); i++) {
            int j = s[i] - 'a';
            if (!n->child[j]) return false;
            n = n->child[j];
        }
        return n->end > 0;
    }

    // Returns true if any word starts with the prefix: O(L) time, O(1) space
    bool startsWith(string p) {
        Node* n = root;
        for (int i = 0; i < p.length(); i++) {
            int j = p[i] - 'a';
            if (!n->child[j]) return false;
            n = n->child[j];
        }
        // Since nodes are only created during insert(), reaching this node 
        // guarantees a word with prefix 'p' exists (no DFS required).
        // if there is delete also then we need dfs here ⭐
        return true;
    }
};
```

---

#  Search Suggestions System

## Problem
You are given an array of strings `products` and a string `searchWord`. Design a system that suggests at most three product names from `products` after each character of `searchWord` is typed. Suggested products should have a common prefix with `searchWord`. If there are more than three products with a common prefix, return the three lexicographically minimums products.

Return a list of lists of the suggested products after **each character of `searchWord` is typed.**

**Time:** O(N * L + M) (where N is the number of products, L is the average product length, and M is the length of `searchWord`) | **Space:** O(N * L) (for the Trie nodes)

## Code
```cpp
class Solution {
    struct Node {
        Node* child[26];
        int end;
        Node() {
            end = 0;
            for (int i = 0; i < 26; i++) child[i] = nullptr;
        }
    };

    Node* root;

    void insert(const string& s) {
        Node* n = root;
        for (int i = 0; i < s.length(); i++) {
            int j = s[i] - 'a';
            if (!n->child[j]) {
                n->child[j] = new Node();
            }
            n = n->child[j];
        }
        n->end++; // Count occurrences in case of duplicate products
    }

    // Pre-order DFS traverses children 0 to 25, naturally yielding lexicographical order
    void dfs(Node* node, string& path, vector<string>& res) {
        if (!node || res.size() == 3) return;

        // Add valid words at the current node (up to 3 total)
        for (int k = 0; k < node->end && res.size() < 3; k++) {
            res.push_back(path);
        }

        for (int i = 0; i < 26; i++) {
            if (res.size() == 3) return;
            if (node->child[i]) {
                path.push_back('a' + i);
                dfs(node->child[i], path, res);
                path.pop_back();
            }
        }
    }

public:
    vector<vector<string>> suggestedProducts(vector<string>& products, string searchWord) {
        root = new Node();
        for (const string& s : products) {
            insert(s);
        }

        vector<vector<string>> ans;
        Node* curr = root;
        string prefix = "";

        for (char c : searchWord) {
            prefix += c;
            if (curr) {
                curr = curr->child[c - 'a'];
            }

            vector<string> suggestions;
            if (curr) {
                dfs(curr, prefix, suggestions);
            }
            ans.push_back(suggestions);
        }

        return ans;
    }
};
```

---

# ⭐Maximum Subarray XOR

## Problem
Given an array of integers, find the maximum XOR value of any contiguous subarray. Return the maximum possible XOR sum among all valid subarrays.

## ExampleA
Input: arr = [8, 1, 2, 12, 7, 6]
Output: 15
explaination: The subarray [1, 2, 12] produces the maximum XOR value: 1 ^ 2 ^ 12 = 15.

## Constraints
- 1 <= arr.length <= 10^5
- 0 <= arr[i] <= 10^9

## Approach
The XOR of a subarray `arr[L...R]` can be expressed as `prefixXOR[R] ^ prefixXOR[L-1]`, where `prefixXOR[i]` is the XOR sum of elements from index `0` to `i`. This reduces the problem to finding two prefix XOR values in our seen set that yield the maximum XOR result. By inserting the 31-bit binary representations of prefix XORs (from most significant bit to least) into a bitwise Trie, we can greedily traverse the opposite bit path for each new prefix XOR `curr_xor` in O(31) time to maximize the result.

**Time:** O(N) | **Space:** O(N)
*(Specifically O(N * B) where B = 31 is the number of bits needed to represent the maximum element)*

## Code
```cpp
// Bitwise Trie Node
struct TrieNode {
    TrieNode* child[2];
    TrieNode() {
        child[0] = nullptr;
        child[1] = nullptr;
    }
};

class Solution {
private:
    // Insert a 31-bit integer into the Trie from MSB to LSB
    void insert(TrieNode* root, int num) {
        TrieNode* curr = root;
        for (int i = 30; i >= 0; i--) {
            int bit = (num >> i) & 1;
            if (!curr->child[bit]) {
                curr->child[bit] = new TrieNode();
            }
            curr = curr->child[bit];
        }
    }

    // Find the maximum XOR achievable with 'num' using existing numbers in the Trie
    int queryMaxXOR(TrieNode* root, int num) {
        TrieNode* curr = root;
        int max_xor = 0;
        for (int i = 30; i >= 0; i--) {
            int bit = (num >> i) & 1;
            int desired_bit = 1 - bit; // Greedily look for the opposite bit
            
            if (curr->child[desired_bit]) {
                max_xor |= (1 << i);
                curr = curr->child[desired_bit];
            } else {
                curr = curr->child[bit];
            }
        }
        return max_xor;
    }

public:
    int maxSubarrayXOR(vector<int>& arr) {
        TrieNode* root = new TrieNode();
        
        // Insert 0 to handle subarrays starting from index 0
        insert(root, 0);
        
        int max_xor = 0;
        int prefix_xor = 0;
        
        for (int x : arr) {
            prefix_xor ^= x;
            // Maximize XOR with any previous prefix_xor
            max_xor = max(max_xor, queryMaxXOR(root, prefix_xor));
            // Insert current prefix_xor into the Trie for future queries
            insert(root, prefix_xor);
        }
        
        return max_xor;
    }
};

```

---

#  Word Break II , can be solved without trie

## Problem
Given a string `s` and a dictionary of strings `wordDict`, add spaces in `s` to construct a sentence where each word is a valid dictionary word. Return all such possible sentences in any order, allowing words from the dictionary to be reused multiple times.

```
Input: s = "catsanddog", wordDict = ["cat","cats","and","sand","dog"]
Output: ["cats and dog","cat sand dog"]
explaination: Both "cats and dog" and "cat sand dog" can be formed by segmenting the input string into valid words present in the dictionary.
```

## Constraints
- `1 <= s.length <= 20`
- `1 <= wordDict.length <= 1000`
- `1 <= wordDict[i].length <= 10`

## Approach
We use **Backtracking** combined with a **Set** for fast dictionary lookups to explore all valid word segmentations starting from index `0`. At each step, we incrementally build a prefix substring and check if it exists in our set. If a valid word is found, we push it to our current path and recursively solve for the remaining suffix of the string. Upon reaching the end of the string (`i == n`), we join the words in our current path with spaces and record the sentence, then backtrack by popping the last word to explore other combinations. Because `s.length <= 20` is very small, backtracking directly prunes invalid prefixes early and generates all valid sentences efficiently.

**Time:** O(N * 2^N + W * log W) | **Space:** O(N * 2^N + W) *(where N is the length of `s` and W is the total characters in `wordDict`)*

## Code
```cpp
class Solution {
public:
    int n;
    set<string> st;
    vector<string> ans;

    // Helper function to join words in the current path with spaces
    string giveStr(vector<string>& p) {
        string r = "";
        for (auto i : p) {
            r += i;
            r += ' ';
        }
        r.pop_back(); // Remove the trailing space
        return r;
    }

    // Backtracking function to find all valid word segmentations
    void rec(int i, string s, vector<string>& path) {
        // Base case: reached the end of the string, valid sentence formed
        if (i == n) {
            string r = giveStr(path);
            ans.push_back(r);
            return;
        }
        
        string t = "";
        // Try every possible substring starting from index i
        for (int j = i; j < n; j++) {
            t += s[j];
            // If current substring is in dictionary, recurse for the remaining string
            if (st.find(t) != st.end()) {
                path.push_back(t);      // Choose
                rec(j + 1, s, path);    // Explore
                path.pop_back();        // Unchoose (Backtrack)
            }
        }
    }

    vector<string> wordBreak(string s, vector<string>& wordDict) {
        n = s.length();
        // Insert all dictionary words into a set for fast lookup
        for (auto i : wordDict) {
            st.insert(i);
        }
        vector<string> path;
        rec(0, s, path);
        return ans;
    }
};
```

## Approach
We first insert all dictionary words into a Trie to allow fast character-by-character prefix matching in $O(1)$ per step instead of repeated substring hashing. Then, we use top-down DFS with memoization (`memo[start]` stores all valid sentences formed by the suffix `s[start...]`). From index `start`, we traverse the Trie matching characters `s[end]`. Whenever a Trie node marks the end of a valid word, we recursively obtain all valid sentences for `s[end + 1...]` and prepend the current word `s[start...end]` to each. If the Trie path breaks, we stop early, avoiding invalid substring checks.

**Time:** O(W * L + N * 2^N) | **Space:** O(W * L + N * 2^N)  *(where N is length of `s`, W is number of words in `wordDict`, and L is max word length)*

## Code
```cpp
class Solution {
    struct TrieNode {
        TrieNode* next[26] = {nullptr};
        bool isEnd = false;
    };

    TrieNode* root = new TrieNode();
    unordered_map<int, vector<string>> memo;

    void insert(const string& word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->next[idx]) {
                node->next[idx] = new TrieNode();
            }
            node = node->next[idx];
        }
        node->isEnd = true;
    }

    vector<string> dfs(const string& s, int start) {
        // Return cached sentences if this starting index was already solved
        if (memo.count(start)) return memo[start];
        
        vector<string> res;
        int n = s.size();
        if (start == n) {
            res.push_back(""); // Base case: reached the end of the string
            return res;
        }

        TrieNode* node = root;
        for (int end = start; end < n; ++end) {
            int idx = s[end] - 'a';
            // If current prefix does not exist in Trie, prune search early
            if (!node->next[idx]) break;
            node = node->next[idx];

            // Found a valid dictionary word s[start...end]
            if (node->isEnd) {
                string word = s.substr(start, end - start + 1);
                vector<string> subList = dfs(s, end + 1);
                for (const string& sub : subList) {
                    res.push_back(word + (sub.empty() ? "" : " " + sub));
                }
            }
        }

        return memo[start] = res;
    }

public:
    vector<string> wordBreak(string s, vector<string>& wordDict) {
        for (const string& word : wordDict) {
            insert(word);
        }
        return dfs(s, 0);
    }
};
```

---

# Palindrome Pairs
## Problem
Given a 0-indexed array of unique strings `words`, find all pairs of distinct indices `(i, j)` such that the concatenation `words[i] + words[j]` forms a palindrome. Return a list of all such index pairs.


Input: words = ["abcd","dcba","lls","s","sssll"]
Output: [[0,1],[1,0],[3,2],[2,4]]
explaination: The palindromes are ["abcddcba","dcbaabcd","slls","llssssll"]

## Constraints
- `1 <= words.length <= 5000`
- `0 <= words[i].length <= 300`
- `words[i]` consists of lowercase English letters.
- All strings in `words` are unique.

## Approach
We insert the reverse of every word into a Trie. While inserting `words[i]` in reverse, at each node we record its index `i` if the remaining prefix of `words[i]` is already a palindrome. Then, for each word `words[i]`, we traverse the Trie from its start character-by-character:
1. **Case 1 (`len(words[i]) >= len(words[j])`):** If we encounter a Trie node that marks the end of some reversed word `words[j]` and the remaining suffix of `words[i]` is a palindrome, `(i, j)` is a valid pair.
2. **Case 2 (`len(words[i]) < len(words[j])`):** Once `words[i]` is completely matched in the Trie, any reversed word `words[j]` passing through the current node whose remaining unmatched prefix is a palindrome (pre-stored in the node's `palindrome_ids` list) forms a valid pair `(i, j)`.

**Time:** O(N * K^2) | **Space:** O(N * K)  *(where N is the number of words and K is the maximum word length)*

## Code
```cpp
class Solution {
    struct TrieNode {
        TrieNode* next[26] = {nullptr};
        int index = -1;
        vector<int> palindrome_ids; // Stores indices of words whose remaining prefix is a palindrome
    };

    TrieNode* root = new TrieNode();

    bool isPalindrome(const string& s, int left, int right) {
        while (left < right) {
            if (s[left++] != s[right--]) return false;
        }
        return true;
    }

    void insert(const string& word, int index) {
        TrieNode* node = root;
        for (int i = (int)word.size() - 1; i >= 0; --i) {
            // If prefix word[0...i] is a palindrome, record index at current node
            if (isPalindrome(word, 0, i)) {
                node->palindrome_ids.push_back(index);
            }
            int c = word[i] - 'a';
            if (!node->next[c]) {
                node->next[c] = new TrieNode();
            }
            node = node->next[c];
        }
        node->index = index;
        // Empty prefix is always a palindrome
        node->palindrome_ids.push_back(index);
    }

public:
    vector<vector<int>> palindromePairs(vector<string>& words) {
        int n = words.size();
        for (int i = 0; i < n; ++i) {
            insert(words[i], i);
        }

        vector<vector<int>> result;

        for (int i = 0; i < n; ++i) {
            TrieNode* node = root;
            const string& w = words[i];
            
            for (int j = 0; j < (int)w.size(); ++j) {
                // Case 1: Current word w is longer than the matched reversed word in Trie,
                // and the remaining suffix of w (w[j...end]) is a palindrome.
                if (node->index != -1 && node->index != i && isPalindrome(w, j, (int)w.size() - 1)) {
                    result.push_back({i, node->index});
                }
                node = node->next[w[j] - 'a'];
                if (!node) break;
            }
            
            if (!node) continue;

            // Case 2: Current word w is completely matched. Any word in palindrome_ids
            // has a palindrome remaining part (includes exact reverse match of equal length).
            for (int j : node->palindrome_ids) {
                if (i != j) {
                    result.push_back({i, j});
                }
            }
        }

        return result;
    }
};
```

----

#  Maximum XOR With an Element From Array

## Problem
Given an array `nums` and queries `[x, m]`, find the maximum XOR of `x` with any element in `nums` that is less than or equal to `m`.

Return `-1` if no eligible element exists for a query.

## ExampleA
Input:
```cpp
nums = [0,1,2,3,4]
queries = [[3,1],[1,3],[5,6]]
```

Output:
```cpp
[3,3,7]
```

explaination:

- Query `[3,1]`: Eligible elements are `[0,1]`. Maximum XOR = `3 ^ 0 = 3`.
- Query `[1,3]`: Eligible elements are `[0,1,2,3]`. Maximum XOR = `1 ^ 2 = 3`.
- Query `[5,6]`: Eligible elements are `[0,1,2,3,4]`. Maximum XOR = `5 ^ 2 = 7`.

## Constraints
- `1 <= nums.length, queries.length <= 10^5`
- `0 <= nums[i], x, m <= 10^9`

## Approach
Sort `nums` and process queries in increasing order of their limit `m` using offline query processing.
Maintain a Binary Trie containing only elements satisfying `nums[i] <= m`. Insert newly eligible elements incrementally as the query limit increases.
For each query, greedily traverse the Trie from the most significant bit (30) to the least significant bit, preferring the opposite bit to maximize XOR.
Store each answer at its original query index. If the Trie is empty, return `-1`.

**Time:** O(N log N + Q log Q + 31(N + Q)) | **Space:** O(31N + Q)

## Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    struct Node {
        int child[2] = {-1, -1};
    };

    struct Trie {
        vector<Node> nodes;

        Trie() {
            nodes.emplace_back();
        }

        void insert(int x) {
            int node = 0;

            for (int i = 30; i >= 0; i--) {
                int bit = (x >> i) & 1;

                if (nodes[node].child[bit] == -1) {
                    nodes[node].child[bit] = nodes.size();
                    nodes.emplace_back();
                }

                node = nodes[node].child[bit];
            }
        }

        int getMaxXor(int x) {
            int node = 0;
            int ans = 0;

            for (int i = 30; i >= 0; i--) {
                int bit = (x >> i) & 1;
                int opposite = bit ^ 1;

                if (nodes[node].child[opposite] != -1) {
                    ans |= (1 << i);
                    node = nodes[node].child[opposite];
                } else {
                    node = nodes[node].child[bit];
                }
            }

            return ans;
        }
    };

public:
    vector<int> maximizeXor(vector<int>& nums,
                            vector<vector<int>>& queries) {
        sort(nums.begin(), nums.end());

        int n = nums.size();
        int q = queries.size();

        // {x, m, original index}
        vector<tuple<int, int, int>> offline;

        for (int i = 0; i < q; i++) {
            offline.emplace_back(
                queries[i][0], queries[i][1], i
            );
        }

        sort(offline.begin(), offline.end(),
             [](const auto& a, const auto& b) {
                 return get<1>(a) < get<1>(b);
             });

        Trie trie;
        vector<int> ans(q, -1);

        int j = 0;

        for (auto [x, m, idx] : offline) {
            // Insert all elements satisfying nums[j] <= m
            while (j < n && nums[j] <= m) {
                trie.insert(nums[j]);
                j++;
            }

            // Query only when at least one element is inserted
            if (j > 0) {
                ans[idx] = trie.getMaxXor(x);
            }
        }

        return ans;
    }
};
```

---

#  Subarrays with XOR at Least K

## Problem
Given an array `nums` and an integer `k`, count the number of contiguous subarrays whose bitwise XOR is greater than or equal to `k`.

Return the total count of such subarrays.

## ExampleA
Input:
```cpp
nums = [3,1,2,3], k = 2
```

Output:
```cpp
6
```

explaination:

The valid subarrays are `[3]`, `[3,1]`, `[3,1,2,3]`, `[1,2]`, `[2]`, and `[3]`. All have XOR >= 2.

## Constraints
- `1 <= nums.length <= 10^5`
- `0 <= nums[i] <= 10^9`
- `0 <= k <= 10^9`

## Approach
Use **Prefix XOR + Binary Trie** to count valid subarrays efficiently.
The XOR of subarray `[l, r]` is `prefixXor[r] ^ prefixXor[l-1]`.
Insert prefix XORs into a Binary Trie and query how many previously inserted values produce XOR >= `k`.
Calculate this as `total inserted - count of XOR values < k`, using bitwise Trie traversal from bit 30 to bit 0.
Insert the current prefix XOR after querying to ensure only previous prefixes are considered.

**Time:** O(31N) = O(N) | **Space:** O(31N) = O(N)

## Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    struct Node {
        int child[2] = {-1, -1};
        long long cnt = 0;
    };

    struct Trie {
        vector<Node> nodes;

        Trie() {
            nodes.emplace_back();
        }

        void insert(int x) {
            int node = 0;
            nodes[node].cnt++;

            for (int i = 30; i >= 0; i--) {
                int bit = (x >> i) & 1;

                if (nodes[node].child[bit] == -1) {
                    nodes[node].child[bit] = nodes.size();
                    nodes.emplace_back();
                }

                node = nodes[node].child[bit];
                nodes[node].cnt++;
            }
        }

        // Count inserted numbers whose XOR with x is < k.
        long long countLess(int x, int k) {
            int node = 0;
            long long ans = 0;

            for (int i = 30; i >= 0; i--) {
                if (node == -1) break;

                int xb = (x >> i) & 1;
                int kb = (k >> i) & 1;

                if (kb == 1) {
                    // XOR bit 0 makes the result smaller.
                    int same = nodes[node].child[xb];

                    if (same != -1)
                        ans += nodes[same].cnt;

                    // Continue with XOR bit 1.
                    node = nodes[node].child[xb ^ 1];
                } else {
                    // Continue with XOR bit 0.
                    node = nodes[node].child[xb];
                }
            }

            return ans;
        }

        // Count inserted numbers whose XOR with x is >= k.
        long long countAtLeast(int x, int k) {
            return nodes[0].cnt - countLess(x, k);
        }
    };

public:
    long long countXorSubarrays(vector<int>& nums, int k) {
        Trie trie;

        // Empty prefix handles subarrays starting at index 0.
        trie.insert(0);

        int prefixXor = 0;
        long long ans = 0;

        for (int x : nums) {
            prefixXor ^= x;

            // Count previous prefixes producing XOR >= k.
            ans += trie.countAtLeast(prefixXor, k);

            // Insert current prefix for future subarrays.
            trie.insert(prefixXor);
        }

        return ans;
    }
};
```

---

