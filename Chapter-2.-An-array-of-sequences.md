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
>>> beyond_ascii = list(filter(lambda c: c > 127, map(ord, symbols))) 
>>> beyond_ascii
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
튜플의 언패킹 매카니즘 덕분에 튜플을 레코드처럼 쓸 수 있다. 다음 주제는 이 부분을 다룬다.

## Tuple unpacking

앞선 예제에서 ('Tokyo', 2003, 32450, 0.66, 8014)를 각각 city, year, pop, chg, area에 한번에 할당하였다. 그리고 마지막 줄에서 `print`의 인자에 `%` 연산자를 사용하여 passport 튜플을 풀어 넣었다. 튜플 언패킹의 예제이다. 

> 튜플 언패킹은 iterable한 객체면 모두 작동한다. 

가장 흔한 튜플 언패킹의 형태는 병렬 할당이다. 다음 예제에서 볼 수 있듯, 튜플을 각 변수에 할당할 수 있다.

```python
>>> lax_coordinates = (33.9425, -118.408056)
>>> latitude, longitude = lax_coordinates    # 튜플 언패킹
>>> latitude
33.9425
>>> longitude
-118.408056
```

튜플 언패킹은 임시 변수를 사용하지 않고, 스왑할 때 유용하다.

```python
>>> b, a = a, b
```

튜플 언패킹은 함수 호출시 전달인자 앞에 별표를 사용하여 전달할 때도 유용하다.

```python
>>> divmod(20, 8) 
(2, 4) 
>>> t = (20, 8) 
>>> divmod(*t) 
(2, 4)
>>> quotient, remainder = divmod(*t) 
>>> quotient, remainder
(2, 4)
```

앞선 예제에선 튜플 언패킹의 또 다른 사용을 보여준다. 튜플 언패킹은 함수가 여러 변수를 한번에 리턴할 때 편리하게 받을 수 있게 한다. 다음 예제는 os.path.split()에 파일시스템 경로를 전달하면, 경로와 파일명으로 구성된 튜플을 리턴한다.

```python
>>> import os
>>> _, filename = os.path.split('/home/luciano/.ssh/idrsa.pub') 
>>> filename
'idrsa.pub'
```

앞선 예제처럼, 튜플 언패킹에서 특별히 사용하지 않을 부분이 있으면 \_를 사용하면 된다. 특정 부분만 사용하고 싶은 경우 \*를 사용하는 방법도 있다.

## Using * to grab excess items

파이썬3에선 변수 할당에도 \*args를 사용할 수 있다.
```python
>>> a, b, *rest = range(5) 
>>> a, b, rest
(0, 1, [2, 3, 4])
>>> a, b, *rest = range(3) 
>>> a, b, rest
(0, 1, [2])
>>> a, b, *rest = range(2) 
>>> a, b, rest
(0, 1, [])
```

\*는 어느 위치에서든 가능하지만 오직 한 곳에서만 사용할 수 있다. 
```python
>>> a, *body, c, d = range(5) 
>>> a, body, c, d
(0, [1, 2], 3, 4)
>>> *head, b, c, d = range(5) 
>>> head, b, c, d
([0, 1], 2, 3, 4)
```


## Nested tuple unpacking

(a, b, (c, d))처럼 중첩 튜플도 언패킹된다.

```python
metro_areas = [ ('Tokyo','JP',36.933,(35.689722,139.691667)),   # (1)
  ('Delhi NCR', 'IN', 21.935, (28.613889, 77.208889)), 
  ('Mexico City', 'MX', 20.142, (19.433333, -99.133333)), 
  ('New York-Newark', 'US', 20.104, (40.808611, -74.020386)), 
  ('Sao Paulo', 'BR', 19.649, (-23.547778, -46.635833)),
]

print('{:15} | {:^9} | {:^9}'.format('', 'lat.', 'long.')) 
fmt = '{:15} | {:9.4f} | {:9.4f}'
for name, cc, pop, (latitude, longitude) in metro_areas:   # (2)
  if longitude <= 0:   # (3)
    print(fmt.format(name, latitude, longitude))
```

(1) 각 튜플은 4개의 필드로 구성되어 있고, 마지막 필드는 좌표를 나타내는 숫자 쌍이다.  
(2) 마지막 필드를 튜플에 할당하여, 좌표를 언패킹할 수 있다.  
(3) 경도가 음수인 경우만 출력하도록 하여, 서구의 도시만 출력하도록 제한한다.  

출력 결과는 다음과 같다.
```
                |   lat.    |   long.
Mexico City     |   19.4333 |  -99.1333
New York-Newark |   40.8086 |  -74.0204
￼￼￼￼￼Sao Paulo       |  -23.5478 |  -46.6358
```

튜플은 매우 유용하다. 하지만 레코드로써 사용할 땐 몇가지 특징이 결여되어 있다. 필드에 이름이 지정된 형태가 필요하다. 그래서 `namedtuple`이 만들어졌다.

## Named tuples
`collections.namedtuple` 함수는 필드 이름이 추가된 튜플의 서브클래스를 만들어주는 팩토리 함수이다. 챕터1의 첫번째 예제를 다시 떠올려보자.

```python
Card = collections.namedtuple('Card', ['rank', 'suit'])
```

다음 예제는 이름있는 튜플을 사용하는 예제이다.
```python
>>> from collections import namedtuple
>>> City = namedtuple('City', 'name country population coordinates')   # (1)
>>> tokyo = City('Tokyo', 'JP', 36.933, (35.689722, 139.691667))   # (2)
>>> tokyo
City(name='Tokyo', country='JP', population=36.933, coordinates=(35.689722, 139.691667)) 
>>> tokyo.population   # (3)
36.933
>>> tokyo.coordinates
(35.689722, 139.691667)
>>> tokyo[1]
'JP'
```

(1) 이름있는 튜플을 만들기 위해선 두 개의 파라미터가 필요하다. 클래스 이름과 필드 이름의 리스트이다. 필드 이름의 리스트는 문자열의 iterable 객체나 스페이스로 구분될 수 있는 하나의 문자열이면 된다.  
(2) 데이터는 순서를 잘 지켜서 생성자 인자로 넘겨야 한다.  
(3) 필드의 이름이나 순서로 접근할 수 있다.  

이름있는 튜플은 튜플을 상속받았기 때문에 튜플의 어트리뷰트를 가지고 있다. 다음 예제는 `_fields`와 `_make(iterable)`, `_asdict()`를 사용한다.

```python
>>> City._fields   # (1)
('name', 'country', 'population', 'coordinates')
>>> LatLong = namedtuple('LatLong', 'lat long')
>>> delhi_data = ('Delhi NCR', 'IN', 21.935, LatLong(28.613889, 77.208889)) 
>>> delhi = City._make(delhi_data)   # (2)
>>> delhi._asdict()   # (3)
OrderedDict([('name', 'Delhi NCR'), ('country', 'IN'), ('population', 21.935), ('coordinates', LatLong(lat=28.613889, long=77.208889))])
>>> for key, value in delhi._asdict().items():
...    print(key + ':', value)

name: Delhi NCR
country: IN
population: 21.935
coordinates: LatLong(lat=28.613889, long=77.208889)
```

(1) `_fields`는 클래스의 필드 이름을 담은 튜플이다.  
(2) `_make()`는 순회가능한 객체를 이름있는 튜플을 생성하는 함수이다.  
(3) `_asdict()`는 이름있는 튜플에서 `collections.OrderedDict`를 만들어 반환한다.  

## Tuples as immutable lists

튜플을 단순히 변경불가능한 리스트로 사용하려면, 실제로 리스트와 튜플이 얼마나 비슷한지 알아두면 좋다. 

## Slicing

리스트, 튜플, 문자열 그리고 기타 시퀀스 타입은 모두 슬라이승 연산을 제공한다. 그리고 이 연산은 생각보다 강력하다. 이번 장에선 슬라이싱의 응용을 알아본다. 사용자 정의는 10장에서 자세히 다룬다.

## Why slices and range exclude the last item

파이썬이나 C 언어 그리고 기타 많은 언어에서 0부터 시작하는 인덱스 구조를 가지고 있는데, 파이썬은 슬라이싱과 range에서 마지막 요소를 제외하는 컨벤션이 이와 잘 어울린다. 이런 특징은 다음과 같은 이점이 있다.

 - stop 포지션이 길이를 나타낸다. `range(3)`과 `my_list[:3]` 모두 3개의 아이템을 만들어 낸다.
 - 슬라이스, range의 원소의 갯수는 start와 stop의 차이로 쉽게 알 수 있다.
 - `my_list[:x]`, `my_list[x:]`로 아무 x만 주어지면 시퀀스를 쉽게 두 부분으로 나눌 수 있다.

```python
>>> L = [10, 20, 30, 40, 50, 60]
>>> L[:2]   # split at 2
[10, 20]
>>> L[2:]
[30, 40, 50, 60]
>>> L[:3]   # split at 3
[10, 20, 30]
>>> L[3:]
[40, 50, 60]
```

위와 같은 컨벤션이 나오게 된 이유는 [Dijkstra의 글](https://www.cs.utexas.edu/users/EWD/transcriptions/EWD08xx/EWD831.html)를 참고하라.

## Slice objects

`s[a:b:c]`에서 c는 stride 또는 step으로 부르는데, item을 건너뛰며 값을 슬라이싱하는 역할을 한다. 음수가 되면 슬라이싱을 역순으로 할 수 있다. 

```python
>>> s = 'bicycle'
>>> s[::3]
'bye'
>>> s[::-1]
'elcycib'
>>> s[::-2]
'eccb'
```

1장의 예제에서 카드 덱에서 에이스 카드만 뽑아내기 위해 `deck[12::13]`을 이용하였다.

```python
>>> deck[12::13]
[Card(rank='A', suit='spades'), Card(rank='A', suit='diamonds'), Card(rank='A', suit='clubs'), Card(rank='A', suit='hearts')]
```

`a:b:c`와 같은 표현은 `[ ]` 괄호 안에서만 가능한 표현 방법이다. `slice(a, b, c)`가 대응하는 메서드 호출 방식이다. `seq[start:stop:step]`는 `seq.__getitem__(slice(start, stop, step))`가 호출된다. 시퀀스 타입을 직접 구현하지 않더라도, 슬라이스 객체를 잘 알아두면 좋다. 

다음과 같은 파일을 파싱해야 한다면, 보통은 매번 슬라이스하는 코드로 가득할 것이다. 하지만 슬라이스에 이름을 부여할 수 있다. 이렇게 하면 다음 예제의 마지막 부분의 for-loop가 가독성이 좋아진다.
```python
>>> invoice = """
... 0.....6.................................40........52...55........
... 1909  Pimoroni PiBrella                     $17.50    3    $52.50
... 1489  6mm Tactile Switch x20                 $4.95    2     $9.90
... 1510  Panavise Jr. - PV-201                 $28.00    1    $28.00
... 1601  PiTFT Mini Kit 320x240                $34.95    1    $34.95
... """
>>> SKU = slice(0, 6)
>>> DESCRIPTION = slice(6, 40)
>>> UNIT_PRICE = slice(40, 52)
>>> QUANTITY = slice(52, 55)
>>> ITEM_TOTAL = slice(55, None)
>>> line_items = invoice.split('\n')[2:] 
>>> for item in line_items:
...     print(item[UNIT_PRICE], item[DESCRIPTION])
... 
  $17.50   Pimoroni PiBrella
   $4.95   6mm Tactile Switch x20
  $28.00   Panavise Jr. - PV-201
  $34.95   PiTFT Mini Kit 320x240
```

## Multi-dimensional slicing and ellipsis

`[ ]` 연산자는 복수의 인덱스나 콤마로 구분된 슬라이스를 취할 수 있다. NumPy 패키지에선 numpy.ndarray를 통해 `a[i, j]`나 이차원 형태의 `a[m:n, k:l]`를 사용할 수 있다.  
`[ ]` 연산자는 `a[i, j]`를 튜플처럼 인식하여 `__getitem__`과 `__setitem__` 메서드는 사용한다. 즉, `a[i, j]`는 `a.__getitem__((i, j))`를 호출하는 것과 같다.  

`...`은 파이썬 파서에서 하나의 토큰으로 인식된다. `Ellipsis` 객체의 다른 표현 방법이며, 이는 `ellipsis` 클래스의 한 인스턴스이다. `f(a, ..., z)`나 `a[i:...]`처럼 함수의 전달인자나 슬라이스에서 다차원 슬라이싱 배열의 의미로 사용할 수 있다. 예를들면, x가 4차원 배열일 때, `x[i, ...]`는 `x[i, :, :, :]`를 의미한다.  

`Ellipsis`나 다차원 인덱스, 슬라이스 문법은 NumPy를 제외하곤 거의 쓰이는 곳이 없다.  

슬라이싱은 시퀀스에서 일부를 뽑아낼 때 유용할 뿐만 아니라, 변경 가능한 시퀀스 객체를 인-플레이스로 수정할 때도 가능하다.


## Assigning to slices

```python
>>> l = list(range(10))
>>> l
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9] 
>>> l[2:5] = [20, 30]
>>> l
[0, 1, 20, 30, 5, 6, 7, 8, 9]
>>> del l[5:7]
>>> l
[0, 1, 20, 30, 5, 8, 9]
>>> l[3::2] = [11, 22]
>>> l
[0, 1, 20, 11, 5, 22, 9]
>>> l[2:5] = 100   # (1)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module> 
TypeError: can only assign an iterable 
>>> l[2:5] = [100]
>>> l
[0, 1, 100, 22, 9]
```

(1) 할당할 대상이 슬라이스일때, 우변은  하나짜리 객체여도, 반드시 iterable 객체여야 한다.  

## Using + and * with sequences

보통 파이썬 프로그래머들은 시퀀스 타입은 `+` 연산자와 `*` 연산자가 지원될 것이라고 기대한다. `+` 연산자의 두 피연산자는 같은 시퀀스 타입이어야 하고, 두 피연산자 모두 수정되지 않으며, 결과물은 같은 시퀀스 타입의 새 객체여야 한다.  

시퀀스를 여러벌 이어 붙이기 위해선 정수를 곱하면 된다. 역시 새 시퀀스 객체가 생성되어야 한다.

```python
>>> L = [1, 2, 3]
>>> L * 5
[1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3]
>>> 5 * 'abcd'
'abcdabcdabcdabcdabcd'
```

`+`, `*` 모두 결과값으로 새 객체가 생성되고, 피연산자를 변경하지 않는다.

> `a * n`에서 a가 시퀀스 타입이고, 변경 가능한 객체를 가지고 있을 땐, 조심해야 한다. 뜻밖의 동작을 하기 때문이다. 다음 예제를 보자.
```python
>>> a = [[]] * 3
>>> a
[[], [], []]
>>> a[0].append('hello')   # (1)
>>> a
[['hello'], ['hello'], ['hello']]
```

(1) 예상과 달리, a 안의 리스트는 모두 같은 레퍼런스 객체이다.  

## Building lists of lists

중첩 리스트를 초기화할 때, 가장 좋은 방법은 리스트 내장(list comprehension)을 사용하는 것이다. 다음 예제를 살펴보자.

```python
>>> board = [['_'] * 3 for i in range(3)]   # (1)
>>> board
[['_', '_', '_'], ['_', '_', '_'], ['_', '_', '_']] 
>>> board[1][2] = 'X'   # (2)
>>> board
[['_', '_', '_'], ['_', '_', 'X'], ['_', '_', '_']]
```

(1) 3개의 리스트를 갖는 하나의 리스트를 만든다. 각각의 리스트는 3개의 아이템을 갖는다.  
(2) 가로 1, 세로 2인 지점에 X표시를 하고, 그 결과를 확인해본다.  

다음 예제와 같은 방식은 그럴듯하지만 잘못된 방법이다.  

```python
>>> weird_board = [['_'] * 3] * 3   # (1)
>>> weird_board
[['_', '_', '_'], ['_', '_', '_'], ['_', '_', '_']] 
>>> weird_board[1][2] = 'O'   # (2)
>>> weird_board
[['_', '_', 'O'], ['_', '_', 'O'], ['_', '_', 'O']]
```

(1) 바깥 리스트는 3개의 같은 리스트의 레퍼런스로 구성되어있다. 안쪽 리스트를 바꾸기 전까진 문제없어 보인다.  
(2) 하나의 안쪽 리스트의 원소 하나를 바꿔보면, 안쪽 리스트가 모두 같은 객체였다는 사실을 알 수 있다.  

앞 예제는 본질적으로 다음과 같은 코드처럼 동작하기 때문에 문제가 되었다.

```python
row = ['_'] * 3 
board = []
for i in range(3):
    board.append(row)   # (1)
```

(1) 같은 row를 3번 board에 추가하고 있다.  

반면 리스트 내장(list comprehension)을 이용하면, 다음 코드와 같이 동작한다.

```python
>>> board = []
>>> for i in range(3):
...     row = ['_'] * 3   # (1)
...     board.append(row)
...
>>> board
[['_', '_', '_'], ['_', '_', '_'], ['_', '_', '_']] 
>>> board[2][0] = 'X'
>>> board   # (2)
[['_', '_', '_'], ['_', '_', '_'], ['X', '_', '_']]
```

(1) 매 반복마다 새 row를 만들어 board에 추가한다.  
(2) 예상대로, 하나의 row만 변경되었다.  


## Augmented assignment with sequences

증강 할당 연산자(augmented assignment operators) `+=`와 `*=`는 첫번째 피연산자에 따라 매우 다르게 동작한다. `+=`와 `*=`는 원리가 비슷하므로, `+=`만 알아보겠다.  

`__iadd__`("in-place addition") 메서드가 `+=`를 작동시킨다. `__iadd__`를 구현하지 않아도, 파이썬은 `__add__`를 대신 호출해준다. 다음과 같은 간단한 식을 살펴보자.
```python
>>> a+= b
```
만약 a에 `__iadd__`가 구현되어 있다면, `__iadd__`가 호출된다. 그리고 변경 가능한 시퀀스(list, bytearray, array.array 등)인 경우라면, a는 인-플레이스 변경된다. 하지만 `__iadd__`가 구현되어 있지 않다면, `a += b`는 `a = a + b`처럼 취급된다. `a + b` 식이 먼저 평가되고, 그 후 새 객체가 생성된다. 그리고 다시 a에 할당된다. 즉, a는 `__iadd__`의 사용여부에 따라 다른 객체로 대체될 수 있고, 아닐 수도 있다.  

보통 변경 가능한 시퀀스의 경우 `__iadd__`를 구현하면 `+=`가 인-플레이스 연산되기 때문에 좋다. 불변 시퀀스의 경우 상관없다.  

`*=`는 `__imull__`에 대응한다.  

다음은 변경 가능한 시퀀스에서의 `*=` 사용과 불변 시퀀스에서의 사용 예제이다.

```python
>>> L = [1, 2, 3] 
>>> id(L) 
4311953800   # (1)
>>> L *= 2
>>> L
[1, 2, 3, 1, 2, 3] 
>>> id(L) 
4311953800   # (2)

>>> t = (1, 2, 3) 
>>> id(t) 
4312681568   # (3)
>>> t *= 2
>>> t
(1, 2, 3, 1, 2, 3)
>>> id(t) 
4301348296   # (4)
```

(1) 초기 리스트의 id  
(2) 곱 연산 뒤, 아이템이 추가되었어도, 리스트는 여전히 같은 객체이다. 
(3) 초기 튜플의 id  
(4) 곱 연산 뒤, 새 튜플이 생성되었다.  

불변 시퀀스를 반복해서 이어 붙이는 작업은, 아이템을 추가하는 방식이 아니라 전체 아이템을 새로 복사 후 할당하는 방식이라 매우 비효율적이다.  

## A += assignment puzzler

다음 예제의 수행 결과를 콘솔에 실행해보지 않고 예상 해보자.

```python
>>> t = (1, 2, [30, 40])
>>> t[2] += [50, 60]
```

A. t becomes (1, 2, [30, 40, 50, 60]).  
B. TypeError is raised with the message 'tuple' object does not support item assignment.  
C. Neither.  
D. Both **A** and **B**  

**B**라고 확신했지만, 사실은 **D**이다. 다음은 파이썬 3.4에서의 실행 결과이다. (파이썬 2.7에서도 마찬가지이다.)

```python
>>> t = (1, 2, [30, 40])
>>> t[2] += [50, 60]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
>>> t
(1, 2, [30, 40, 50, 60])
```

Online Python Tutor (http://www.pythontutor.com/) 에서 왜 이런 결과가 나오는지 확인 해보자.

`s[a] += b`의 파이썬 바이트코드를 보면 더 명확해진다.

```python
>>> import dis
>>> dis.dis('s[a] += b')
  1           0 LOAD_NAME                0 (s)
              3 LOAD_NAME                1 (a)
              6 DUP_TOP_TWO
              7 BINARY_SUBSCR                      # (1)
              8 LOAD_NAME                2 (b)
             11 INPLACE_ADD                        # (2)
             12 ROT_THREE
             13 STORE_SUBSCR                       # (3)
             14 LOAD_CONST               0 (None)
             17 RETURN_VALUE
```

(1) s[a]의 값을 TOP(Top Of Stack)에 넣는다.  
(2) TOS += b 를 수행한다. TOS가 변경 가능한 객체면 성공한다.  
(3) s[a] = TOS 를 수행한다. s가 불변 객체면 실패한다.  

앞의 예제는 15년 경력의 저자도 본적없는 매우 특이한 케이스이다. 여기서 다음 세 가지를 배울 수 있었다.

 - 튜플에 변경 가능한 아이템을 담는 것은 좋지 않다.
 - 증강 할당(Augmented assignment)는 단일 연산(atomic operation)이 아니다.
 - 파이썬 바이트코드를 보는 것은 그리 어려운 일이 아니다. 파이썬 동작을 이해하는데 도움이 된다.


## list.sort and the sorted built-in function

`list.sort` 메서드는 리스트를 인-플레이스로 정렬한다. 즉, 어떠한 복사본도 만들지 않는다. None을 반환하기 때문에, 대상 객체를 직접 바꾸고, 새 리스트를 생성하지 않는다는 것을 쉽게 예상할 수 있다. 이점이 파이썬 API의 중요한 규칙이다. 함수나 메서드가 한 객체를 인-플레이스로 변경시킨다면, 이러한 사실을 명확히 하기 위해 반드시 None을 리턴해야한다. 이런 특징은 `random.shuffle` 함수에서 볼 수 있다.

> 인-플레이스 변경 함수는 None을 리턴하는 규칙이 단점이 되는 경우도 있다. 메서드 채이닝을 사용할 수 없다.

반대로 빌트인 함수인 `sorted`는 새 리스트를 생성하여 반환한다. 이 함수의 인자로는 리스트 뿐만 아니라, 불변 시퀀스와 제너레이터(generators)를 포함하여 어떤 iterable 객체도 올 수 있다. 타입에 상관없이 iterable한 타입이기만 하면, 새 리스트 객체를 반환한다.  

`list.sort`와 `sorted` 모두 두 개의 옵셔널, 키워드 인자를 받는다.

reverse
 - True면, 내림차순의 결과를 반환한다. 기본값은 False이다.

key
 - 하나의 인자를 갖는 함수이다. 정렬할 기준이 되는 키를 반환해야 한다. 만약 `key=str`이면 대소문자를 무시하고 정렬한다. `key=len`이면 문자열 길이 순으로 정렬한다. 기본값은 identity 함수이다.

```python
>>> fruits = ['grape', 'raspberry', 'apple', 'banana']

>>> sorted(fruits)
['apple', 'banana', 'grape', 'raspberry']
>>> fruits
['grape', 'raspberry', 'apple', 'banana']
>>> sorted(fruits, reverse=True)
['raspberry', 'grape', 'banana', 'apple']
>>> sorted(fruits, key=len)
['grape', 'apple', 'banana', 'raspberry']
>>> sorted(fruits, key=len, reverse=True)
['raspberry', 'banana', 'grape', 'apple']

>>> fruits
['grape', 'raspberry', 'apple', 'banana']
>>> fruits.sort()
>>> fruits
['apple', 'banana', 'grape', 'raspberry']
```

정렬된 시퀀스에선 검색이 매우 효율적이다. 파이썬 표준 라이브러리에서 이진 검색 알고리즘이 `bisect` 모듈에 이미 구현되어 제공된다.

## Managing ordered sequences with bisect

`bisect` 모듈에는 `bisect` 함수와 `insort` 함수가 핵심이다. 

## Searching with bisect

`bisect(haystack, needle)`는 haystack에서 needle를 이진 검색한다. haystack은 반드시 이미 정렬된 시퀀스여야 한다. 그리고 needle를 추가해도 haystack가 오름차순 상태가 유지되는 위치를 찾아준다. 오름차순이 유지되도록 needle를 추가하려면 `bisect(haystack, needle)`를 호출한 다음 `haystack.insert(index, needle)`를 호출해야하는데, `insort`를 사용하면 두 과정을 한번에 수행할 수 있고, 속도도 빠르다.

```python
import bisect
import sys

HAYSTACK = [1, 4, 5, 6, 8, 12, 15, 20, 21, 23, 23, 26, 29, 30]
NEEDLES = [0, 1, 2, 5, 8, 10, 22, 23, 29, 30, 31]

ROW_FMT = '{0:2d} @ {1:2d}    {2}{0:<2d}'

def demo(bisect_fn):
    for needle in reversed(NEEDLES):
        position = bisect_fn(HAYSTACK, needle)
        offset = position * ' |' 
        print(ROW_FMT.format(needle, position, offset))

if __name__ == '__main__':
    if sys.argv[-1] == 'left':
        bisect_fn = bisect.bisect_left 
    else:
        bisect_fn = bisect.bisect

    print('DEMO:', bisect_fn.__name__)
    print('haystack ->', ' '.join('%2d' % n for n in HAYSTACK)) 
    demo(bisect_fn)
```

생략

```python
>>> def grade(score, breakpoints=[60, 70, 80, 90], grades='FDCBA'):
...     i = bisect.bisect(breakpoints, score)
...     return grades[i] 
...
>>> [grade(score) for score in [33, 99, 77, 70, 89, 90, 100]] 
['F', 'A', 'C', 'C', 'B', 'A', 'A']
````

생략

## Inserting with bisect.insort

생략

```python
import bisect
import random

SIZE=7

random.seed(1729)

my_list = []
for i in range(SIZE):
    new_item = random.randrange(SIZE*2)
    bisect.insort(my_list, new_item)
    print('%2d ->' % new_item, my_list)
```

생략


## When a list is not the answer

리스트 타입은 유연하고 사용하기도 쉽지만, 다른 대안이 더 좋은 경우도 있다. 1000만개의 부동소수점 값을 저장할 땐, array가 더 효율적이다. 상수 시간에 리스트의 끝부분에서 값을 넣고 뺄 땐, `deque`가 더 빠르다.

> `item in my_collection`과 같은 포함 여부를 확인하는 코드가 많은 경우, 그리고 my\_collection에 매우 많은 숫자를 담은 경우는 `set`을 이용하면 좋다. 하지만 정렬된 상태는 아니다.

## Arrays

## Memory views

## NumPy and SciPy

## Deques and other queues

## Chapter summary

## Further reading

## Soapbox

