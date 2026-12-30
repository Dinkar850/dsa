# Sheet

## Normal BS Template
- for sorted arrays only
```cpp
// arr is the array
int l = 0, h = arr.size() - 1;

while(l <= h) {
    int mid = l + (h - l) / 2;

    if(arr[mid] == target) return mid;
    else if(arr[mid] > target) {
        // go lower
        h = mid - 1;
    } else {
        // go higher to find target
        l = mid + 1;
    }
}
```

## Lower and Upper Bound
- lower bound: element >= target
- upper bound: element > target
- if not found return length of array
- builtin: lower_bound(arr.begin(), arr.end(), tar); returns index, otherwise end, same for upper bound
- helpful for finding the next element after a range 

- Lower bound:
```cpp
// arr is the array
int l = 0, h = arr.size() - 1;
int ind = -1;

while(l <= h) {
    int mid = l + (h - l) / 2;

    if(arr[mid] == target) return mid;
    else if(arr[mid] >= target) {
        //store index and go lower
        ind = mid;
        h = mid - 1;
    } else {
        // go higher to find target
        l = mid + 1;
    }
}

return ind;
```

- upper bound (only change >= to >)

```cpp
// arr is the array
int l = 0, h = arr.size() - 1;
int ind = -1;

while(l <= h) {
    int mid = l + (h - l) / 2;

    if(arr[mid] == target) return mid;
    else if(arr[mid] > target) {
        //store index and go lower
        ind = mid;
        h = mid - 1;
    } else {
        // go higher to find target
        l = mid + 1;
    }
}

return ind;
```

## Floor and Ceil
- floor: largest element just smaller or equal to target
- ceil: smallest element just greater or equal to target

- ceil is same as lower bound
```cpp
// arr is the array
int l = 0, h = arr.size() - 1;
int ind = -1;

while(l <= h) {
    int mid = l + (h - l) / 2;

    if(arr[mid] == target) return mid;
    else if(arr[mid] >= target) {
        //store index and go lower
        ind = mid;
        h = mid - 1;
    } else {
        // go higher to find target
        l = mid + 1;
    }
}

return ind;
```

- floor:
```cpp
// arr is the array
int l = 0, h = arr.size() - 1;
int ind = -1;

while(l <= h) {
    int mid = l + (h - l) / 2;

    if(arr[mid] == target) return mid;
    else if(arr[mid] <= target) {
        //store index and go higher
        ind = mid;
        l = mid + 1;
    } else {
        // go lower to find target
        h = mid - 1;
    }
}

return ind;
```

## Search index position
- Calculate lower bound

## First and Last Occurrence and Count occurrences
- Find lb
- Check if t lb is present by lb != arr.size and target == arr[lb], if no then no occurrence
- If yes, calculate ub too, first occurrence = lb and last occurrence = ub - 1, and count = ub - lb

## Search in a Rotated Sorted Array
- First basic check, if arr[l] <= arr[m] means, left half is sorted, so you check within that range (between l and m) if element lies, if not, move to right
- If the first basic check fails means right half is sorted, and you do the same there too
- Do a dry run on the array: [4,5,6,-2,-1,0,1,2,3] for target as -2 and youll understand.

```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int low = 0;
        int high = nums.size() - 1;

        while(low <= high) {
            int mid = low + (high - low)  / 2;
            
            if(nums[mid] == target) return mid;

            //left half sorted or already sorted array
            if(nums[low] <= nums[mid]) {
                //check element is in left half 
                if(target >= nums[low] && target <= nums[mid]) {
                    high = mid - 1;
                }

                else{
                    low = mid + 1;
                }
            }

            //right half sorted
            else {

                // check element is in right half
                if(target >= nums[mid] && target <= nums[high]) {
                    low = mid + 1;
                }

                else high = mid - 1;
            }
        }

        return -1;
    }
};
```

## Search in Rotated Sorted Array II
- Above problem but with duplicates
- Everything will be fine until we reach a point where nums[l] == nums[mid] == nums[h], here we cannot correctly identify which part is sorted to check the element's range, above we were blindly doing that nums[l] <= nums[mid] means left part is sorted and if target doesnt lie between that sorted range, it lies in right half
- But with duplicates the problem is even tho nums[l] <= nums[mid] will be true, we cannot say left part is sorted, if we assume as such and target >= nums[l] && target < nums[mid] turns false, we will jump to right half but the target still might remain in left as we cuoldnt confirm left is the sorted part or not. This happens with the case: [1,0,1,1,1] and targt=0, we leave the left and go to right, skip 0 and return -1. 

- So the solution is that if we encounter a conidtion: nums[l] == nums[mid] == nums[h], we shrink the space instead of assuming by doing l++ and h--, then we continue with the above problem's solution
- Because of this the worst case time may go to O(n) for all duplicates, but average reamins logn.

```cpp
// just add another condition after nums[mid]==target return mid:

if(nums[l] == nums[mid] && nums[mid] == nums[h]) {
    l++;
    h--;
    continue;
}
```

## Find min / max in rotated Sorted Array

```cpp
class Solution {
public:
    int findMin(vector<int>& nums) {
        int l = 0, h = nums.size() - 1;

        int res = INT_MAX;

        while(l <= h) {
            int m = l + (h - l) / 2;

            // left sorted, low is minimum here, take it and look in the right for more
            if(nums[l] <= nums[m]) {
                res = min(nums[l], res);
                l = m + 1;
            } else {
                // if right sorted, mid is minimum here, take it and look in the left for more
                res = min(nums[m], res);
                h = m - 1;
            }
        }

        return res;

    }
};
```
- Similar approach for max also, left half take nums[mid], right half sorted take nums[h], then look for more 


## Find the number or count of rotations in Rotated Sorted Array

- The index of the min element is the pivot point
- That index tells us how many times the array is rotated, (as elements before min element are coming from rotations)
- So just find the index from the above approach

```cpp
class Solution {
  public:
    int findKRotation(vector<int> &arr) {
        // Code Here
        int ind = -1;
        int res = INT_MAX, l = 0, h = arr.size() - 1;
        
        while(l <= h) {
            int m = l + (h - l) / 2;
            
            if(arr[l] <= arr[m]) {
                if(res > arr[l]) {
                    ind = l;
                    res = arr[l];
                }
                l = m + 1;
            } else {
                if(res > arr[m]) {
                    ind = m;
                    res = arr[m];
                }
                h = m - 1;
            }
        }
        
        return ind;
    }
};
```

## Single element in a sorted array

- The core idea is to check whether the first element of the pair of duplicates is at an odd or an even index
- If at an even index, it means the single element has not come yet and lies on the right half
- If at an odd index, means single element already came and it is present on the left part

```cpp
class Solution {
public:
    int singleNonDuplicate(vector<int>& nums) {
        int l = 0, h = nums.size();

        while(l <= h) {
            int m = l + (h - l) / 2;

            // if the first element is at m - 1 position, check if m - 1 is odd or even
            if(m - 1 >= 0 && nums[m] == nums[m - 1]) {
                if((m - 1) & 1) h = m - 1;
                else l = m + 1;
            }
            // if the first element of duplicate pair is at m, check if m is odd or even
            else if(m + 1 < nums.size() && nums[m] == nums[m + 1]) {
                if(m & 1) h = m - 1;
                else l = m + 1;
            }
            // if no equal in left or right of m, means its not part of a pair, so that is the single element
            else return nums[m];
        }

        return -1;
    }
};
```


# BS On Answers
- You will be given a range and in that range you would need to find min or max
- According to the statement, store the answer and move to the possible portion of the answers which could contain the desired result and eleminate the rest half


## Sqrt of a number
- In the problem, sqrt is floored to the nearest integer

```cpp
class Solution {
public:
    int mySqrt(int x) {
        int l = 0, h = x;

        int ans = 0;

        while(l <= h) {
            int m = l + (h - l) / 2;
            
            long long sq = (long long) m * m;
            
            // if sq is lesser than target, store the m and look for greater
            if(sq <= x) {
                ans = m;
                l = m + 1;
            // look for smaller
            } else {
                h = m - 1;
            }
        }

        return ans;
    }
};
```

## Nth root of a number

- Here the requirement was of the exact match, if not integer we return -1, so we checked for power == m exactly
- We calculated power using B.E so log n is the computation, making the whole solution: logn * logm time

```cpp
class Solution {
    long long powerBe(int x, int p) {
        long long res = 1;
        long long sq = x;
        while(p) {
            if(p & 1) res *= sq;
            p >>= 1;
            sq *= sq;
        }
        
        return res;
    }
  public:
    int nthRoot(int n, int m) {
        int l = 0, h = m;
        
        while(l <= h) {
            int mid = l + (h - l) / 2;
            long long p = powerBe(mid, n);

            // if calculated power is lesser, look for higher in the right
            if(p < m) l = mid + 1;

            // look for lower in the left
            else if(p > m) h = mid - 1;

            // exact match = answer, so return
            else return mid;
        }
        
        return -1;
    }
};
```

- insted of the powerBe approach, prefer early termination by modifying powerBe as:
```cpp
long long power(int base, int expo, int limit) {
    long long result = 1;
    for (int i = 0; i < expo; i++) {
        result *= base;
        
        if (result > limit)  
            return result;
    }
    return result;
}
```
- limit will be m only alwys

## Find the smallest divisor
- Standard BS lookup on minimum element, store and search for smaller if condition is valid

```cpp
class Solution {
    bool check (vector<int>& nums, int tar, int threshold) {
        int res = 0;
        for(int i: nums) {
            res += (i / tar + (i % tar != 0));
        }

        return res <= threshold;
    }
public:
    int smallestDivisor(vector<int>& nums, int threshold) {
        int h = *max_element(nums.begin(), nums.end());
        int l = 1;
        int ans = 0;
        while(l <= h) {
            int m = l + (h - l) / 2;

            if(check(nums, m, threshold)) {
                ans = m;
                h = m - 1;
            } else {
                l = m + 1;
            }
        }

        return ans;
    }
};
```

# Extras

### June 30th

## Allocate books problem - GFG:

- bS on answers, standard problem

## Split array largest sum - LC:

- same solution as allocate books problem

## Max min height -> GFG practice

- Lambda functions: `[capture](parameters){body}`;
    - [x]	Capture x by value
    - [&x]	Capture x by reference
    - [=]	Capture used outside variables by value
    - [&]	Capture used outside variables by reference
    - [x, &y]	Capture x by value and y by reference
    - []	Capture nothing
- line sweep + BS + Prefix Sum
- for a given height, check if flowers can reach to that height in the given number of days, if yes search for larger height otherwise search for lower height
- so in heights do a BS, with range = min_height to min_height + k + 1 (max height it can reach)

```cpp
auto fun = [&](int ht) {
    //ht is the height for which we need to check if flowers can reach this height in days
    int days = 0;
    int cht = arr[0]; //cht is current height of the flower, the height + height it has grown more due to increase in the whole subarray of length w;
    int diff = max(0, ht - cht); //0 if the flower's current height is greater than the ht we want it to reach, 0 days needed;
    days += diff;

    vector<int>flower(n + 1); //for storing difference in heights
    flower[0] += diff;
    flower[w] -= diff; //line sweep algo implementation

    //all above was initialization

    for(int i = 1; i < n; i++) {
        flower[i] += flower[i - 1]; //add to previous height
        int cht = a[i] + flower[i]; //original + height due to watering other plants
        int diff = max(0, ht - cht);
        days += diff;
        flowers[i] += diff;
        if(i + w < n) flowers[i + w] -= diff;
    }
    return days <= k;

}

//normal BS then on mid as ht, if !fun(mid) means days > k, h = m - 1; otherwise l = h + 1, return l -1 as answer and do this until l <= h
```

- watch: https://youtu.be/E2AxiwgWWXA?si=PJFR9GSJCw8fpkaQ
  <br>

**Similar questions** :

- POTD 9th November: https://leetcode.com/problems/maximize-the-minimum-powered-city
