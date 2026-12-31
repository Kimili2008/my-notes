
## Bitmask and bitwise operations
 & and 
 | or 
 ^ XOR
 ~ not
 << left shift
 \>> right shift 


if x is the power of 2
x & (x-1) == 0
note that this also holds for the case when x = 0
if we want to check if the nth bit is 0
x & (1 << k) == 0
if we want to toggle the kth bit
x ^ (1<<k) == 0
if we want to set the kth bit
x | (1<<k) == 0
Unset the kth bit
x & ~(1<<k) == 0


- Bitmask
Find the subset of the whole set
```C++
int x[2] = {10,20}
for (int mask = 0, mask < 4, mask++){
if ((mask ^ 0b01) == 0 ){
cout << x[1];}
elseif ((mask ^ 0b11) == 0){
cout << x[1] << x[0];}
}
```


## The Remainder Theorem
gcd (a,b) = gcd(b, a % b)
a = qb + r
if d1 divides  b and r, it divides a
if d1 divides a and b, it divides r.
So a, b  ; b, r have the same divisors
Hence they have the same greatest common divisors
## Fast input/output

Cin is by default tied to cout. This means whenever you input something, your program checks whether your buffer is empty or not.
If it's not empty, it prints and flushes the buffer. This makes sure all the hints for your input is outputed.
e.g.
```c++
int main(){
	cout << "man!!!";
	int k; cin >> k;
	//This cin automatically outputs the "man!!!"
}
```
Cin/out is system operations (very expensive)
so we should avoid using them too much in CP.

```c++
int main(){
	ios_base::sync_with_stdio(false);
	cin.tie(NULL); //This calls fast IO

}
```


```c++
int main(){
//vector: dynamic array
	vector <int> v1;
	vector <int> v2(10);
	int[] arr = {1,2,3,4,5};
	vector <int> v2(arr, arr+5);
	//example
	vector <int> vec;
	//push
	vec.pushback(10);
	vec.pushback(20);
	//insert
	vec.insert(vec.begin()+1,10);
	cout << vec.front << vec.back << endl;
	//iteration
	for (int num = 0, i < vec.size(), i++){
		cout << vec[i] << endl;
		
	}
	
	

}
```

### 以后怎么启动调试

1. 在 VS Code 打开整个 **`Competitive-Programming`** 文件夹。通用调试配置在这一层的 `.vscode` 里。
2. 打开要调试的 `.cpp`，点行号左边打一个**红色断点**。
3. 点右上角的小虫子 **Debug C/C++ File**。如果让你选编译器，选 **`clang++`**。
4. 把测试数据输到**弹出来的 Mac 终端**。停住后回到 VS Code，鼠标悬停在变量上，或在左侧 **Variables → Locals** 看值。

### 停住以后怎么操作

**红点**是你希望停的位置，**黄线**是下一条要执行的语句。

|按钮|作用|
|---|---|
|**Continue**|跑到下一个断点，或运行结束|
|**Step Over**|执行当前行，函数调用也一次跑完|
|**Step Into**|进入当前行调用的函数|
|**Step Out**|跑完当前函数，回到调用它的地方|

### 用背包代码练习

想看 `mask` 和 `i` 谁在变，就在**内层循环**里打断点，然后用 **Step Over**。这次的 bug 就是内层循环写了 `mask++`，导致 `i` 一直是 `0`。修成 `++i` 后，把断点放在**第 29 行的容量判断**，就能看到每个子集算完后的 `weightsum`。

竞赛里最实用的一招：**先手算一个小样例，再找变量第一次和预期对不上的地方。**


## Containers

### Vectors
```C++
#include <iostream>
#include <vector>
using namespace std;
int main(){
	vector<int> v1 = {1,2,3,4};
	cout << v1[1] << endl; // -> 2
	cout << v1.front() <<endl; // -> 1
	cout << v1.back() << endl; // - > 4
	cout << v1.size() << endl; // -> 4
	v1.pushback(9); // adds an element to the end
	cout << v1.capacity() << endl; // note that the capacity is the memory space used to hold the vector. It's stored in bytes. So if size is 9-16, then Capacity is always 16
	v1.popback(); //note that when you remove an element from the back, the capacity won't change, but the size will change.(the space taken in memory won't change)
	
	
	//iterating through the vector using an iterator
	
	vector<int> nums = {1,2,3,4,5};
	vector<int>::iterator iter;
	
	for (iter = nums.begin(); iter != nums.end(); iter++){
		cout << *iter << endl;
	}
	
	
}

```
## Iterators
- iterators are objects used to access elements of containers
```c++
int main(){
	vector<int> numbers = {1,2,3,4,5};
	//initialize an iterator
	vector<int>::iterator itr = numbers.begin();
	cout << "First element is "<< *itr << endl;
	// let the iterator and let it point to the last element
	itr = numbers.end()-1;
	cout << "Last element is" << *itr << endl;
	//C++ uses [begin, end) interval, so end is replaced by end-1 here.
}
```

C++ uses [begin, end) interval, so end is replaced by end-1 here.
To access the last element use rbegin() or end()-1
rend() is the reverse position of the end function

note that \*v.end() \*v.rbegin() is a very stupid idea

Iterators are a high abstraction of pointers and integers. They are not pointers.


- input iterators
```c++
file[x] = *it;
it == container.end()
it++
```
only able to increment and add(can't minus)
- output iterators
```c++
*it = file[x];
*it++;
```


- Forward iterators
//linked list
```c++
*it++;
file[x] = *it;
it = indexk;
```
- Bidirectional iterators
//doubly linked list
```c++
*it ++;
*it --;
file[x] = *it;
it = indexk
```
- Random Access iterators
// array / vector/ list in python
```c++
it = it+n;//random access

```

Abilities
Input ~ < forwad ~ < bidirectional ~ < random access ~
Abilities
Output ~
## List
- Doubly linked list
- normal linked list

## Queue
- double-ended queue(can push and pop from both sides)
- queue
- priority queue (heap) //heap is a binary tree (whose father nodes are larger than childs, and is a complete binary tree) 
The root must be the largest value.

## Set

- collections of unique elements that serve as keys.

## Map
- Set of pairs : {(k1 ; v1), (k2 ; v2), (k3, v3)}


## Tuple

```C++
#include <tuple>
int main(){
	tuple <int,string> person (1,"Kimi");
	cout << get<1>person << endl;
	get<1>person = "Jimmy";
	cout << get<1>person << endl;
	tuple <int,bool,long long, double> object;
	object = maketuple(2,true,1145,1145.14);
	
	
	
	tuple <int, int> numbers (1,2);
	int x,y;
	tie(x,y) = numbers;
	
	
}
```

