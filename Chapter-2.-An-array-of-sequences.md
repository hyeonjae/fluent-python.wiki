파이썬 창시자 Guido는 파이썬을 만들기 전에는 ABC 언어의 컨트리뷰터였다. ABC 언어는 지금의 파이썬 철학인 시퀀스에 대한 제네릭 연산, 빌트인 튜플, 매핑 타입, 인덴트 구조, 변수 선언 없는 강타입에 영향을 주었다. 파이썬이 사용자 친화적인 이유는 우연이 아니다. 파이썬은 ABC의 시퀀스에 대한 동일한 핸들링을 계승하였다.  
string, list, byte sequence, array, XML 엘리먼트, 데이터베이스의 결과값은 이터레이션이나 슬라이싱, 정렬, concatenation 등 다양한 공통 연산을 공유한다.  
파이썬에서 이용가능한 시퀀스를 이해하는 것은 바퀴를 재발명하는 것을 방지하고, 보편적인 인터페이스를 개발할때 이미 있거나 앞으로 생길 시퀀스 타입에 레버리지 효과를 줄 수 있는 API를 만들 수 있도록 한다.  
이번 장에서는 list부터 시작해서 str이나 파이썬3에서 새로 생긴 byte array까지 모든 시퀀스에 대해 다룬다. list나 tuple, array, queue 등은 이번 장에서 별도의 주제로 다루고, 유니코드 문자열과 byte 시퀀스는 4장에서 다룬다. 10장에선 자신만의 시퀀스 타입을 만들어 본다.


## Overview of built-in sequences
표준 라이브러리는 C언어로 구현된 다양한 시퀀스 타입을 제공한다.  
컨테이너 시퀀스
 - list, tuple, collections.deque는 다른 타입의 아이템을 담을 수 있다.

플랫 시퀀스
 - str, bytes, bytearray, memoryview, array.array는 한가지 타입의 아이템을 담을 수 있다.

컨테이너 시퀀스는 각 객체의 레퍼런스를 담고, 각 객체는 어떤 타입이든 허용한다. 반면 플랫 시퀀스는 하나의 객체 타입을 담을 메모리 공간에 물리적으로 해당 값을 직접 보관한다. 따라서 플랫 시퀀스는 더 메모리 절약적이다. 하지만, 캐릭터나 byte, number과 같은 원시 타입 값만 저장할 수 있다.

다른 관점에서 시퀀스 타입을 나눈다면, 불변성으로 나누어볼 수 있다.  
변경 가능 시퀀스
 - list, bytearray, array.array, collections.deque, memoryview

변경 불가능 시퀀스
 - tuple, str, bytes

변경가능 대 변경 불가능, 컨테이너 대 플랫. 이 두 특성만 잘 기억하고 있다면, 이해하는데 훨씬 수월하다.
가장 기초적인 시퀀스 타입은 list이다. 변경 가능하면서 여러 타입을 담을 수 있다. list는 다루기 쉬워서 기본적인 설명은 건너뛰고, 문법이 친숙하진 않지만 list를 만드는 강력한 방법인 list 내장에 대해 알아보겠다. list 내장을 모두 이해하면 제너레이터 표현식을 알아볼 차례이다. 다음 단원에서 자세히 다룬다.
￼￼
## List comprehensions and generator expressions
시퀀스를 빠르게 만드는 방법중 하나는 list 내장을 이용하거나 제너레이터 식을 이용하는 것이다. 만약 이런 문법을 사용하고 있지 않다면, 분명 빠르고 가독성 좋은 코드 작성할 기회를 놓치고 있는 것이다.

> 많은 파이썬 프로그래머들은 list comprehensions(리스트 내장)을 listcomps로 줄여서 부른다. generator expressions(제너레이터 표현식)은 genexps로 부른다.


## List comprehensions and readability
list 내장이 얼마나 가독성이 좋은지 다음 예제를 살펴보자.
```python
>>> symbols = '$¢£¥€¤'
>>> codes = []
>>> for symbol in symbols:
...     codes.append(ord(symbol))
...
>>> codes
[36, 162, 163, 165, 8364, 164]
```
```python
>>> symbols = '$¢£¥€¤'
>>> codes = [ord(symbol) for symbol in symbols] 
>>> codes
[36, 162, 163, 165, 8364, 164]
```
위 코드는 파이썬을 조금 공부한 사람이면 누구나 알 수 있다. 하지만 listcomps에 대해 배운뒤라면 아래 코드가 더 의도가 명확한 코드라는 것을 알 수 있다.



## Listcomps no longer leak their variables

## Listcomps versus map and filter

## Cartesian products

## Generator expressions

## Tuples are not just immutable lists

## Tuples as records

## Tuple unpacking

## Using * to grab excess items

## Nested tuple unpacking

## Named tuples

## Tuples as immutable lists

## Slicing

## Why slices and range exclude the last item

## Slice objects

## Multi-dimensional slicing and ellipsis

## Assigning to slices

## Using + and * with sequences

## Building lists of lists

## Augmented assignment with sequences

## A += assignment puzzler

## list.sort and the sorted built-in function

## Managing ordered sequences with bisect

## Searching with bisect

## Inserting with bisect.insort

## When a list is not the answer

## Arrays

## Memory views

## NumPy and SciPy

## Deques and other queues

## Chapter summary

## Further reading

## Soapbox


