# 目录
- [哈希表(hash table)](#哈希表)
- [字符串(string)](#字符串)
- [动态数组(vector)](#动态数组)
- [常用常数](#常用常数)
- [栈(stack)](#栈)
- [堆(heap)](#堆)
- [数组(array)](#数组)
- [指针与引用](#指针与引用)
- [排序](#排序)
- [队列(queue)](#队列)
- [双端队列(deque)](#双端队列)

# 哈希表
**hash table**
### unordered_map
创建：
``` cpp
#include <unordered_map>

unordered_map<string,int> mp; //string是key，int是value
```

初始化：
``` cpp
unordered_map<string,int> mp{
	{"Tom" , 10} , {"Alice" , 20} , {"Jack" , 30}
};
```

插入/修改：
``` cpp
mp["Tom"] = 95;
```

判断key是否存在：
``` cpp
if (mp.find("Tom") != mp.end())
{
	cout << "exist" << endl;
}
```

删除：
``` cpp
mp.erase("Tom")
```

遍历：
``` cpp
for (auto& p : mp)
{
	cout << p.first << ":" << p.second << endl;
	// 此处p.first是key，p.second是value
}
```

获取大小:
``` cpp
mp.size();
```

检查是否为空：
``` cpp
mp.empty();
```

安全读取：
``` cpp
mp.at(key)
// 如果key不存在会直接报错。如果是mp[key]，不存在会自动创建key为0。
```

### unordered_set
创建:
``` cpp
#include <unordered_set>

unordered_set<int> st;
unordered_set<int> st = {1,2,3,4};
unordered_set<string> words;
```

插入元素：
``` cpp
unordered_set<int> st;

st.insert(1);
st.insert(2);
st.insert(3);
// 重复插入不会报错，但只有一个
```

判断元素是否存在：
``` cpp
if (st.find(2) != st.end()) {
    cout << "Found";
}

if (st.find(5) == st.end()) {
    cout << "Not Found";
}
```

删除元素：
``` cpp
st.erase(2);
```

获取元素个数：
``` cpp
unordered_set<int> st = {1,2,3};

cout << st.size(); // 3
```

判断是否为空：
``` cpp
st.empty();
```

清空：
``` cpp
st.clear();
```

遍历：
``` cpp
for (int x : st) {
    cout << x << " ";
}
```

转换为vector：
``` cpp
vector<int> nums(st.begin(), st.end());
```

# 字符串
**string**

创建：
``` cpp
#include <string>

string s = "hello";

char c = s.back(); // 最后一位
```

修改字符：
``` cpp
s[0] = 'H'; // 注意用单引号是字符，双引号是字符串
```

获取长度：
``` cpp
s.length();
s.size();
```

拼接字符串：
``` cpp
string a = "hello";
string b = "world";
string c = a + b;
c = a + " " + b; //添加空格
```

遍历字符串：
``` cpp
for (int i = 0; i < s.length(); i++)
{
	cout << s[i] << endl;
}

for (char c : s)
{
	cout << c << endl;
}
```

添加/删除字符：
``` cpp
s.push_back('a');
s.pop_back();

s.erase(0, i); // 下标0开始删除i个字符
```

检查是否为空：
``` cpp
s.empty();
```

清空字符串：
``` cpp
s.clear();
```

取子串：
``` cpp
string s = "abcdef";
cout << s.substr(2,3); // 从下标2开始，长度3。会得到cde
```

查找字符串：
``` cpp
if (s.find("abc") != string::npos); // 说明找到了
```

替换：
``` cpp
string s = "hello";
s.replace(1,2,"xx"); // 从下标1开始，长度2。得到hxxlo
```

反转字符串：
``` cpp
reverse(s.begin(), s.end());
```

排序字符串：
``` cpp
sort(s.begin(), s.end()); // 从小到大
sort(nums.begin(), nums.end(), greater<int>()); // 从大到小
```

字符串转数字：
``` cpp
int num = stoi(s);
```

# 动态数组
**vector**

创建&初始化：
``` cpp
vector<int> v;
vector<int> v(5); //初始化长度，数值默认为0
vector<int> v(5,7); //初始化长度和数值
vector<int> v = {1,2,3,4};
vector<pair<int,int>> v(5); //初始化为[(0,0), (0,0), (0,0), (0,0), (0,0)]
vector<vector<int>> dp(n, vector<int>(m, 0)); //二维数组
```

长度：
``` cpp
v.size();
```

尾部添加/删除：
``` cpp
v.push_back();
v.pop_back();
```

访问元素：
``` cpp
v[i];
v.at(i);
v.front();
v.back();
```

修改元素：
``` cpp
v[2] = 100;
```

遍历：
``` cpp
// 普通
for(int i = 0; i < v.size(); i++){cout << v[i];}

// 范围for
for(int x:v){cout << x;}

// 如果要修改，需要加&
for(int& x:v){x++;}
```

清空：
``` cpp
v.clear();
```

判空：
``` cpp
if(v.empty());
```

插入：
``` cpp
v.insert(v.begin(), 1); // 往开头插一个数
v.insert(v.begin()+2, 100); // 位置，数值，获得 1 2 100 3 4
v.insert(v.begin(), 5, 1); // 位置，个数，数值

vector<int> left = preorderTraversal(root->left);
result.insert(result.end(), left.begin(), left.end()); // 插入数组
```

删除：
``` cpp
v.erase(v.begin()+2); // 删除一个
v.erase(v.begin()+1, v.begin()+4); //删除一些，注意是左闭右开:[1,4)
```

排序：
``` cpp
sort(v.begin(), v.end()); // 升序
sort(v.begin(), v.end(), greater<int>()); // 降序
```

自定义排序：
``` cpp
sort(nums.begin(), nums.end(), [](const auto& a, const auto& b) {
    return a[0] < b[0];
});
```

反转：
``` cpp
reverse(v.begin(), v.end());
```

查找：
``` cpp
auto it = find(v.begin(), v.end(), 5); // 5是target
if(it != v.end()) {
	// 说明找到了
	int position = it - v.begin();
}
```

求和：
``` cpp
sum = accumulate(nums.begin(), nums.end(), 0);
```

找最大/小元素：
``` cpp
int maxVal = *max_element(nums.begin(), nums.end());
int minVal = *min_element(nums.begin(), nums.end());
```

# 常用常数
**const**

整数范围：
``` cpp
#include <climits>

INT_MAX      // 2147483647
INT_MIN      // -2147483648

LONG_MAX
LONG_MIN

LLONG_MAX
LLONG_MIN
```

浮点范围：
``` cpp
#include <cfloat>

DBL_MAX
DBL_MIN

FLT_MAX
FLT_MIN
```

无穷大：
``` cpp
const int INF = 1e9;
const long long INF = 1e18;
```

数学常数：
``` cpp
#include <cmath>

M_PI      // π
M_E       // e
```

空指针：
``` cpp
nullptr // 不要用NULL
```

# 栈
**stack**

创建：
``` cpp
#include <stack>

stack<int> st;
stack<char> st;
stack<pair<int,int>> st;
```

出入栈：
``` cpp
st.push(x);
st.push({3,4});
st.pop();
```

查看栈顶：
``` cpp
x = st.top(); 

// 注意.top()返回的是引用，可以修改例如 st.top += 1;
```

判空：
``` cpp
st.empty();
```

元素个数：
``` cpp
st.size();
```

# 堆
**heap**

创建大根堆：
``` cpp
priority_queue<int> pq; // 堆顶是最大值
```

创建小根堆：
``` cpp
priority_queue<
	int,
	vector<int>,
	greater<int>
> pq;
```

加入元素：
``` cpp
pq.push(x);
```

查看堆顶：
``` cpp
pq.top();
```

删除堆顶：
``` cpp
pq.pop();
```

判空：
``` cpp
pq.empty();
```

判断大小：
``` cpp
pq.size();
```

存pair：
``` cpp
priority_queue<pair<int,int>> pq; // 先比较第一位，在比较第二位
pq.push({5,2});
```

取：
``` cpp
pq.top().first
pq.top().second
```


# 数组
**array**

初始化
``` cpp
array<int, 4> a{1, 2, 3, 4}; // 类型+长度
array<int, 4> a{}; // 初始化为0
```

访问元素
``` cpp
a[100];     // 越界行为未定义
a.at(100);  // 会进行边界检查，越界抛出异常

// 获取第一个和最后一个
a.front();
a.back();
```

获取长度
``` cpp
a.size();
```

遍历
``` cpp
for (size_t i = 0; i < a.size(); ++i) {
    cout << a[i] << endl;
}

// Range-based for
for (int x : a) {
    cout << x << endl;
}

// 如果需要修改元素
for (int& x : a) {
    x *= 2;
}

// 如果元素比较大又不想复制
for (const auto& x : a) {
    cout << x << endl;
}
```

注：`array` 长度固定，`vector` 长度可以动态变化。

# 指针与引用

## Pointer（指针）

指针存储的是**另一个变量的地址**。
```cpp
int x = 10;
int* p = &x;
```

指针可以重新指向另一个对象：
```cpp
int x = 10;
int y = 20;

int* p = &x;
p = &y;
```

注意区别：
```cpp
p = &y;   // 修改 p 的指向

*p = 30;  // 修改 p 指向的对象
```

指针可以不指向任何对象：
```cpp
int* p = nullptr;
```

## Reference（引用）

引用可以理解成一个变量的**别名**。
```cpp
int x = 10;
int& r = x; // r = 20 -> x = 20
```

Reference 不能改变引用对象
```cpp
int x = 10;
int y = 20;

int& r = x;

r = y; // 这里不是r改为引用y。而是x = r = y
```

所以 reference 一旦绑定到一个对象，就不能重新绑定。

## `&` 的两种含义

### 声明 Reference

当 `&` 出现在**类型声明**中：
```cpp
int& r = x; // r是一个reference
const vec4& v; // v是vec4一个对象的const reference（一般放在函数里）
```

### 获取地址

当 `&` 用在一个已经存在的变量前：
```cpp
&x // 获取x的地址。
```

例如：
```cpp
int x = 10;
int* p = &x;
```

---

## `*` 的两种含义

### 声明 Pointer

当 `*` 出现在**类型声明**中：
```cpp
int* p; // p是一个 pointer。
```

### Dereference（解引用）

当 `*` 用在一个 pointer 前：
```cpp
*p // 访问这个 pointer 指向的对象。
```

例如：
```cpp
int x = 10;
int* p = &x;

*p = 20; // x == 20;
```

# 排序

升序
``` cpp
#include <algorithm>
#include <vector>

std::vector<int> nums = {5, 2, 8, 1, 3};

std::sort(nums.begin(), nums.end()); // 复杂度为O(nlog(n))
```

降序
``` cpp
#include <functional>

std::sort(nums.begin(), nums.end(), std::greater<int>());
```

lambda法：
``` cpp
std::sort(nums.begin(), nums.end(),
    [](int a, int b) {
        return a > b;
    }
);
```

# 队列
**queue**

创建队列
``` cpp
queue<int> q;
```

加入元素
``` cpp
q.push(10);
```

删除头部元素
``` cpp
q.pop();
```

查看头部元素
```cpp
q.front();
```

查看队尾元素
``` cpp
q.back();
```

判断是否为空
``` cpp
q.empty();
```

队列中元素数量
``` cpp
q.size();
```

# 双端队列
**deque**

两端都可以操作
``` cpp
#include <deque>
using namespace std;

deque<int> dq;

dq.push_back(10);   // 尾部加入
dq.push_back(20);

dq.push_front(5);   // 头部加入

// 现在：5 10 20

dq.pop_back();      // 删除尾部
dq.pop_front();     // 删除头部
```

可以访问头部/尾部/随机访问
``` cpp
deque<int> dq = {10, 20, 30};

cout << dq[0];      // 10
cout << dq[1];      // 20
cout << dq.front(); // 10
cout << dq.back();  // 30
```

