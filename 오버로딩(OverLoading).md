동작이 비슷한 함수들을 하나의 이름으로 사용하는 것을 말한다.
함수들 간의 구분은 Arguments를 사용하여 이루어진다.

## c++의 Overloading 규칙
### 1단계
- 타입이 정확히 일치하는 함수를 찾는다.
### 2단계
- ``Char,Unsigned char, short`` is casting to ``int``
- ``Unsigned short`` is casting to ``int`` or ``Unsigned int`` according to the size of ``int``
- ``Float`` is casting to ``double``
- ``Enum`` is casting to ``int``
### 3단계
- ``Numeric`` types, also ``enum`` are casting to ``other numeric`` type that is used as arguments of functions.
- ``Pointer`` is casting to ``void pointer``
### 4단계
- Search appropriate type which is defined by user

