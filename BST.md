## 5.10.2026

## Search in BST

```cpp
// go left if need smaller else go right like in BS
class Solution {
public:
    TreeNode* searchBST(TreeNode* root, int val) {
        if(!root) return nullptr;
        if(root -> val == val) return root;
        if(val > root -> val) return searchBST(root -> right, val);
        return searchBST(root -> left, val);
    }
};
```

## Ceil in BST

```cpp
class Solution {
    void solve(Node* root, int x, int& res) {
        if(!root) return;
        // save if found better root->data
        if(root -> data >= x) {
            res = root -> data; //when you go left you'll automatically find a lesser value greater than equal to x, like in BS
            solve(root -> left, x, res);
            return;
        }
        // go right for finding a greater value
        solve(root -> right, x, res);
        return;
    }
  public:
    int findCeil(Node* root, int x) {
        // code here
        int res = INT_MAX;
        solve(root, x, res);
        if (res == INT_MAX) return -1;
        return res;
    }
};
```

- Instead of the above approach you can also find it iteratively

```cpp
Node* findCeil(Node* root, int key) {
    int res  = -1;

    while(root) {
        if(root -> data < key) root = root -> right;
        else {
            res = root -> data;
            root = root -> left; // try to find even smaller that is greater than key
        }

    }

    return res;
}
```

## Min and Max in a BST

- left most is min
- right most is max

```cpp
class Solution {
  public:
    int minValue(Node* root) {
        // code here
        while(root -> left) {
            root = root -> left;
        }

        return root -> data;
    }
};
```

## Insert in a BST

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:

    def insertIntoBST(self, root: TreeNode | None, val: int) -> TreeNode | None:
        if not root:
            root = TreeNode(val=val)
            return root

        if root.val > val:
            root.left = self.insertIntoBST(root.left, val)
            return root

        if root.val < val:
            root.right = self.insertIntoBST(root.right, val)
            return root

        return root

```

## Delete node in a BST

<img src="assets/delete_node_bst.png">

## Valid BST

```cpp
class Solution {
    bool solve(TreeNode* root, long long mini, long long maxi) {
        if(!root) return true;
        if(root -> val <= mini || root -> val >= maxi) return false;
        return solve(root -> left, mini, root -> val) && solve(root -> right, root -> val, maxi);
    }
public:
    bool isValidBST(TreeNode* root) {
        return solve(root, LONG_LONG_MIN, LONG_LONG_MAX);
    }
};
```

## 26th July26

## Kth smallest node in BST

- BF: traverse -> sort -> find kth smallest or largest
- Optimise: inorder -> kth smallest
- Most optimal: use this snippet below in any order traversal / morris traversal (when you traverse the node after or before left / right traversals)

```cpp
 cnt++;
if(cnt == k) {
    res = root -> val;
    return;
}
```

- Solution: https://leetcode.com/submissions/detail/2082275485/
- for kth largest, use n - kth smallest :D

```python
class Solution:
    def solve(self, root, k):
        if not root:
            return None

        # Left
        ans = self.solve(root.left, k)
        if ans is not None:
            return ans

        # Current node, mimics pass by reference in c++
        self.cnt += 1

        if self.cnt == k:
            return root.val

        # Right
        return self.solve(root.right, k)

    def kthSmallest(self, root: TreeNode | None, k: int) -> int:
        self.cnt = 0
        return self.solve(root, k)
```

## 21.10.2026

## LCA in a BST

```cpp
class Solution {
public:
    TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
        // Idea is:
        // In a BST there are three cases:
        // 1 Either both p and q are on left (when both p and q are smaller than root)
        // 2 When both p and q are greater than root, they are on right
        // 3 If p is on left (or p is root) and q is on right (or q is root) we say a split has occurred and its evident that, the root is the LCA

        // whenever a split occurs that node is the LCA

        if(!root) return root;

        // 1
        if(root -> val > p -> val && root -> val > q -> val) return lowestCommonAncestor(root -> left, p, q);

        // 2
        if(root -> val < p -> val && root -> val < q -> val) return lowestCommonAncestor(root -> right, p, q);

        // 3
        return root;
    }
};
```

## Construct a BST from Pre-order traversal (cud also have been post-order traversal)

- Idea is that successive nodes in pre-order traversals starting from beginning of the array are roots
- Take that node, add limits for left and right node, for left node, limit will be the root that is the preorder[index], whereas for right it will be another variable ub (upper_bound) that comes from recursive calls
- If preorder[index] < ub, you can create the node and look further for left and right nodes by passing limits as preorder[index] as limit in left node, and ub as limit in right
- If its violated, a null node is returned and attached instead

```cpp
class Solution {
public:
    TreeNode *build(vector <int> &preorder, int &index, int ub) {
        if(index == preorder.size() || preorder[index] >= ub) return NULL;
        TreeNode *root = new TreeNode(preorder[index++]);
        root -> left = build(preorder, index, root -> val);
        root -> right = build(preorder, index, ub);
        return root;
    }

    TreeNode* bstFromPreorder(vector<int>& preorder) {
        int n = preorder.size();
        if(n == 0) return NULL;
        int index = 0;
        return build(preorder, index, INT_MAX);
    }
};
```

## Inorder predecessor and successor in a BST

```cpp
class Solution {
  public:
    vector<Node*> findPreSuc(Node* root, int key) {
        // code here

        // same idea as calculation of ceil / floor in BST

        // other unoptimised ideas cud have been:
        // find inorder traversal and find pred/succ using Binary search - O(n) TC and SC
        // traverse thru all nodes and return the first greater or smaller node - O(n) TC with constant space
        // this one below is O(H) TC and constant space

        Node *pred = nullptr, *succ = nullptr;
        Node *temp = root;
        while(root) {
            if(root -> data <= key) root = root -> right;
            else {
                succ = root;
                root = root -> left;
            }
        }

        root = temp;

        while(root) {
            if(root -> data >= key) root = root -> left;
            else {
                pred = root;
                root = root -> right;
            }
        }

        return {pred, succ};

    }
};
```

## 23.10.2026

## Count Pairs violating BST Property - GFG

- Take inorder traversal, then apply - Count Inversions in the same array

```cpp

class Solution {
    void inorder(Node* root, vector<int>&arr) {
        if(!root) return;

        inorder(root -> left, arr);
        arr.push_back(root -> data);
        inorder(root -> right, arr);
        return;
    }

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

        int inversionCount(vector<int> &arr) {
            // code here
            int n = arr.size();

            return mergeSort(0, n - 1, arr);
        }
  public:
    int pairsViolatingBST(Node *root) {
        // code here

        // Idea is to do an inorder traversal to check the sorted sequence
        // Use count inversions logic to count the invalid pairs


        vector<int> arr;

        inorder(root, arr);
        int n = arr.size();
        return inversionCount(arr);
    }
};
```

## BSTITerator

- Refer the Morris Inorder traversal code from BT
- In place of adding the node in the inorder array, we store it in res

```cpp

class BSTIterator {
    TreeNode *curr;
public:
    BSTIterator(TreeNode* root) {
        curr = root;
    }

    int next() {
        int res = -1;

        while(curr) {
            if(!curr -> left) {
                res = curr -> val;
                curr = curr -> right;
                break;
            } else {
                auto prev = curr -> left;

                while(prev -> right && prev -> right != curr) {
                    prev = prev -> right;
                }

                if(!prev -> right) {
                    prev -> right = curr;
                    curr = curr -> left;
                } else {
                    res = curr -> val;
                    prev -> right = nullptr;
                    curr = curr -> right;
                    break;
                }
            }

        }

        return res;
    }

    bool hasNext() {
        return curr;
    }
};

/**
 * Your BSTIterator object will be instantiated and called as such:
 * BSTIterator* obj = new BSTIterator(root);
 * int param_1 = obj->next();
 * bool param_2 = obj->hasNext();
 */
```

- Implementation using Stack (best if multiple pointers are involed in the same tree)

```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */
class BSTIterator {
    // Idea:
    // push all left nodes of the node
    // when next is called, pop the node and push all left nodes of popped node -> right
    // return the popped node's value for next
    // hasNext is true if stack is not empty

    // SC: O(H), TC: Amortised O(1)





    stack<TreeNode *> trav;
public:
    BSTIterator(TreeNode* root) {
        pushAll(root);
        return;
    }

    int next() {
        auto node = trav.top();
        trav.pop();
        pushAll(node -> right);
        return node -> val;
    }

    bool hasNext() {
        return !trav.empty();
    }

private:
    void pushAll(TreeNode* node) {
        if(!node) return;

        while(node) {
            trav.push(node);
            node = node -> left;
        }

        return;
    }
};
```

## Two Sum in BST

- Using BSTITerator, cannot use Morris one as two pointers would be threading the same copy of the tree, if tree is changed then nah.... so you need to use the stack implementation for next and before pointers

- See the awesome implementation using `reverse` member instead of creating another class for opposite methods

```cpp
class BSTIterator {
     stack<TreeNode*> st;
     bool reverse;
public:
    BSTIterator(TreeNode* root, bool reverse) {
        this -> reverse = reverse;
        pushAll(root);
    }

    int next() {
        TreeNode* temp = st.top();
        st.pop();
        if(!reverse) pushAll(temp->right);
        else pushAll(temp -> left);

        return temp->val;
    }

    bool hasNext() {
        if(st.empty()) return false;
        return true;
    }
    void pushAll(TreeNode* root){
        while(root){
            st.push(root);
            if(!reverse) root = root->left;
            else root = root -> right;
        }
    }
};

class Solution {
public:
    bool findTarget(TreeNode* root, int k) {
        if(!root) return false;
        BSTIterator l(root, false);
        BSTIterator r(root, true);
        int i = l.next();
        int j = r.next();

        while(i < j) {
            if(i + j == k) return true;
            else if(i + j < k) i = l.next();
            else j = r.next();
        }

        return false;
    }
};
```

## Recover BST

- We can do it using recrusive approach by using stack O(n) space approach

```cpp
class Solution {
    TreeNode* first = nullptr;
    TreeNode* last = nullptr;
    TreeNode* prev = nullptr;

    void inorderRecursive(TreeNode* root) {
        if(!root) return;
        inorderRecursive(root -> left);
        if(prev && root -> val < prev -> val) {
            if(!first) {
                first = prev;
                last = root;
            } else last = root;
        }
        prev = root;
        inorderRecursive(root -> right);


    }

public:
    void recoverTree(TreeNode* root) {
        first = last = prev = nullptr;

        inorderRecursive(root);

        if (first && last) {
            swap(first->val, last->val);
        }
    }
};
```

- Second approach is by using morris inorder traversal that does it in O(1) space approach [most efficient]

```cpp
class Solution {
    TreeNode* first = nullptr;
    TreeNode* last = nullptr;
    TreeNode* prev = nullptr;

    void inorderMorris(TreeNode* root) {
        TreeNode* curr = root;

        while (curr) {
            if (!curr->left) {
                if (prev && prev->val > curr->val) {
                    if (!first) {
                        first = prev;
                    }
                    last = curr;
                }

                prev = curr;
                curr = curr->right;
            } else {
                TreeNode* predecessor = curr->left;

                while (predecessor->right &&
                       predecessor->right != curr) {
                    predecessor = predecessor->right;
                }

                if (!predecessor->right) {
                    predecessor->right = curr;
                    curr = curr->left;
                } else {
                    predecessor->right = nullptr;

                    if (prev && prev->val > curr->val) {
                        if (!first) {
                            first = prev;
                        }
                        last = curr;
                    }

                    prev = curr;
                    curr = curr->right;
                }
            }
        }
    }

public:
    void recoverTree(TreeNode* root) {
        first = last = prev = nullptr;

        inorderMorris(root);

        if (first && last) {
            swap(first->val, last->val);
        }
    }
};
```

- Third approach is by using BSTIterator, since we are using only a single pointer, we can use BSTITerator implementation using Morris, if multiple pointers are involved always use the Stack implemenetation of this iterator

```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */

class BSTIterator {
    TreeNode *curr;
public:
    BSTIterator(TreeNode* root) {
        curr = root;
    }

    TreeNode* next() {
        TreeNode* res = nullptr;

        while(curr) {
            if(!curr -> left) {
                res = curr;
                curr = curr -> right;
                break;
            } else {
                auto prev = curr -> left;

                while(prev -> right && prev -> right != curr) {
                    prev = prev -> right;
                }

                if(!prev -> right) {
                    prev -> right = curr;
                    curr = curr -> left;
                } else {
                    res = curr;
                    prev -> right = nullptr;
                    curr = curr -> right;
                    break;
                }
            }

        }

        return res;
    }

    bool hasNext() {
        return curr;
    }
};



class Solution {
    TreeNode* first = nullptr;
    TreeNode* last = nullptr;
public:
    void recoverTree(TreeNode* root) {
        // BSTIterator prev(root);
        BSTIterator curr(root);
        auto fnode = curr.next();
        auto snode = curr.next();
        while(snode) {
            if(snode && fnode && snode -> val < fnode -> val) {
                if(!first) {
                    first = fnode;
                    last = snode;
                } else {
                    last = snode;
                }
            }
            fnode = snode;
            snode = curr.hasNext() ? curr.next() : nullptr;
        }
        if(first && last) swap(first -> val, last -> val);
        return;

    }
};
```

## Largest BST in a BT

- Brute force: Run validate BST through each node as root, if yes, pass to another function that calculates the total nodes in the tree: TC would be O(n squared)

- Optimal approach is to move from bottom to top.
  - function def will be vector<int>(Node\* root) that returns a vector {size, maxi, mini}
  - For a single node (leaf nodes) we will return (1, val, val)
  - For empty return (0, INT_MIN, INT_MAX)
  - Cases will be:
    - First we will check if root -> val is greater than the max returned from left and less than the min returned from right
    - If yes then that root is also a part of BST, we return size_left + size_right + 1
    - If no then anything beyond that node should not be counted as a BST
    - Hence we return something so that the above nodes are never able to treat them as BST, we return (max(size_l, size_r), INT_MAX, INT_MIN)
    - returning int_max ensures that node value is always less than max so never counted as bst, same for int_min... and the size is max of left and right valid bst

```cpp

class Solution {
    // structure: {size, max, min}
    vector<int> solve(Node* root) {
        if(!root) return {0, INT_MIN, INT_MAX};

        // post order traversal to traverse in left and right first
        auto lefti = solve(root -> left);
        auto righti = solve(root -> right);

        // for valid bst
        if(root -> data > lefti[1] && root -> data < righti[2]) {
            int retmaxi = max(root -> data, max(lefti[1], righti[1]));
            int retmini = min(root -> data, min(lefti[2], righti[2]));

            // count the root in the bst size, return the max and minimum of all 3(left, rihgt, root)
            return {lefti[0] + righti[0] + 1, retmaxi, retmini};
        }

        // impossible max min in case no valid bst beyond given root, return largest size from left, right until now
        return {max(lefti[0], righti[0]), INT_MAX, INT_MIN};
    }
  public:
    int largestBst(Node *root) {
        // code here

        return solve(root)[0];

    }
};
```
