객체를 생성할 때 자동으로 호출되는 함수를 말한다.

Form of declaring constructor
``Name of Class``(``Arguments of Class``)

The role of constructor is just initialize the object.
So constructor doesn't have return value.
It means, when we declare constructor, we don't need to write the type of return value in front of ``name of class``

Let's assume, there is Date class and we want to make the instance of date class name is day.

### Implicit method of using constructor
``` c++
Date day(2001, 1, 1)
```
### Explicit method of using constructor
``` C++
Date day = Date(2001, 1 ,1)
```
Many people prefer using implicit method.

### Default Constructor
- If user doesn't declare any constructor, compiler add it autonomically.
- If there is even one constructor, compiler doesn't make default constructor.
- Also, user can make default constructor personally.
#### Method of Calling Default Constructor
``` C++
Date day; // Perfect
Date day(); // Wrong, this line declare function, name is day and the type of return value is Date class.
```
We can initialize instance with various method by applying overloading to constructor.

### ``Initialize List`` of Constructor
We can make constructor more intuitively.   
Without initialize list
``` C++
Class Student {
    int x,y,z;

    Student(int _x, _y);
}

Student::Student(int _x, _y){
    x = _x;
    y = _y;
    z = 0;
}
```
With initialize list
``` C++
Class Student {
    int x,y,z;

    Student(int _x, _y);
}

Student::Student(int _x, _y) :
    x(_x), y(_y), z(0) {}
```
With ``Initialize list`` code looks more intuitive.
Also there is other very important reason.

#### 1. The amount of work
``With`` initialize list
- Computer make and initialize member variables at the same time.
- Just call copy constructor.

``Without`` initialize list
- Computer make class instance and initialize member variable.
- Call default constructor first, and allocate the value to member variable.
  - Do more things!

#### 2. For Using Constant & Reference Variable by Member Variable of Class
Constant & Reference variables must declare and initialize at the same time.
By using initialize list we can construct and initialize the member variables at the same time.
In fact, Without initialize list, class initialize member variables after constructing  the class
So we must make constructor with initialize list to use constant & reference variable by member variable of class.
 
### Two Methods Of Making Instance of Class
Let's assume there is a class 'Person'
#### First Methods
Using ``New`` Keywords
``` C++
Person *person = new person();
```
#### Second Methods
Without ``New`` Keywords
``` C++
Person person = Person();
```
#### Difference Between above Two Methods
If you make instance with __First__ Methods, that instance exist in memory until you free it with ``delete`` keyword.   
That instance is on ``heap``.   
   
But if you make instance with __Second__ Methods, that instance disappear in memory when function finish.   
That instance is on ``stack``.   

### Difference of ``new`` and ``malloc``
``new``와 ``malloc`` 모두 동적으로 메모리를 할당하지만, ``new`` keyword만 자동으로 생성자도 호출해준다는 점이 다르다.

### Copy Constructor
Before study copy constructor, we need to know about the difference of ``deep copy`` and ``shallow copy``

``Deep Copy`` : __Allocate new memory space__ and copy data.   
``Shallow Copy`` : Just copy data __without__ allocating new memory space   
   
Default Copy Constructor copy class using shallow copy way.   
It is risk-prone.   
Why? -> Let's think the class has member variable(name) which memory is dynamic allocated on heap.   
And we copy it by shallow copy way.   
Variable ``Name`` of the instance and copied instance will point same address.   
So if we free copied instance, the memory that is pointed by variable ``name`` is also freed.   
Then the variable ``name`` of original instance points trash data. It makes terrible error.   

So we need to make new copy constructor that using deep copy way.   
In fact, compiler finds this mistake and makes run-time error. 