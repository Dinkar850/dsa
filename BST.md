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
