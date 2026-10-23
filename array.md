## 26th July 2026

## Find smallest missing positive - Using numbers as index

- BF: sort, find smallest, O(nlogn)
- Optimise: Observe that we are only concerned for elements from 1 to n(size of the array), (smallest positive will be from these only). Elements before 0 and after n will never contribute to the answer.
- Example: Consider array 7,8,9,10,11. Its 5 sized, least positive not there is 1. Second example would be 1,-1,2, 3, 4. Least not present would be 5.
- So make a boolean array of size 1 to n, and for each number you get, mark corresponding index as True when found.
- Least index as False would be the answer. Takes O(n) extra space.
- Code: https://leetcode.com/problems/first-missing-positive/

- More Optimal approach: use numbers as index. Its a common pattern, also used in finding duplicates. When you encounter a number, take abs(number) go to number - 1 index and mark it as negative. We take abs as number might already be marked negative when we encounter it. Then after all operations the number positive + 1 would be the answer. The only catch is mark each non positive number and each number > n as 1. Also have a flag as onePresent to know if 1 was present in the actual array, compute this in a different loop. If not return 1 as answer. If present lookk for other numbers using this algorithm.

```cpp
int firstMissingPositive(vector<int>& nums) {
    int n = nums.size();
    int onePresent = false; // flag for presence of 1

    //loop for marking numbers <= 0 and numbers > n as 1, also for checking one present
    for(int i = 0; i < n; i++) {
        if(nums[i] == 1) onePresent = true;
        if(nums[i] <= 0 || nums[i] > n) nums[i] = 1;
    }

    // check if one wasnt present only
    if(!onePresent) return 1;

    // loop for marking abs(ele - 1) index as negative
    for(int i = 0; i < n; i++) {
        int indexToMarkNeg = abs(nums[i]) - 1;

        // do not mark if already negative
        if(nums[indexToMarkNeg] > 0) nums[indexToMarkNeg] = -1 * nums[indexToMarkNeg];
    }

    // check for least positive number present
    for(int i = 0; i < n; i++) {
        if(nums[i] > 0) return i + 1; //as no number - 1 made it negative, so number is answer
    }

    return n + 1; // all numbers were negative, so n + 1 is answer.

}
```

## 23.10.2026

## Count Inversions - GFG Practice

- Task is to count pairs in an array where nums[i] > nums[j] for i not equal to j, and i < j
- Brute force is O(n square), super easy
- But for most optimal - O(nlogn) approach, use a merge sort based approach where we use the logic that: we have both arrays from l to mid and mid + 1 to h as sorted... any number in the second array if is less than a number in the first arrya, that means it will be less than all numbers from l to mid as l was the least number in the first array.
- So when we reach a situation where nums[l] > nums[r], that means for all numbers from l to mid, that is mid - l + 1 will be added to answer, and after adding perform normal merge sort and return the array

```cpp
class Solution {
    int mergeSort(int l, int h, vector<int>&arr) {
        if(l >= h) return 0;
        int ans = 0;
        int mid = l + (h - l) / 2;
        ans += mergeSort(l, mid, arr);
        ans += mergeSort(mid + 1, h, arr);

        int i = l, j = mid + 1;
        vector<int> temp;

        while(i <= mid && j <= h) {
            if(arr[i] > arr[j]) {
                ans += (mid - i + 1);
                temp.push_back(arr[j]);
                j++;
            } else {
                temp.push_back(arr[i]);
                i++;
            }
        }

        while(i <= mid) {
            temp.push_back(arr[i++]);
        }

        while(j <= h) {
            temp.push_back(arr[j++]);
        }

        i = l;
        int k = 0;

        while(i <= h) {
            arr[i++] = temp[k++];
        }

        return ans;
    }
  public:
    int inversionCount(vector<int> &arr) {
        // code here
        int n = arr.size();

        return mergeSort(0, n - 1, arr);
    }
};
```
