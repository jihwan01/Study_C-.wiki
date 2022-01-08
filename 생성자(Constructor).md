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

### Two Methods Of Making Instance of Class
Let's assume there is a class 'Person'
#### First Methods
Using ``New`` Keywords
```
Person *person = new person();
```
#### Second Methods
Without ``New`` Keywords
```
Person person = Person();
```
#### Difference Between above Two Methods
If you make instance with __First__ Methods, that instance exist in memory until you free it with ``delete`` keyword.   
That instance is on ``heap``.   
   
But if you make instance with __Second__ Methods, that instance disappear in memory when function finish.   
That instance is on ``stack``.   

## Difference of ``new`` and ``malloc``
``new``와 ``malloc`` 모두 동적으로 메모리를 할당하지만, ``new`` keyword만 자동으로 생성자도 호출해준다는 점이 다르다.