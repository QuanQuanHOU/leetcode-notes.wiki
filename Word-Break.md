暴力算法（超时）：
```c++
class Solution {
    int maxlen = 0;
    bool res = false;
    void DFS(const string &s,const int &begin,const vector<string>& wordDict){
        if(res) return;
        if(begin >= s.length())
            res = true;
        else{
            for(int end = maxlen + begin - 1;end >= begin ;end--){
                if(isWord(s.substr(begin,end-begin+1),wordDict)){
                    DFS(s,end+1,wordDict);
                }
            }
        }
    }
    bool isWord(const string &s,const vector<string>& wordDict){
        for(auto& word : wordDict)
            if(s == word)
                return true;
        return false;
    }
public:
    bool wordBreak(string s, vector<string>& wordDict) {
        for(int i = 0; i<wordDict.size();i++)
            if(wordDict[i].length() > maxlen)
                maxlen = wordDict[i].length();
        int begin = 0;
        DFS(s,begin,wordDict);
        return res;
    }
};
```
BFS:
```c++
class Solution {
public:
    bool wordBreak(string s, vector<string>& wordDict) {
        unordered_set<int> solved;
        queue<const char*> q;
        
        q.push(s.c_str());
        while (q.size()) {
            const char* str = q.front(); q.pop();
            for (auto& word : wordDict) {
                int thisLength = str + word.length() - s.c_str();
                if (solved.count(thisLength)) 
					continue;
                if (strncmp(str, word.c_str(), word.length())) 
					continue;
                const char *remaining = str + word.length();
                if (*remaining == '\0')  
					return true;
                solved.insert(thisLength);
                q.push(remaining);
            }   
        }
        
        return false;
    }
};
```
([参考网页](https://leetcode.com/problems/word-break/discuss/267755/C%2B%2B-100-timespace-with-BFS-%2B-memoization-(17-lines)))