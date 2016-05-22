OOP에 익숙한 사람들은 Collection.len() 이 아닌 len(Collection)이 어색할 수 있다.

특별한 문법에 의해 호출되는 메서드가 있다. 이런 메서드는 이름이 항상 언더바 두개로 시작해서 언더바 두개로 끝난다.(i.e. **\_\_getitem\_\_**)
예를들면 obj[key]는 **\_\_getitem\_\_**이라는 메서드를 호출하는걸로 구현된다. my_collection[key]를 평가할때, 인터프리터는 my_collection.\_\_getitem\_\_(key)를 호출한다.

 - iteration
 - collections
 - attribute access
 - operator overloading
 - function and method invocation
 - object creation and destruction
 - string representation and formatting
 - managed contexts (i.e. **with** blocks)

> 특별한 메서드를 매직 메서드라고 부르기도 한다. 하지만 \_\_getitem\_\_ 같은 메서드는 "under-under-getitem"이라고 부르면 특별한 의미를 갖는 \_\_x와 혼동될 수 있어서 "under-under-getitem-under-under"라고 불러야 하는데, 너무 길다. 그래서 "dunder-getitem"이라고 부르겠다. 이런 메서드들은 _dunder method_라고 부르자.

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
Python 2.6부터 **napedtyple**를 사용할 수 있는데, 별도의 메서드 호출 없이 특정 필드에 접근할 수 있는 객체를 만들 수 있게 한다.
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
  
  

특별히 구현한 메서드라곤 \_\_len\_\_과 \_\_getitem\_\_밖에 없다. 만약 덱에서 랜덤하게 카드를 선택하고 싶으면? 별도로 구현할 필요 없다. 파이썬엔 시퀀스에서 랜덤하게 아이템을 고르는 함수가 이미 있다. **random.choice**를 하용하면 된다.

```python
>>> from random import choice
>>> choice(deck)
Card(rank='3', suit='hearts')
>>> choice(deck)
Card(rank='K', suit='spades')
>>> choice(deck)
Card(rank='2', suit='clubs')
```

특별한 메서드를 사용하여 파이썬의 데이터 모델의 특징을 극대화하면 두가지 장점이 있다.

 - 특정 기능의 메서드 명을 외우지 않아도 된다. ( .size(), .length()가 아닌 len(collections)를 쓰면 된다.)
 - 파이썬 기본 라이브러리를 이용할 수 있다. 바퀴를 재발명할 필요없다. (random.choice)


