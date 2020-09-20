# Problem Solving Study

### log

| date  | problem  | code | notes | review |
|---|---|---|---|---|
| 20/Sep  | Round C 2020 - StableWall  | [StableWall.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_C/2_StableWall/StableWall.cpp) | '=' and '==' mistakes | far way to go |
| 19/Sep  | Round C 2020 - Countdown  | [Countdown.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_C/1_Countdown/Countdown.cpp) | exception handling |  |
| 17/Sep  | Round B 2020 - Wandering Robot  | [WanderingRobot.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_B/4_WanderingRobot/WanderingRobot.cpp) | floating point accuracy, exception handling |  |
| 16/Sep  | Round B 2020 - Wandering Robot  | []() | large number handling, probability | read analysis section |
| 14/Sep  | Round B 2020 - Bike Tour, Bus Routes, Robot Path Decoding  | [RobotPathDecoding.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_B/3_RobotPathDecoding/RobotPathDecoding.cpp) | numeric overflow, problem spec misunderstanding, empty stack RTE | 3 probs in 2H.. good |
| 13/Sep  | [Round A 2020 - Bundling](https://codingcompetitions.withgoogle.com/kickstart/round/000000000019ffc7/00000000001d3ff3#analysis) | [4_Bundling_trie.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_A/4_Bundling_trie.cpp) | [assignment and function call, reference](), [trie memory optimization]() | Code this again from scratch later |
| 10/Sep  | [Round A 2020 - Bundling](https://codingcompetitions.withgoogle.com/kickstart/round/000000000019ffc7/00000000001d3ff3#analysis) |  |  | skimmed through top submissions  |
| 9/Sep  | [Round A 2020 - Bundling](https://codingcompetitions.withgoogle.com/kickstart/round/000000000019ffc7/00000000001d3ff3#analysis) |[4_Bundling_trie_mle.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_A/4_Bundling_trie_mle.cpp) | [trie]() | memory limit exceeded  |
| 7/Sep  | [Round A 2020 - Bundling](https://codingcompetitions.withgoogle.com/kickstart/round/000000000019ffc7/00000000001d3ff3#analysis) | | [prefix](), [hashmap](), [string]() |   |
| 6/Sep  | [Round A 2020 - Workout](https://codingcompetitions.withgoogle.com/kickstart/round/000000000019ffc7/00000000001d3f5b#problem) |[3_Workout_bs.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_A/3_Workout_bs.cpp) | [binary search index]() |   |
| 3/Sep  | [Round A 2020 - Workout](https://codingcompetitions.withgoogle.com/kickstart/round/000000000019ffc7/00000000001d3f5b#problem)   |[3_Workout_binary.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_A/3_Workout_binary.cpp) | incomplete  |   |
| 2/Sep  | [Round A 2020 - Plates](https://codingcompetitions.withgoogle.com/kickstart/round/000000000019ffc7)   |[2_Plates_dp.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_A/2_Plates_dp.cpp) | [DP](), [Knapsack]()  |   |
| 1/Sep  | [Round A 2020 - Plates](https://codingcompetitions.withgoogle.com/kickstart/round/000000000019ffc7)   |[2_Plates_bf.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_A/2_Plates_bf.cpp) | [brute force](), [recursion]() |   |
| 31/Aug | [Round A 2020 - Allocation](https://codingcompetitions.withgoogle.com/kickstart/round/000000000019ffc7/00000000001d3f56) | [1_Allocation.cpp](https://github.com/bellwest/ProblemSolvingStudy/blob/master/KickStart/2020/Round_A/1_Allocation.cpp) | [count sort](), [greedy algorithm]() | ✓ |
||||||


## CheatSheets
### C++
#### Data structures
##### Linked list
##### Dynamic array
##### Map
#### trie
in general bst, to search a string, it needs O(MlgN), but by using trie, it can be done in O(M)
```cpp
struct TrieNode {
    vector<TrieNode*> children;
    int cnt;
    int len;
    
    int toInt(char c) {
        return (int)(c - 'A');
    }
    
    void insert(const string& str) {
        if (str == "") {
            cnt++;
            return;
        }
        int idx = toInt(str[0]);
        if (!children[idx])
            children[idx] = new TrieNode(len+1);
        children[idx]->insert(str.substr(1));
    }
    
    TrieNode(const int len): len(len), cnt(0) {
        children = *(new vector<TrieNode*>(ALPHABETS));
    }
    ~TrieNode() {
        for (int i=0; i<ALPHABETS; i++) {
            if (children[i]) delete children[i];
        }
    }
    int dfs() { // returns remaining
        for (int i=0; i<ALPHABETS; i++) {
            if (children[i]) {
                cnt += children[i]->dfs();
            }
        }
        score += (cnt / K) * len;
        return cnt % K;
    }
};

struct Trie {
    TrieNode* head;
    void insert(const string& str) {
        head->insert(str);
    }
    Trie() {
        head = new TrieNode(0);
    }
    ~Trie() {
        delete head;
    }
    void dfs() {
        head->dfs();
        return;
    }
};
```
#### Algorithms
##### std::find
    int search(vector<int>& nums, int target) {
        auto i = find(nums.begin(), nums.end(), target);
        return i == nums.end() ? -1 : i - nums.begin();
    }
- type of target needs operator==
- O(n)


### Python
#### Data structures
##### Linked list
##### Dynamic array
##### Map
##### Priority Queue
```cpp
#include <queue>
...
int main() {
    std::priority_queue<int> q;
    for (int n : {1,8,5,6,3,4,0,9,7,2}) q.push(n);
    print_queue(q);
...
```
output
```
9 8 7 6 5 4 3 2 1 0 
```
lookup for largest(by default) element : O(1)
insertion / extraction : O(log(n))

## Algorithmic Problem Solving Strategies
### Book1
### Book2

## LeetCode
### top_interview_questions
#### search-in-rotated-sorted-array (https://leetcode.com/problems/search-in-rotated-sorted-array/)
```cpp
    int search(vector<int>& nums, int target) {
        int size = nums.size();
        int left = 0, right = nums.size() - 1;
        while (left < right) {
            int mid = (left + right) / 2;
            if (nums[mid] > nums[right]) left = mid + 1;
            else right = mid;
        }
        int rot = left;
        left = 0, right = size - 1;
        while (left <= right) {
            int idx = (left + right) / 2;
            int rotIdx = (idx + rot) % size;
            if (nums[rotIdx] == target) return rotIdx;
            if (nums[rotIdx] < target) left = idx + 1;
            else right = idx - 1;
        }
        return -1;
    }
```
- how to binary search
1. lo = mid + 1 / hi = mid
2. while (lo < hi)
3. update mid right before next iteration
```cpp
    while (lo < hi) {
        k_sum = 0;
        for (int i=0; i<N-1; i++) {
            k_sum += ((d_arr[i] / d_opt) + (d_arr[i] % d_opt == 0 ? 0 : 1) - 1);
        }
        if (k_sum > K) {
            lo = d_opt + 1;
        } else {
            hi = d_opt;
        }
        d_opt = (lo + hi) / 2;
    }
```
- how to adjust index properly
```cpp
    int search(vector<int>& nums, int target) {
        auto i = find(nums.begin(), nums.end(), target);
        return i == nums.end() ? -1 : i - nums.begin();
    }
```
- how to use std::find
