### 1. Implement a method that prints the last K lines of an input file using C++.

```c++
string L[K];
int lines = 0;
while (file.good()) {
    getline(file, L[lines % K]); // read file line by line
    ++lines;
}

// if less than K lines were read, print them all
int start, count;
if (lines < K) {
    start = 0;
    count = lines;
} else {
    start = lines % K;
    count = K;
}

for (int i = 0; i < count; ++i) {
    cout << L[(start + i) % K] << endl;
}
```

**Idea:** Let's define an array of size K and store in it the last K lines at any iteration while reading a given file line by line. We can do that by making this array cyclic. This means that when we read the K+1'th line we will store it at index 0, because line stored at this index is K+1'th last element. And so on...

### 2. Hash tables

If the number of elements, which we are going to store is small, then it's better to use std::map, which is implemented on search trees, because log(N), where N is small, is negligible.

For hash table

1. A good function required

2. A collision resolving method is also needed:
    * chaining (storing all elements with the same hash as a linked list)
    * probing (open-addressing):
        * _linear_ - try to store element at index as a hash, if it's occupied, go to the next one until the first free cell
        * _quadratic_ - the same as linear, but we are going to the next cell adding squares as steps (+1, +4, +9, ...)
        * _double-hashing_ (using another hash-function as a step)).

### 3. Inheritance in C++

Single inheritance:

* public

* private

* protected

Let's look to inheritance types in an example:

```c++
#include <iostream>
using namespace std;

class base
{
.... ... ....
};

class derived : access_specifier base
{
.... ... ....
};
```
Example of public, protected and private inheritance:

```c++
class base 
{
	public:
		int x;
	protected:
		int y;
	private:
		int z;
};

class publicDerived: public base
{
	// x is public
	// y is protected
	// z is not accessible from publicDerived
};

class protectedDerived: protected base
{
	// x is protected
	// y is protected
	// z is not accessible from protectedDerived
};

class privateDerived: private base
{
	// x is private
	// y is private
	// z is not accessible from privateDerived
}
```