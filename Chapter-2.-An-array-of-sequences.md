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
  
for 루프는 많은 일을 하는대 사용된다. 순회하거나 아이템을 선택할 수 있고, 집계도 할 수 있다. 그 외에도 많은 작업을 할 수 있다. 반면 listcomps는 오직 새 리스트를 만들때만 사용한다.  
물론 리스트 내장을 다르게 사용할 수도 있다. 그래도 리스트를 만드는 용도 이외에는 사용하지 않는 것이 좋다. 그리고 리스트 내장을 두 줄 이상 사용하지 말자. 정답은 없다.

> 파이썬에선 `[ ]`, `{ }`, `( )` 안의 개행은 무시된다. 따라서 여러줄의 리스트, listcomps, genexps, 사전 객체를 만들 때 `\`를 쓰지 않아도 된다.


## Listcomps no longer leak their variables
Python 2.x에는 리스트 내장과 관련해서 스코프에 문제가 있었다. 다음 코드를 살펴보자.
```python
>>> x = 'my precious'
>>> dummy = [x for x in 'ABC']
>>> x
'C'
```
x의 값이 오염되었다. 이런 문제는 Python 3버전에선 발생하지 않는다.
리스트 내장, 제너레이터 표현식, set, 사전 내장에선 마치 함수 스코프처럼 지역 스코프를 갖는다. 스코프 안에서도 밖의 변수를 참조할 수 있다. 


```python
>>> x = 'ABC'
>>> dummy = [ord(x) for x in x]
>>> x    # x값은 보존되었다.
'ABC'
>>> dummy
[65, 66, 67]
```

## Listcomps versus map and filter
listcomps만으로도 map, filter과 lambda 조합으로 할 수 있는 일을 모두 할 수 있다.
```python
>>> symbols = '$¢£¥€¤'
>>> beyond_ascii = [ord(s) for s in symbols if ord(s) > 127]
>>> beyond_ascii
[162, 163, 165, 8364, 164]
>>> beyond_ascii = list(filter(lambda c: c > 127, map(ord, symbols))) >>> beyond_ascii
[162, 163, 165, 8364, 164]
```

## Cartesian products
listcomps는 두 개 이상의 iterable의 카르테시안 곱에서 리스트를 생성한다. 결과 리스트의 길이는 입력한 iterable들의 길이의 곱과 같다.  
다음 예제는 두 가지의 색상과 세 가지의 사이즈가 가능한 티셔츠의 리스트를 만들어내는 코드이다.
```python
>>> colors = ['black', 'white']
>>> sizes = ['S', 'M', 'L']
>>> tshirts = [(color, size) for color in colors for size in sizes]
>>> tshirts
[('black', 'S'), ('black', 'M'), ('black', 'L'), ('white', 'S'),
 ('white', 'M'), ('white', 'L')]
>>> for color in colors:
...     for size in sizes:
...         print((color, size))
...
('black', 'S')
('black', 'M')
('black', 'L')
('white', 'S')
('white', 'M')
('white', 'L')
>>> tshirts = [(color, size) for size in sizes
...                          for color in colors]
>>> tshirts
[('black', 'S'), ('white', 'S'), ('black', 'M'), ('white', 'M'),
 ('black', 'L'), ('white', 'L')]
```
이전 예제에서 13 suit와 4 rank로 52장의 카드 리스트를 만드는 코드를 사용했었다.
```python
self._cards = [Card(rank, suit) for suit in self.suits 
                                for rank in self.ranks]
```
리스트 이외의 시퀀스 타입을 사용하려면 genexp를 사용해야 한다.

## Generator expressions
튜플이나 어레이와 같은 다른 시퀀스 타입을 초기화하려면 listcomp로도 할 수 있지만, genexp를 이용하면 메모리를 절약할 수 있다. 전체 리스트를 만들지 않고 iterator 프로토콜을 이용하여 원소를 하나씩 넘겨주기 때문이다.  
genexp도 listcomp와 문법은 같다. 차이점은 각괄호 대신 둥근괄호를 이용한다는 점이다.
```python
>>> symbols = '$¢£¥€¤'
>>> tuple(ord(symbol) for symbol in symbols)
(36, 162, 163, 165, 8364, 164)
>>> import array
>>> array.array('I', (ord(symbol) for symbol in symbols))
array('I', [36, 162, 163, 165, 8364, 164])
```
다음 예제는 앞선 티셔츠 예제를 genexp를 이용하여 구현한 코드이다. 이전 예제와 달리 메모리를 매번 추가로 사용하지 않는다.
```python
>>> colors = ['black', 'white']
>>> sizes = ['S', 'M', 'L']
>>> for tshirt in ('%s %s' % (c, s) for c in colors for s in sizes):
...     print(tshirt)
...
black S
black M
black L
white S
white M
white L
```
제너레이터 표현식은 원소를 매번 생성하는 것이 아닌 넘겨주는 방식을 사용하기 때문에, 루프 안에서 사용해도 매번 생성하지 않는다.
이제 튜플을 알아볼 차례이다.

## Tuples are not just immutable lists
튜플을 보통 "변경 불가능한 리스트"로 소개한다. 변경 불가능 리스트로 사용할 수도 있지만, 필드에 이름이 없는 레코드로도 사용할 수 있다.

## Tuples as records
튜플을 단순히 변경 불가능한 리스트로만 생각한다면, 데이터의 갯수와 순서는 상황에 따라 중요도가 달라진다. 그러나 필드의 모음으로 여긴다면, 원소의 갯수와 순서는 매우 중요해진다.
```python
>>> lax_coordinates = (33.9425, -118.408056)
>>> city, year, pop, chg, area = ('Tokyo', 2003, 32450, 0.66, 8014) 
>>> traveler_ids = [('USA', '31195855'), ('BRA', 'CE342567'),
...     ('ESP', 'XDA205856')]
>>> for passport in sorted(traveler_ids):
...     print('%s/%s' % passport)
...
BRA/CE342567
ESP/XDA205856
USA/31195855
>>> for country, _ in traveler_ids:    # (6)
...     print(country)
...
USA
BRA
ESP
```
(6)을 언패킹이라고 하고, 두번째 아이템이 필요 없어서, '_'에 할당하였다. 
튜플의 언패킹 매카니즘 덕분에 튜플을 레코드처럼 쓸 수 있다.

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


