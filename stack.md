## 7th July

## Next Greater Element(NGE)

- for circular array
- start from last, remove all elements from stack that are smaller or equal to arr[index] where index = (i % n), and i ranges from {2n - 1, 0}. If stack is empty then arr[ind] has no greater element, else top of stack is next greater element. So update nge[i] = -1 if stack empty otherwise nge[i] = top of stack. Return first n elements of nge vector as answer.

```cpp
vector<int> nextGreaterElement(vector<int> &arr){
    int n = arr.size();
    vector<int>nge(2 * n); //its like consider array 1 2 3 4 so for circular: 1 2 3 4 1 2 3 4

    stack<int>st;
    for(int i = 2 * n - 1; i >= 0; i--) {
        int ind = i % n; //for circular array
        while(!st.empty() && arr[ind] >= st.top()) st.pop();
        if(st.empty()) nge[ind] = -1;
        else nge[ind] = st.top();
        st.push(arr[ind]);
    }
    vector<int> ans;
    for(int i = 0; i < n; i++) ans.push_back(nge[i]);
    return ans;
}
```

- similary you can find NSE by reversing the above condition of arr[ind] >= st.top() to arr[ind] <= st.top(), and you can also find PGE, PSE by starting from 0.

## 9th July

## Sum of subarray minimum (gfg)

- beautiful demonstration of use of NSE and PSE to calculate subarrays having minimum element as arr[i]
- for arr[i], total subarrays having minimum element as arr[i] are `(i - PSE[i]) * (NSE[i] - i)`
- reason: https://discuss.geeksforgeeks.org/comment/28ae4e63-ac77-4256-b2be-fcf81cc4c71a/practice
- Follow up problem: **Sum of subarray ranges** - there is a condition that would help which is, the diffrence of max min in each subarray can be retold as (sum of subarray maximums) -  (sum of subarray minimums) at each ith position. Here's the link to the problem: https://leetcode.com/problems/sum-of-subarray-ranges/

```cpp
// Sum of subarray ranges, its a combination of sum of subarray minmums: (i - PSE[i]) * (NSE[i] - i) * arr[i]  and sum of subarray maximums: (i - pge[i]) * (nge[i] - i) * arr[i]
class Solution {
public:
    long long subArrayRanges(vector<int>& nums) {
        stack<int> lst, gst;
        int n= arr.size();
        vector<int> ple(n), pge(n);

        for(int i = 0; i < n; i++) {
            while(!lst.empty() && arr[i] < arr[lst.top()]) lst.pop();
            while(!gst.empty() && arr[i] > arr[gst.top()]) gst.pop();
            ple[i] = lst.empty() ? -1 : lst.top();
            pge[i] = gst.empty() ? -1 : gst.top();
            lst.push(i);
            gst.push(i);
        }

        long long res = 0;
        lst = {};
        gst = {};

        for(int i = n - 1; i >= 0; i--) {
            while(!lst.empty() && arr[i] <= arr[lst.top()]) lst.pop();
            while(!gst.empty() && arr[i] >= arr[gst.top()]) gst.pop();
            
            int ll = ple[i];
            int gl = pge[i];

            int lr = lst.empty() ? n : lst.top();
            int gr = gst.empty() ? n : gst.top();

            long long smin = (long long)(i - ll) * (lr - i) * arr[i];
            long long smax = (long long)(i - gl) * (gr - i) * arr[i];
            res += (smax - smin);
            
            lst.push(i);
            gst.push(i);
        }

        return res;
    }
};

```
- The above problems give us a very useful pattern of exploring all possible left elements of the element * all possible right elements of the element in case we are asked to find all subarrays / substrings having an occurrence of that element. Similar problem we have is: https://leetcode.com/problems/total-appeal-of-a-string/?envType=daily-question&envId=2026-12-23 (not using a stack but possible left * possible right giving all subarrays including the ith element)