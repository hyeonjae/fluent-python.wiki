OOP에 익숙한 사람들은 Collection.len() 이 아닌 len(Collection)이 어색할 수 있다.

특별한 문법에 의해 호출되는 메서드가 있다. 이런 메서드는 이름이 항상 언더바 두개로 시작해서 언더바 두개로 끝난다.(i.e. **\_\_getitem\_\_**)
예를들면 obj[key]는 **\_\_getitem\_\_**이라는 메서드를 호출하는걸로 구현된다. my\_collection[key]를 평가할때, 인터프리터는 my\_collection.\_\_getitem\_\_(key)를 호출한다.

 - iteration
 - collections
 - attribute access
 - operator overloading
 - function and method invocation
 - object creation and destruction
 - string representation and formatting
 - managed contexts (i.e. **with** blocks)

> 이런 특별한 메서드(스페셜 메서드)를 매직 메서드라고 부르기도 한다. 하지만 \_\_getitem\_\_ 같은 메서드는 "under-under-getitem"이라고 부르면 특별한 의미를 갖는 \_\_x와 혼동될 수 있어서 "under-under-getitem-under-under"라고 불러야 하는데, 너무 길다. 그래서 "dunder-getitem"이라고 부르겠다. 이런 메서드들은 _dunder method_라고 부르자.

## A Pythonic Card Deck

\_\_getitem\_\_과 \_\_len\_\_를 구현하면 얼마나 강력한지를 보여주는 간단한 예제 프로그램을 짜보자.
```python
import collections

Card = collections.namedtuple('Card', ['rank', 'suit'])  # (1)

class FrenchDeck:
  ranks = [str(n) for n in range(2, 11)] + list('JQKA')  # (2)
  suits = 'spades diamonds clubs hearts'.split()         # (3)

  def __init__(self):
    self._cards = [Card(rank, suit) for suit in self.suits for rank in self.ranks] # (4)

  def __len__(self):
    return len(self._cards)                              # (5)

  def __getitem__(self, position): 
    return self._cards[position]                         # (6)
```

### (1)
Python 2.6부터 **namedtyple**를 사용할 수 있는데, 별도의 메서드 호출 없이 특정 필드에 접근할 수 있는 객체를 만들 수 있게 한다.
다음과 같이 사용할 수 있다.
```python
>>> beer_card = Card('7', 'diamonds')
>>> beer_card
Card(rank='7', suit='diamonds')
>>> beer_card.rank
'7'
>>> beer_card.diamonds
'diamonds'
>>> beer_card.diamonds = 'Diamonds'
>>> beer_card.diamonds
'Diamonds'
```
### (2)
```python
>>> ranks = [str(n) for n in range(2, 11)] + list('JQKA')
>>> print(ranks)
['2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K', 'A']
```

### (3)
```python
>>> suits = 'spades diamonds clubs hearts'.split()
>>> print(suits)
['spades', 'diamonds', 'clubs', 'hearts']
```

### (4)
```python
>>> self._cards = [Card(rank, suit) for suit in self.suits for rank in self.ranks]
>>> print(self._cards)
Card(rank='2', suit='spades')
Card(rank='3', suit='spades')
Card(rank='4', suit='spades')
Card(rank='5', suit='spades')
...
...
Card(rank='K', suit='hearts')
Card(rank='A', suit='hearts')
```
### (5)
len(collections)를 사용하면 카드의 갯수를 출력하기 위해 **\_\_len\_\_** 함수를 구현한다.
```python
>>> deck = FrenchDeck() 
>>> len(deck)
52
```

### (6)
보통 deck[0]과 deck[-1]은 첫번째 카드와 마지막 카드를 나타낸다. 이를 구현하기 위해선 **\_\_getitem\_\_**를 제공하기만 하면 된다.
  
  

특별히 구현한 메서드라곤 \_\_len\_\_과 \_\_getitem\_\_밖에 없다. 만약 덱에서 랜덤하게 카드를 선택하고 싶으면? 별도로 구현할 필요 없다. 파이썬엔 시퀀스에서 랜덤하게 아이템을 고르는 함수가 이미 있다. **random.choice**를 사용하면 된다.

```python
>>> from random import choice
>>> choice(deck)
Card(rank='3', suit='hearts')
>>> choice(deck)
Card(rank='K', suit='spades')
>>> choice(deck)
Card(rank='2', suit='clubs')
```

특별한 메서드를 사용하여 파이썬의 데이터 모델의 특징을 극대화하면 두 가지 장점이 있다.

 - 특정 기능의 메서드 명을 외우지 않아도 된다. ( .size(), .length()가 아닌 len(collections)를 쓰면 된다.)
 - 파이썬 기본 라이브러리를 이용할 수 있다. 바퀴를 재발명할 필요없다. (random.choice)


더 큰 장점은 따로 있다.
**\_\_getitem\_\_**는 `[ ]`연산자에 대응하기 때문에, **\_\_getitem\_\_**를 구현하기만 하면 자동으로 슬라이싱도 지원된다. 앞선 예제에서 슬라이싱을 이용하여 특정 카드를 선택하는 코드를 구현해보자. Ace카드만 고른다면, 12번째 카드에서 13개의 카드를 건너뛰며 고르면 된다.

```python
>>> deck[:3]
[Card(rank='2', suit='spades'), Card(rank='3', suit='spades'), Card(rank='4', suit='spades')]
>>> deck[12::13]
[Card(rank='A', suit='spades'), Card(rank='A', suit='diamonds'), Card(rank='A', suit='clubs'), Card(rank='A', suit='hearts')]
```

**\_\_getitem\_\_**를 구현했을 뿐인데, 덱 객체는 iterable하다.
```python
>>> for card in deck: 
...     print(card)

Card(rank='2', suit='spades')
Card(rank='3', suit='spades')
Card(rank='4', suit='spades')
... 생략 ...
```

iterable하므로, reverse도 가능하다.
```python
>>> for card in reversed(deck):
...     print(card)

Card(rank='A', suit='hearts')
Card(rank='K', suit='hearts')
Card(rank='Q', suit='hearts')
... 생략 ...
```


**\_\_contains\_\_**를 따로 구현하지 않으면, **in**연산자는 순차적으로 스캔하며 맴버 테스트를 수행한다. 앞선 예제에서 구현한 FrenchDeck 클래스도 **in** 연산이 작동한다. iterable하기 때문이다.

```python
>>> Card('Q', 'hearts') in deck
True
>>> Card('7', 'beasts') in deck
False
``` 

정렬을 해보자. 보통 카드에선 rank로 먼저 정렬하고, 같은 rank에선 suit로 정렬한다. rank에선 ace가 가장 높고, suit에선 spaces, hearts, diamonds, clubs 순이다. 
```python
suit_values = dict(spades=3, hearts=2, diamonds=1, clubs=0)

def spades_high(card):
  rank_value = FrenchDeck.ranks.index(card.rank)
  return rank_value * len(suit_values) + suit_values[card.suit]
```
```python
>>> for card in sorted(deck, key=spades_high):
...     print(card)

Card(rank='2', suit='clubs')
Card(rank='2', suit='diamonds')
Card(rank='2', suit='hearts')
... (46 cards ommitted)
Card(rank='A', suit='diamonds')
Card(rank='A', suit='hearts')
Card(rank='A', suit='spades')
```

FrenchDeck는 object를 암시적으로 상속받았기 때문에, 함수들은 상속되지 않았다. 그럼에도 \_\_len\_\_과 \_\_getitem\_\_을 구현해서 이터레이션이나 슬라이싱 같은 코어 기능을 이용할 수 있게 되었다. 앞선 예제에선 random.choice, reversed, sorted와 같은 표준 라이브러리의 기능을 이용하였다.

> FrenchDeck는 random의 shuffling을 이용할 수 없다. 왜냐하면, random.shuffle는 원본 데이터를 수정해야하는데, 이번 예제에선 \_\_setitem\_\_을 구현하지 않았다.


## How special methods are used
스페셜 메서드는 파이썬 인터프리터에 의해서 호출된다. len(my\_object)는 파이썬 인터프리터에 의해 \_\_len\_\_()가 호출된다.  
  
list, str, bytearray과 같은 빌트인 타입은 다르다. CPython은 len()의 경우 \_\_len\_\_()를 호출하지 않고, size에 해당하는 값을 바로 리턴하도록 구현되었다. 메서드를 호출하는 것보단, 값을 바로 리턴하는 것이 속도가 빠르다.  
  
꽤 많은 경우, 스페셜 메서드는 묵시적으로 호출된다. `for i in x:` 구문은 iter(x)가 호출되고, iter(x)는 인터프리터에 의해 x.\_\_iter\_\_()를 호출된다.  
  
보통의 경우, 스페셜 메서드를 직접 호출하는 일은 없다. 스페셜 메서드를 명시적으로 호출하는 경우 보단, 재정의 해야 한다. 거의 유일하게 스페셜 메서드가 사용자에 의해 직접 호출되는 경우는 \_\_init\_\_ 구현체에서 상위 클래스의 생성자를 호출하는 경우이다. 

만약 스페셜 메서드를 호출하고 싶으면, 스페셜 메서드에 해당하는 len, iter, str과 같은 빌트인 함수를 대신 호출하는 편이 낫다. 이런 빌트인 함수는 대응하는 스페셜 메서드를 호출하지만, 스페셜 메서드를 직접 호출하는 경우보다 더 좋다. 빌트인 타입의 경우에 더 빠르게 수행된다.  
  
\_\_foo\_\_같은 이름은 사용하지 말자. 나중의 버전에서 이름이 충돌 날 수 있다.


## Emulating numeric types
Vector(2, 4) + Vector(2, 1)의 결과는 Vector(4, 5)여야 한다.
```python
>>> v1 = Vector(2, 4)
>>> v2 = Vector(2, 1)
>>> v1+v2 
Vector(4, 5)
```
abs 빌트인 함수는 정수, 부동수의 절대값을 반환한다. Vector의 절대값은 다음과 같다.
```python
>>> v = Vecotr(3, 4)
>>> abs(v)
5.0
```
\* 연산자는 스칼라 곱을 수행해야한다.
```python
>>> v*3
Vector(9, 12)
>>> abs(v * 3)
15.0
```
다음에 나오는 코드는 Vector 클래스를 구현한 것이다. \_\_repr\_\_, \_\_abs\_\_, \_\_add\_\_, \_\_mul\_\_ 스페셜 메서드를 구현하였다.

```python
from math import hypot

class Vector:
  def __init__(self, x=0, y=0):
    self.x = x
    self.y = y

  def __repr__(self):
    return 'Vector(%r, %r)' % (self.x, self.y)

  def __abs__(self):
    return hypot(self.x, self.y)

  def __bool__(self):
    return bool(abs(self))

  def __add__(self, other):
    x = self.x + other.x
    y = self.y + other.y
    return Vector(x, y)

  def __mul__(self, scalar):
    return Vector(self.x * scalar, self.y * scalar)
```

## String representation
http://stackoverflow.com/questions/1436703/difference-between-str-and-repr-in-python

## Arithmetic operators
\_\_add\_\_와 \_\_mul\_\_의 사용법을 보여주기위해 '+'와 '*' 연산자를 구현하였다. 두 경우 모두 새 객체를 생성해서 반환한다. 피연산자를 수정하지 않았다. 중위 연산자는 보통 피연산자가 수정되지 않고, 결과로 새 객체가 반환되는 것을 기대한다. 


## Boolean value of a custom type
and, or, not 등의 피연산자나 if문, while문에 bool 타입 이외의 객체도 올 수 있다. x가 참인지 거짓인지 결정할 때, 파이썬은 항상 참 또는 거짓을 반환하는 bool(x) 함수를 사용한다.
기본적으로 사용자가 정의한 클래스의 인스턴스는 \_\_bool\_\_이나 \_\_len\_\_가 구현되어있지 않더라도 참으로 간주한다. bool(x)는 x.\_\_bool\_\_()를 호출하고 그 결과값을 사용한다. 만약 \_\_bool\_\_이 구현되더 있지 않다면, 파이썬은 x.\_\_len\_\_()을 호출한다. 그리고 만약 0을 반환하면, 거짓으로 간주한다. 그 외의 경우는 참으로 간주한다.

이번 장에서 \_\_bool\_\_ 구현은 매우 쉽다. 벡터의 크기가 0이면 거짓을 반환하고, 그 외의 경우는 모두 참을 반환한다. 벡터의 크기값을 bool(abs(self))를 이용해서 boolean으로 변환한다. \_\_bool\_\_는 항상 boolean을 반환해야 한다.

> Vector.\_\_bool\_\_를 더 간단하게 구현하는 방법은 다음과 같다.
```python
def __bool__(self):
  return bool(self.x or self.y)
```
가독성은 더 떨어지지만, abs와 \_\_abs\_\_ 호출과 제곱 연산, 제곱근 연산을 안해도 된다. or는 두 피연산자 중 하나를 반환하고, \_\_bool\_\_는 반드시 boolean을 반환해야하기 때문에, 명시적으로 bool을 호출해야 한다. 

## Overview of special methods

파이썬 레퍼런스인 [Data Model](https://docs.python.org/3/reference/datamodel.html)에 83개의 스페셜 메서드와 47개의 연산자 구현이 설명되어 있다. 다음 표에서 스페셜 메서드와 연산자를 정리하였다.

[생략]

## Why len is not a method
이 질문에 대해 코어 개발자인 Raymond Hettinger는 "실용성이 순수성 보다 우선한다"는 파이썬의 철학을 인용하여 답하였다. 앞서 len(x)가 빌트인 타입에선 얼마나 빠르게 작동하는지 설명하였다. CPython 구현체에선 빌트인 객체는 메서드를 호출하지 않고 C 구조체에서 길이에 해당하는 필드 값을 읽어 반환한다. 컬렉션에서 아이템의 개수를 얻는 것은 대부분 공통적인 연산이고, 효율적으로 작동해야 한다.. str, list, memoryview 등과 같은 타입의 기본 연산이다.

반면에 len는 메서드를 호출하지 않는데, 이유는 abs처럼 파이썬 데이터 모델의 일부분으로 취급되기 때문이다. 스페셜 메서드인 \_\_len\_\_ 덕분에 커스텀 오브젝트도 len 이 동작하도록 만들어야 한다. 이것은 효율성과 언어의 일관성 사이의 절충안 이다. 파이썬의 철학인 "특별함은 룰을 깨야할 정도로 특별하지 않다." 역시 같은 맥락이다.



