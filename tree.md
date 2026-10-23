## Height of a Binary Tree:

- TC: $O{(N)}$, $N$ is number of nodes

```cpp
int height(TreeNode *root) {
    if(!root) return 0;
    return max(height(root -> left), height(root -> right)) + 1;
}
```

## Check whether height balanced:

- App1: for each node calculate left height, right height, check if abs(height(left) - height(right)) > 1, yes return false else return true, traverse right only if left one came true

```cpp
bool isBalanced(TreeNode *root) {
    if(!root) return true;
    if(abs(height(root -> left) - height(root -> right)) > 1) return false;
    return isBalanced(root -> left) && isBalanced(root -> right);
}

//we see that two times height is being calculated so, we can engineer a method that checks during height calculation only
```

- App2: during height calc

```cpp
int height(TreeNode* root) {
    if(!root) return 0;
    int lh = height(root -> left);
    int rh = height(root -> right);
    if(lh == -1 || rh == -1) return -1;
    if(abs(lh - rh) > 1) return -1;
    return max(lh, rh) + 1;
}

bool isBalanced(TreeNode* root) {
    return height(root) != -1;
}
```

## Diameter of a binary tree

```cpp
int calc(TreeNode *root, int &maxi) {
    if(!root) return 0;
    int lh = calc(root -> left, maxi);
    int rh = calc(root -> right, maxi);
    maxi = max(maxi, lh + rh);
    return max(lh, rh) + 1;
}
int diameterOfBinaryTree(TreeNode* root) {
    int maxi = 0;
    calc(root, maxi);
    return maxi;
}
```

## Diameter of a N-ary tree

## Maximum Path Sum

- using concept of diameter, return max(lh, rh) + node_value at a point, the trick is to return max of 0, yet calculated sum from root -> left and same for right as negatively returned value we will not take

```cpp
int calc(TreeNode *root, int &maxi) {
    if(!root) return 0;
    int lh = max(0, calc(root -> left, maxi));
    int rh = max(0, calc(root -> right, maxi));
    maxi = max(maxi, lh + rh + root -> val);
    return max(lh, rh) + root -> val;
}

int maxPathSum(TreeNode* root) {
    int maxi = INT_MIN;
    calc(root, maxi);
    return maxi;
}
```

## Identical Trees

```cpp
bool isSameTree(TreeNode* p, TreeNode* q) {
   if(!p && !q) return true;
   if((p && !q) || (!p && q)) return false;

   //above two statements can be replaced by one line: if(!p || !q) return p == q;
   if(p -> val != q -> val) return false;
   return isSameTree(p -> left, q -> left) && isSameTree(p -> right, q -> right);
}
```

## Symmetrical Trees

- mirror symmetry in the same tree

```cpp
bool solve(TreeNode* leftNode, TreeNode* rightNode) {
    if(!leftNode || !rightNode) return leftNode == rightNode;
    if(leftNode -> val != rightNode -> val) return false;
    return solve(leftNode -> left, rightNode -> right) && solve(leftNode -> right, rightNode -> left);
}

bool isSymmetrical(TreeNode* root) {
    if(!root || solve(root -> left, right -> right)) return true;
    return false;
}
```

## Zig-Zag traversal

```cpp
vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
    if(!root) return {};
    vector<vector<int>> ans;
    queue<TreeNode*> q;
    q.push(root);
    int dir = 0;
    while(!q.empty()) {
        int n = q.size(); //key point, now you know how many exact elements exist in the queue to traverse on without needing to empty the queue first
        vector<int> level;
        for(int i = 0; i < n; i++) {
            TreeNode* node = q.front();
            q.pop();
            if(node -> left) q.push(node -> left);
            if(node -> right) q.push(node -> right);
            level.push_back(node -> val);
        }
        if(dir) reverse(level.begin(), level.end());
        dir ^= 1;
        ans.push_back(level);
    }

    return ans;
}
```

- similar concept is used in [Right/Left view of BT](#rightleft-view-of-bt)

## Vertical Order Traversal

- its not hard, its just visualisation which you did on the first go, bug free
- this concept will be used in `top view` and `bottom view` of a binary tree"
  - [Top View](#top-view-of-bt)
  - [Bottom View](#bottom-view)

```cpp
vector<vector<int>> verticalTraversal(TreeNode* root) {
    vector<vector<int>> ans;
    if(!root) return ans;
    //for storing nodes within same column, [0] -> all nodes of 0 column and stored as {row, node}, later we will sort this to get the min row first, this way we will be accessing row ka level wise

    map<int, vector<pair<int, int>>> mp;
    //queue structure -> {{row, col}, TreeNode}
    queue<pair<pair<int, int>, TreeNode*>> q;
    q.push({{0, 0}, root});
    while(!q.empty()) {
        int row = q.front().first.first;
        int col = q.front().first.second;
        TreeNode* node = q.front().second;
        q.pop();
        int data = node -> val;
        mp[col].push_back({row, data});
        if(node -> left) q.push({{row + 1, col - 1}, node -> left});
        if(node -> right) q.push({{row + 1, col + 1}, node -> right});
    }
    for(auto it: mp) {
        vector<pair<int, int>> temp = it.second;
        //sorting this vector to get the min row first, and min node at same col first
        sort(temp.begin(), temp.end());
        vector<int> toInsert;
        for(auto p: temp) {
            toInsert.push_back(p.second);
        }
        ans.push_back(toInsert);
    }
    return ans;
}
```

- DFS Approach: https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/submissions/2059349861/

## Boundary Traversal

- Visualize the tree like this:
- Find all leaf nodes
- Left boundary traversal, go from left, if left has nothing go to right, skip leaf nodes, add nodes while going forward
- Right boundary traversal, go from right, if right has nothing go to left, skip leaf nodes, add nodes while returning
- VISUALIZE

```cpp
void findLeft(Node *root,vector<int>&ans)
    {
        if(root==NULL){
            return;
        }
        if(root->left==NULL && root->right==NULL)
        {
            return;
        }
        ans.push_back(root->data); //add first as in order of traversal
        findLeft(root->left,ans);
        if(root->left==NULL)
        {
            findLeft(root->right,ans);
        }
        return;
    }

void findLeaf(Node *root,vector<int>&ans)
    {
        if(root==NULL)
        {
            return;
        }
        if(root->left==NULL && root->right==NULL)
        {
            ans.push_back(root->data);
            return;
        }
        findLeaf(root->left,ans);
        findLeaf(root->right,ans);
    }

void findRight(Node *root,vector<int>&ans)
    {
        if(root==NULL){
            return;
        }
        if(root->left==NULL && root->right==NULL)
        {
            return;
        }
        findRight(root->right,ans);
        if(root->right==NULL)
        {
            findRight(root->left,ans);
        }
        ans.push_back(root->data); //add at last as in reverse
        return;
}

//left + leaf + reverse right
//for left, keep going left, if no left then take right, if no left and right, simply return
// for right, keep going right, if no right then take left, it no right and left return
vector<int> boundaryTraversal(Node *root)
    {
        vector<int>ans;
        if(root==NULL)
        {
            return ans;
        }
        ans.push_back(root->data);
        findLeft(root->left,ans);
        findLeaf(root->left,ans);
        findRight(root->right,ans);
        return ans;
    }
```

## Top view of BT:

- push back the first node (node of first row) of each column in the vertical order traversal in a vector
- return that vector

- to make it simpler, just add the node in the map if the column is not present in the map otherwise leave, then for each col, print that node simply. use `map of int, int`

```cpp
vector<int> topView(Node *root) {
    vector<int> ans;
    if(!root) return ans;
    //for storing nodes within same column, [0] -> all nodes of 0 column and stored as {row, node},later we will sort this to get the min row first, this way we will be accessing row ka level wise

    map<int, int> mp;
    //queue structure -> {{row, col}, TreeNode}
    queue<pair<pair<int, int>, Node*>> q;
    q.push({{0, 0}, root});
    while(!q.empty()) {
        int row = q.front().first.first;
        int col = q.front().first.second;
        Node* node = q.front().second;
        q.pop();
        int data = node -> data;
        if(!mp.count(col)) mp[col] = node -> data;
        if(node -> left) q.push({{row + 1, col - 1}, node -> left});
        if(node -> right) q.push({{row + 1, col + 1}, node -> right});
    }
    for(auto it: mp) {
        // vector<pair<int, int>> temp = it.second;
        //sorting this vector to get the min row first, and min node at same col first
        // sort(temp.begin(), temp.end());
        ans.push_back(it.second);
    }
    return ans;
    }
```

## Bottom view of BT

- now in the same line, we will be dealing with the last entered value in the map of values for that column, coz we want the last row of each vertical line

- so in line number: 255, just change it to `mp[col] = node -> data` unconditionally, now we will always be updating it with the last entered value for each col or vertical line

## Right/Left view of BT

```cpp
vector<int> rightSideView(TreeNode* root) {
    vector<int> ans;
    if(!root) return ans;
    queue<TreeNode*> q;
    q.push(root);
    while(!q.empty()) {
        int n = q.size(); //same concept from zig zag, take the size of each level prior only
        vector<int> level;
        for(int i = 0; i < n; i++) {
            TreeNode* node = q.front();
            q.pop();
            if(node -> left) q.push(node -> left);
            if(node -> right) q.push(node -> right);
            level.push_back(node -> val);
        }
        if(!level.empty()) ans.push_back(level.back()); //for left take the front or first element
    }
    return ans;
}
```

## Root to Leaf / Node path in a BT

- no explanation is needed its pretty straightforward
- Soln link: https://leetcode.com/problems/binary-tree-paths/submissions/2059486583/

```cpp
void findPath(TreeNode* node, vector<string>& ans, string temp) {
    temp += to_string(node->val);  // Add the current node value to the path
    if (node->left) findPath(node->left, ans, temp + "->");  // Traverse left
    if (node->right) findPath(node->right, ans, temp + "->"); // Traverse right
    if (!node->left && !node->right) ans.push_back(temp);  // Add path if leaf node
}

vector<string> binaryTreePaths(TreeNode* root) {
    vector<string> ans;
    if (root) findPath(root, ans, "");  // Start traversal from the root
    return ans;
}
```

## LCA of a BT

- First method is to calculate the paths to the provided nodes using above algorithm (store in an array and return when node (instead of leaf) found)
- Compare both paths and return the farthest Node common in both paths
- This approach has time and space complexity of $${O(2*N)}$$

### Second appraoch

- Traverse to each node using DFS
- Below node = root
- If you land at a matched node (node -> val == required_node -> val), return the node otherwise for every other node return null
- At a node, if both left and right function calls that is to node -> left and node -> right, return a non null value, that means the node is the LCA
- if one of the left or right returns a value, return that value to above calls
- and if the node we reached is itself the required_node, return the node
- Here's the code for better understanding:

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root -> val == p -> val || root -> val == q -> val) return root; // root matched with one of the required_nodes
    TreeNode* f = lowestCommonAncestor(root -> left, p, q);
    TreeNode* s = lowestCommonAncestor(root -> right, p, q);
    if (f && s) return root; //both matched, return root
    //return one of them if matched
    if(f && !s) return f;
    if(!f && s) return s;

    // return null if none matched
    return nullptr;
}
```

## 4/10/2026

## Max width of a BT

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
class Solution {
public:
    int widthOfBinaryTree(TreeNode* root) {

        // idea is to store index of each node in the tree
        // index is level ordered here
        // for left, index becomes 2 * i + 1, for right it becomes 2 * i + 2; for 0 based indexing
        // also change all indices to index - min_level_index that is index - q.front().second which will make starting as 0 and other as 1, 2, 3 etc, so that next level nodes start from 1 only and there is no overflow while calculating indices as we are doubling + 1 index at each level

        // calculate l - f + 1 finally for a level, where l = last node of the level and f = first node of the level;



        int res = 0;

        //last - first + 1;


        queue<pair<TreeNode*, int>> q;
        q.push({root, 1});
        // int res = 0;
        // int mini = 1;

        while(!q.empty()) {
            int n = q.size();
            int f, l, i = 0;
            int mini = q.front().second; // take the minimum of the level so that next index starts from 0;
            // int tmini = INT_MAX;
            while(i < n) {
                auto p = q.front();
                q.pop();
                auto node = p.first;
                int ind = p.second - mini;
                // tmini = min(tmini, ind);
                if(node -> left) q.push({node -> left, (long long)2 * ind + 1});
                if(node -> right) q.push({node -> right, (long long)2 * ind + 2});
                if(i == 0) f = ind;
                if(i == n - 1) l = ind;
                i++;
            }
            res = max(res, l - f + 1);
            // mini = tmini;
        }

        return res;

    }
};
```

## All nodes at distance K

```cpp
class Solution {
public:
    vector<int> distanceK(TreeNode* root, TreeNode* target, int k) {
        // Idea is to store the parent nodes of each node so that we also have a pointer that points backward,now start from the target node and perform a bfs (like we do in a graph), [store {node, distance}] store the nodes found at k distance

        // use a map to store the parent of the nodes

        // also maintain a vis array to not loop between nodes


        unordered_map<Node*, Node*> par;

        queue<Node*> q;
        q.push(root);

        // store parents using bfs
        while(!q.empty()) {
            auto node = q.front();
            q.pop();

            auto l = node -> left;
            auto r = node -> right;

            if(l) {
                q.push(l);
                par[l] = node;
            }

            if(r) {
                q.push(r);
                par[r] = node;
            }
        }

        vector<int> res, vis(501);

        queue<pair<Node*, int>> qp;
        vis[target -> val] = 1;

        // start bfs from target equivalent to source in a graph
        // go to all possible directions(parent, left and right with dist + 1)
        qp.push({target, 0});
        while(!qp.empty()) {
            auto node = qp.front().first;
            int dist = qp.front().second;
            qp.pop();

            if(dist == k) {
                res.push_back(node -> val);
            }

            if(par.count(node) > 0) {
                auto p = par[node];
                if(!vis[p -> val]) {
                    qp.push({par[node], dist + 1});
                    vis[p -> val] = 1;
                }
            }
            auto l = node -> left;
            auto r = node -> right;
            if(l) {
                if(!vis[l -> val]) {
                    qp.push({l, dist + 1});
                    vis[l -> val] = 1;
                }
            }
            if(r) {
                if(!vis[r -> val]) {
                    qp.push({r, dist + 1});
                    vis[r -> val] = 1;
                }
            }

        }

        return res;
    }
};
```

## Count all nodes in a complete binary tree

- to be done in less than O(n) time

```cpp
class Solution {
    int leftHeight(TreeNode* root) {
        int res = 0;
        while(root) {
            res++;
            root = root -> left;
        }
        return res;
    }

    int rightHeight(TreeNode* root) {
        int res = 0;
        while(root) {
            res++;
            root = root -> right;
        }
        return res;
    }
public:
    int countNodes(TreeNode* root) {
        // First we need to calculate in less than O(N)

        // Idea is that we calculate heights of subtrees and see accordingly if our subtree is a completely complete (all nodes filled) binary tree

        // To check if its completely complete. we see if our left height (go till the end from left) and right height (go till the end from right) are equal at a particular node, so we need to calculate lh and rh at each node in O(log(remaining nodes)) time

        // If yes, its a complete complete BT and we simply return 2 power (left or right height) + 1 without actually traversing all nodes but left and right boudnary; that is the formula for total nodes in a complete binary tree

        // If not, we go to the left subtree and right subtree again by returning 1 + same_fun(root -> left) + same_fun(root -> right)
        // These left and right would be subtrees again where above rules apply

        // TC: O(logN) at max for nodes and calculation of height per node = O(logN), so in total TC is O(logN squared); and SC for aux stack space = O(logN)

        if(!root) return 0;
        int lh = leftHeight(root);
        // heights matched, return 2 power height - 1 nodes
        if(lh == rightHeight(root)) return (1 << lh) - 1;

        // if not return 1 + same thing for left subtree + same thing for right subtree
        return 1 + countNodes(root -> left) + countNodes(root -> right);


    }
};
```

## Flatten Binary Tree

- in pre-order traversal fashion

```cpp
class Solution {

    // Detach left subtree, attach to right, attach original right subtree at the right end of the left subtree
public:
    void flatten(TreeNode* root) {
        if(!root) return;
        if(!root -> left) {
            flatten(root -> right);
            return;
        }
        TreeNode* dummy = root -> right;
        root -> right = nullptr;
        root -> right = root -> left;
        root -> left = nullptr;
        TreeNode *p = root;
        while(p -> right) {
            p = p -> right;
        }
        p -> right = dummy;
        flatten(root -> right);
        return;
    }
};
```

## Requirements needed to create a unique Binary Tree

- We cannot create a unique BT only using pre and post order traversals
- We can create a BT with inorder + preorder; inorder + postorder however

## Construct a BT using inorder + preorder traversals

```cpp
class Solution {
    // Idea is that first element of preorder is the root (as preorder goes like root, left ,right)
    // We find that root's position in the inorder traversal using a hash-map storing root-> val mapping to corresponding index
    // Then whatever there is in that index's left is the inorder traversal of the left subtree and on right is same for right subtree
    // the root + 1 is the root of the left subtree in pre-order, and root + numsleft(no. of nodes in inorder before root) + 1 is the pre-order of right subtree
    // So now we have subtree traversals of left and right, we have broken down to smaller sub-problem
    // we do the same recursive calls again by updating starting and ending positions

    private:
    TreeNode *build(vector<int>&preoder, int is, int ie, int ps, int pe,  unordered_map <int, int> &hm) {
        if(pe < ps || ie < is) return NULL;
        int index = hm[preoder[ps]];
        int numsLeft = index - is;
        TreeNode *root = new TreeNode(preoder[ps]);
        // cout << preoder[ps] << " ";
        root -> left = build(preoder, is, index - 1, ps + 1, ps + numsLeft, hm);
        root -> right = build(preoder, index + 1, ie, ps + numsLeft + 1, pe, hm);
        return root;
    }


public:
    TreeNode* buildTree(vector<int>& preoder, vector<int>& inorder) {
        if(inorder.size() != preoder.size()) return NULL;

        int pe = preoder.size() - 1;
        unordered_map <int, int> hm;
        for (int i = 0; i <= pe; i++) {
            hm[inorder[i]] = i;
        }
        // for (int i : preoder) cout << i << " ";
        // cout << endl;
        return build(preoder, 0, pe, 0, pe, hm);
    }
};
```

## Construct BT from inorder+postorder traversals

- last node is the root in postorder
- find that node in inorder
- (index - inorder_start) are the number of nodes in left subtree
- (index_end - index) are the number of nodes in the right subtree
- new postorder would be (for right); pe - 1, ps - nums_left - 1;
- for left would be, pe - numsleft, etc, etc
- you can deduce then
- use this example: inorder ={40, 20, 50, 10 ,60, 30}; postorder = {40, 50, 20, 60, 30, 10};

```cpp
class Solution {
    public:
    TreeNode *build(vector<int>&postorder, int is, int ie, int ps, int pe,  unordered_map <int, int> &hm) {
        if(pe < ps || ie < is) return NULL;
        int index = hm[postorder[pe]];
        int numsLeft = index - is;
        TreeNode *root = new TreeNode(postorder[pe]);
        root -> left = build(postorder, is, index - 1, ps, ps + numsLeft - 1, hm);
        root -> right = build(postorder, index + 1, ie, ps + numsLeft, pe - 1, hm);
        return root;
    }


public:
    TreeNode* buildTree(vector<int>& inorder, vector<int>& postorder) {
        if(inorder.size() != postorder.size()) return NULL;

        int pe = postorder.size() - 1;
        unordered_map <int, int> hm;
        for (int i = 0; i <= pe; i++) {
            hm[inorder[i]] = i;
        }
        return build(postorder, 0, pe, 0, pe, hm);
    }
};
```

## Serialise / Deserialise a Binary Tree

```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode(int x) : val(x), left(NULL), right(NULL) {}
 * };
 */
class Codec {
    // Idea is:

    // During serialisation
    // Do level order traversal
    // For a node, convert the value to a string, add it to res and insert a comma
    // For a nullptr, add a # to the string

    // During de-serialisation:
    // Traverse until you reach a comma
    // form the number
    // insert to vector

    // start with first integer
    // push into queue
    // create a node for the queue,
    // take next two digits
    // for # add nullptr
    // for value, add node and add in queue
public:

    // Encodes a tree to a single string.
    string serialize(TreeNode* root) {
        if(!root) return "#,";

        string res = "";
        queue<TreeNode*> q;
        res += to_string(root -> val);
        res.push_back(',');
        q.push(root);

        while(!q.empty()) {
            auto node = q.front();
            q.pop();

            // string temp = to_string(node -> val);
            // temp.push_back(',');
            // res += temp;

            auto l = node -> left;
            if(!l) {
                res += "#,";
            } else {
                q.push(l);
                string temp = to_string(l -> val);
                temp.push_back(',');
                res += temp;
            }

            auto r = node -> right;
            if(!r) {
                res += "#,";
            } else {
                q.push(r);
                string temp = to_string(r -> val);
                temp.push_back(',');
                res += temp;
            }
        }

        cout << res << endl;
        return res;

    }

    // Decodes your encoded data to tree.
    TreeNode* deserialize(string data) {
        if(data == "#,") return nullptr;

        vector<int> nums;
        //convert string digits and # to numbers and store in a vector

        int i = 0;
        int n = data.length();

        while(i < n) {
            if(data[i] == '#') {
                nums.push_back(INT_MAX);
                i += 2;
            } else {
                int num = 0;
                int neg = false;
                if(data[i] == '-') {
                    neg = true;
                    i++;
                }
                while(data[i] != ',') {
                    num = num * 10 + (data[i] - 48);
                    i++;
                }
                if(neg) num *= -1;
                nums.push_back(num);
                i++;
            }
        }

        queue<TreeNode*> q;
        i = 1;
        auto root = new TreeNode(nums[0]);
        q.push(root);

        while(!q.empty()) {
            auto node = q.front();
            // auto node = new TreeNode(num);
            q.pop();

            // attach left if exists
            if(nums[i] != INT_MAX) {
                auto l = new TreeNode(nums[i]);
                node -> left = l;
                q.push(l);
            } else {
                node -> left = nullptr;
            }

            i++;
            //attach right node
            if(nums[i] != INT_MAX) {
                auto r = new TreeNode(nums[i]);
                node -> right = r;
                q.push(r);
            } else {
                node -> right = nullptr;
            }

            i++;
            // move to next item
        }

        return root;


    }
};

// Your Codec object will be instantiated and called as such:
// Codec ser, deser;
// TreeNode* ans = deser.deserialize(ser.serialize(root));
```

## Morris Inorder and Preorder Traversal

- why: normal traversals take O(n) time and O(n) space while morris takes nearly O(n) and constant space
- uses a concept called `Threaded Binary Tree`
- watch vdos best for revision

```cpp

```
