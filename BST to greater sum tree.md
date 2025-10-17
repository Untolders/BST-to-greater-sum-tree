Given the root of a  BST with unique node values, transform it into greater sum tree where each node contains sum of all nodes greater than that node.

Examples:
```
Input: root = [11, 2, 29, 1, 7, 15, 40, N, N, N, N, N, N, 35, N]
      
Output: [119, 137, 75, 139, 130, 104, 0, N, N, N, N, N, N, 40, N]
Explanation: Every node is replaced with the sum of nodes greater than itself. 
```
```
Input: root = [2, 1, 6, N, N, 3, 7]
     
Output: [16, 18, 7, N, N, 13, 0]
Explanation: Every node is replaced with the sum of nodes greater than itself. 
```
Constraints :
1 ≤ node->data ≤ 3*104
1 ≤ number of nodes ≤ 3*104


```cpp
/*
class Node {
  public:
    int data;
    Node* left;
    Node* right;

    Node(int value) {
        data = value;
        left = nullptr;
        right = nullptr;
    }
};*/

class Solution {
 void solve2(Node* root,unordered_map<int,int>&mpp){
        
        
        if(root==nullptr){
            
            return;
        }
        
        
        solve2(root->left,mpp);
   
        root->data=mpp[root->data];
        
        solve2(root->right,mpp);
        
    }
    
   
   void solve(Node* root,vector<int>&ans){
       
       if(root==nullptr){
           
           return;
       }
       
       solve(root->left,ans);
       
       
       ans.push_back(root->data);
       
       solve(root->right,ans);
       
   }
   
  public:
    void transformTree(Node *root) {
  
  
  vector<int>ans;
   
   
   solve(root,ans);
   
   int n=ans.size();
   vector<int>presum(n,0);
   
   presum[n-1]=0;
   
   int sum=ans[n-1];
   for(int i=n-2;i>=0;i--){
      
      
      presum[i]=sum;
      
      sum=sum+ans[i];
      
   
   }
   
   
   unordered_map<int,int>mpp;
   
   for(int i=0;i<n;i++){
       
       mpp[ans[i]]=presum[i];
   }
   
   
   
   solve2(root,mpp);
   
   
   
   
   return ;
   
   
   
    }
};
```
