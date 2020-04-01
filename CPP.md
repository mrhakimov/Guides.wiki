## 1. Implement a method that prints the last K lines of an input file using C++.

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

## 2. Hash tables

If the number of elements, which we are going to store is small, then it's better to use std::map, which is implemented on search trees, because log(N), where N is small, is negligible.

For hash table

1. A good function required

2. A collision resolving method is also needed:
    * chaining (storing all elements with the same hash as a linked list)
    * probing (open-addressing):
        * _linear_ - try to store element at index as a hash, if it's occupied, go to the next one until the first free cell
        * _quadratic_ - the same as linear, but we are going to the next cell adding squares as steps (+1, +4, +9, ...)
        * _double-hashing_ (using another hash-function as a step)).

## 3. Inheritance in C++

**Single inheritance:**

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
So, let's look what happens:

```c++
public inheritance:     public -> public, protected -> protected
protected inheritance:  public -> protected, protected -> protected
private inheritance:    public -> private, protected -> private
```

**Multiple inheritance**

_**Input:**_

```c++
#include<iostream> 
using namespace std; 
  
class A 
{ 
public: 
  A()  { cout << "A's constructor called" << endl; } 
}; 
  
class B 
{ 
public: 
  B()  { cout << "B's constructor called" << endl; } 
}; 
  
class C: public B, public A  // Note the order 
{ 
public: 
  C()  { cout << "C's constructor called" << endl; } 
}; 
  
int main() 
{ 
    C c; 
    return 0; 
}
```

_**Output**_
```
B's constructor called
A's constructor called
C's constructor called
```
_**Input:**_

```c++
#include<iostream> 
using namespace std; 
class Person { 
   // Data members of person  
public: 
    Person(int x)  { cout << "Person::Person(int ) called" << endl;   } 
}; 
  
class Faculty : public Person { 
   // data members of Faculty 
public: 
    Faculty(int x):Person(x)   { 
       cout<<"Faculty::Faculty(int ) called"<< endl; 
    } 
}; 
  
class Student : public Person { 
   // data members of Student 
public: 
    Student(int x):Person(x) { 
        cout<<"Student::Student(int ) called"<< endl; 
    } 
}; 
  
class TA : public Faculty, public Student  { 
public: 
    TA(int x):Student(x), Faculty(x)   { 
        cout<<"TA::TA(int ) called"<< endl; 
    } 
}; 
  
int main()  { 
    TA ta1(30); 
}
```
_**Output:**_

```
Person::Person(int ) called
Faculty::Faculty(int ) called
Person::Person(int ) called
Student::Student(int ) called
TA::TA(int ) called
```

In the above program, constructor of ‘Person’ is called two times. Destructor of ‘Person’ will also be called two times when object ‘ta1’ is destructed. So object ‘ta1’ has two copies of all members of ‘Person’, this causes ambiguities. The solution to this problem is ‘virtual’ keyword. We make the classes ‘Faculty’ and ‘Student’ as virtual base classes to avoid two copies of ‘Person’ in ‘TA’ class. For example, consider the following program.

_**Input:**_
```c++
#include<iostream> 
using namespace std; 
class Person { 
public: 
    Person(int x)  { cout << "Person::Person(int ) called" << endl;   } 
    Person()     { cout << "Person::Person() called" << endl;   } 
}; 
  
class Faculty : virtual public Person { 
public: 
    Faculty(int x):Person(x)   { 
       cout<<"Faculty::Faculty(int ) called"<< endl; 
    } 
}; 
  
class Student : virtual public Person { 
public: 
    Student(int x):Person(x) { 
        cout<<"Student::Student(int ) called"<< endl; 
    } 
}; 
  
class TA : public Faculty, public Student  { 
public: 
    TA(int x):Student(x), Faculty(x)   { 
        cout<<"TA::TA(int ) called"<< endl; 
    } 
}; 
  
int main()  { 
    TA ta1(30); 
}
```

_**Output:**_
```
Person::Person() called
Faculty::Faculty(int ) called
Student::Student(int ) called
TA::TA(int ) called
```

## 4. Shallow vs deep copy

```c++
struct Test {
    char * ptr;
};
void shallow_copy(Test & src, Test & dest) {
    dest.ptr = src.ptr; // Copy by reference
}
void deep_copy(Test & src, Test & dest) {
    dest.ptr = malloc(strlen(src.ptr) + 1);
    memcpy(dest.ptr, src.ptr); // Copy by value
}
```

Look at this image to understand the difference more clearly:

![Example](https://github.com/MrHakimov/Guides/blob/master/shallow_vs_deep_copy.jpg)

## 5. Virtual functions

A virtual function depends on a “vtable” or “Virtual Table”. If any function of a class is declared
as virtual, a v-table is constructed which stores addresses of the virtual functions of this class.
The compiler also adds a hidden vptr variable in all such classes which points to the vtable of
that class. If a virtual function is not overridden in the derived class, the vtable of the derived
class stores the address of the function in his parent class. The v-table is used to resolve the
address of the function, for whenever the virtual function is called. Dynamic binding in C++
is therefore performed through the vtable mechanism.

Thus, when we assign the derived class object to the base class pointer, the vptr points to the
vtable of the derived class. This assignment ensures that the most derived virtual function
gets called.

```c++
class Shape {
public:
    int edge_length;
    virtual int circumference () {
		
        cout << “Circumference of Base Class\n”;
		
        return 0;
    }
};
class Triangle: public Shape {
public:
    int circumference () {
		
        cout<< “Circumference of Triangle Class\n”;
		
        return 3 * edge_length;
    }
};
void main() {
    Shape * x = new Shape();
    x->circumference(); // prints “Circumference of Base Class”
    Shape *y = new Triangle();
    y->circumference(); // prints “Circumference of Triangle Class”
}
```

In the above example, circumference is a virtual function in shape class, so it becomes virtual in each of the derived classes (triangle, rectangle). C++ non-virtual function calls are
resolved at compile time with static binding, while virtual function calls are resolved at run
time with dynamic binding.

## 6. queue, deque, priority_queue

**Queue**

![Queue](https://github.com/MrHakimov/Guides/blob/master/queue_member_functions.png)

**Deque**

![Deque](https://github.com/MrHakimov/Guides/blob/master/deque_contents.png)

**Priority queue**

![Priority queue](https://github.com/MrHakimov/Guides/blob/master/priority_queue.png)

Example of using priority queue:
```c++
#include <functional>
#include <queue>
#include <vector>
#include <iostream>
 
template<typename T> void print_queue(T& q) {
    while(!q.empty()) {
        std::cout << q.top() << " ";
        q.pop();
    }
    std::cout << '\n';
}
 
int main() {
    std::priority_queue<int> q;
 
    for(int n : {1,8,5,6,3,4,0,9,7,2})
        q.push(n);
 
    print_queue(q);
 
    std::priority_queue<int, std::vector<int>, std::greater<int> > q2;
 
    for(int n : {1,8,5,6,3,4,0,9,7,2})
        q2.push(n);
 
    print_queue(q2);
 
    // Using lambda to compare elements.
    auto cmp = [](int left, int right) { return (left ^ 1) < (right ^ 1); };
    std::priority_queue<int, std::vector<int>, decltype(cmp)> q3(cmp);
 
    for(int n : {1,8,5,6,3,4,0,9,7,2})
        q3.push(n);
 
    print_queue(q3);
 
}
```

**_Output:_**
```
9 8 7 6 5 4 3 2 1 0 
0 1 2 3 4 5 6 7 8 9 
8 9 6 7 4 5 2 3 0 1
```

## 7. vector::reserve

**Request a change in capacity**

Requests that the vector capacity be at least enough to contain n elements.

If n is greater than the current vector capacity, the function causes the container to reallocate its storage increasing its capacity to n (or greater).

In all other cases, the function call does not cause a reallocation and the vector capacity is not affected.

This function has no effect on the vector size and cannot alter its elements.

### 8. std::remove, std::remove_if

Removes all elements satisfying specific criteria (== value for std::remove, predicate is true for std::remove_if) from the range [first, last) and returns a past-the-end iterator for the new end of the range.

_**Input:**_
```c++
#include <algorithm>
#include <string>
#include <iostream>
#include <cctype>
 
int main()
{
    std::string str1 = "Text with some   spaces";
    str1.erase(std::remove(str1.begin(), str1.end(), ' '),
               str1.end());
    std::cout << str1 << '\n';
 
    std::string str2 = "Text\n with\tsome \t  whitespaces\n\n";
    str2.erase(std::remove_if(str2.begin(), 
                              str2.end(),
                              [](unsigned char x){return std::isspace(x);}),
               str2.end());
    std::cout << str2 << '\n';
}
```
_**Output:**_
```
Textwithsomespaces
Textwithsomewhitespaces
```

## 9. std::isspace, std::isalpha, std::isdigit

Very convenient methods to know.

## 10. What is the significance of the keyword “volatile”?

Volatile informs the compiler that the value of the variable can change from the outside,
without any update done by the code.
Declaring a simple volatile variable:
```c++
volatile int x;
int volatile x;
```
Declaring a pointer variable for a volatile memory (only the pointer address is volatile):
```c++
volatile int * x;
int volatile * x;
```

Declaring a volatile pointer variable for a non-volatile memory (only memory contained is
volatile):
```c++
int * volatile x;
```

Declaring a volatile variable pointer for a volatile memory (both pointer address and memory contained are volatile):
```c++
volatile int * volatile x;
int volatile * volatile x;
```

Volatile variables are not optimized, but this can actually be useful. Imagine this function:
```c++
int opt = 1;
void Fn(void) {
    start:
        if (opt == 1) goto start;
        else break;
}
```

At first glance, our code appears to loop infinitely. The compiler will try to optimize it to:
```c++
int opt = 1;
void Fn(void) {
    start:
        if (true) goto start;
}
```

This becomes an infinite loop. However, an external program might write ‘0’ to the location
of variable opt. Volatile variables are also useful when multi-threaded programs have global
variables and any thread can modify these shared variables. Of course, we don’t want optimization on them.

## 11. Name hiding

In a member function definition, the declaration of a local name hides the declaration of a member of the class with the same name. The declaration of a member in a derived class hides the declaration of a member of a base class of the same name.

```c++
#include <iostream>
#include <typeinfo>
using namespace std;

namespace A {
  char x;
};

namespace B {
  using namespace A;
  int x;
};

int main() {
  cout << typeid(B::x).name() << endl;
}
```

_**Output:**_
```
int
```

Let's look to another example:

```c++
class FirstClass {
public:
    virtual void MethodA (int);
    virtual void MethodA (int, int);
};
void FirstClass::MethodA (int i) {
    std::cout << "ONE!!\n";
}
void FirstClass::MethodA (int i, int j) {
    std::cout << "TWO!!\n";
}

class SecondClass : public FirstClass {
public:
    void MethodA (int);
};
void SecondClass::MethodA (int i) {
    std::cout << "THREE!!\n";
}

void main () {
    SecondClass a;
    a.MethodA (1);
    a.MethodA (1, 1);
}
```

However, the second call won’t work, since the two-parameter MethodA is not visible. That
is name hiding. It hides even virtual functions.

## 12. Overloading vs overriding

Overloading - many functions with the same name at one namespace.

Overriding - for example, inheriting and rewriting inherited function.