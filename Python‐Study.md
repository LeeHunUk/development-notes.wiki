# Python Study

## 목록
> [1. 가상환경](#1-가상환경)   
> [2. 자료형과 변수](#2-자료형과-변수)   
> [3. 연산과 연산자](#3-연산과-연산자)   
> [4. 제어문](#4-제어문)   
> [5. 함수](#5-함수)   
> [6. 튜플과 딕셔너리](#6-튜플과-딕셔너리)   
> [7. 클래스](#7-클래스)   
> [8. 모듈](#8-모듈)   
> [9. 파일 입출력](#9-파일-입출력)   
> [10. 예외처리](#10-예외처리)   
> [11. 자료형 심화](#11-자료형-심화)   
> [12. 함수 중급](#12-함수-중급)   
> [13. 클래스2](#13-클래스2)   
> [14. 정규표현식](#14-정규표현식)   
> [15. 동시성과 병렬성](#15-동시성과-병렬성)   
> [16. 함수 고급](#16-함수-고급)   

## 1. 가상환경

1. [파이썬 다운로드](https://www.python.org/downloads/)에서 파이썬 설치
2. 가상환경 설정 (virtualenv 외 다른 가상환경을 사용하여도 무방합니다.)   
   ex) pyenv( 3.8에서 제거 ), venv, pyenv-virtualenv ...
```sh
# 가상환경 설치 (가상환경명은 보통 venv를 사용합니다.)
User $ pip3 install virtualenv virtualenvwrapper
User $ python3 -m virtualenv --python=python3 가상환경명

# Window 실행
User $ cd 가상환경명/Scripts
User $ activate

# Mac 실행
User $ source 가상환경명/bin/activate
```

## 2. 자료형과 변수

## 자료형

### 숫자 데이터

```python
# 1. 정수형(integer:int) : 소수점이 없는 수
print(1, 3, 0, -1) # 예시

# 2. 실수형(float) : 소수점이 있는 수
print(1.1, 3.14, -1.4) # 예시
```

### 문자열

```python
# "(큰따옴표) 또는 '(작은따옴표)로 문자열의 시작과 끝을 나열한 형태
print("문자열 자료형입니다.")
print('문자열 자료형입니다.')
```

### 불린형

```python
# True(참) or False(거짓)
print(True, False)
```

### 참고
```python
# 중간 출력 : sep, 마지막 출력 : end
print(1, 1, 3, sep="|", end="")
print("END")
```

## 변수

> 데이터를 저장할 공간이며 언제든지 변경할 수 있다. ex) 변수이름 = 데이터

### 규칙

```
- 데이터를 표현할 수 있는 이름으로 짓는다.
- 문자부터 시작해야 한다.
- 대소문자는 구분한다.
- _로 시작할 수 있다.
- 미리 예약된 키워드는 사용할 수 없다.
```

### 사용 예시

```python
# 변수이름 = 데이터
name = "master"
level = 5
health = 800
attack = 90

print(name, level, health, attack)

# 변수 데이터 변경
level = 6
health = health + 100
attack = 101

print(name, level, health, attack)
```

## 3. 연산과 연산자

## 연산

> 수나 식을 일정한 규칙에 따라 계산하는 것

### 대입연산

```python
# 변수이름 = 데이터
name = 'Lee-HunUk'
```

### 산술연산

```python
# 숫자 연산
x, y = 5, 2

# 더하기(+), 빼기(-), 곱하기(*), 나누기(/)
print(x + y, x - y, x * y, x / y, sep="|")

# 몫(//), 나머지(%), 제곱(**)
print(x // y, x % y, x ** y, sep="|")

# 문자 연산
a, b = "지금은 ", "파이썬 공부 중 입니다."

print(a + b, a * 3)

# 복합할당연산자
level = 10
level += 1 # 1 증가

health = 2000
health -= 300 # 300 감소

attack = 300
attack *= 1.5 # 1.5배 증가

print(level, health, attack)

attack /= 1.5 # 1.5배 감소

print(level, health, attack)
```

### 비교연산

```python
# 크다(>), 작다(<), 크거나 같다(>=), 작거나 같다(<=), 같다(==), 다르다(!=)
print(2 > 3) # False
print(15 < 30) # True
print(2 >= 3) # False
print(3 <= 3) # True
print(2 == 3) # False
print(2 != 3) # True
```

### 논리연산

```pytho
# 모두(and), 하나라도(or), 아니라면(not)
print(4 < 6 and 10==10) #True and True -> True
print(4 < 6 and 10!=10) #True and False -> False
print(4 < 6 or 10!=10) #True and False -> True
print(not 5==5) # not True -> False
```

### 멤버십연산

```python
# 포함(in), 미포함(not in)
print("a" in "abc") # 포함 -> True
print("a" in "bcㅇ") # 미포함 -> False
print("a" not in "abc") # 포함 -> False
```

## 입력과 자료형변환

> 사용자로부터 데이터를 입력 받는 함수

### 사용법

```python
# 1. 입력받기
# input("입력할 시 출력할 메세지")

# 2. 자료형 변환
# int(input("입력할 시 출력할 메세지"))

# 예시 1
x = input("숫자를 입력하세요!")
y = input("다음 숫자를 입력하세요!")

print(x + y) # 문자로 취급

# int 함수로 변환
a = int(input("숫자를 입력하세요!"))
b = int(input("다음 숫자를 입력하세요!"))

print(a + b)

# 예시 2
year = int(input("태어난 연도를 입력하세요>>>"))

print(f"현재나이는 {2023-year+1}세 입니다.") # 2023 기준
```

## 4. 제어문

## 제어문이란?

> 프로그래밍에서 조건을 판단하여 해당 조건에 맞는 상황을 수행하는 데 쓰는 것

### 조건문

> 조건에 따라 실행할 명령이 달라 지는 것

```python
origin_pass = "1234"
input_pass = input("패스를 입력하세요>>")

if input_pass == origin_pass:
    print("성공") # 조건 성공 시
elif input_pass=="":
    print("비어있습니다.") # 조건 이외의 다른 조건
else:
    print("실패") # 모두 아닐 시
```

### 리스트 자료형

> 숫자 모음을 숫자나 문자열로 표현하기 위해 리스트를 사용하고, 리스트명 = [데이터, 데이터]로 표현한다.

```
- 추가 : 리스트.append(데이터) or 리스트.insert(인덱스, 데이터)
- 할당 : 리스트[인덱스] = 데이터 
- 삭제 : del 리스트[인덱스] or 리스트.remove(데이터) or 리스트.pop()
- 슬라이싱 : 리스트[시작: 끝+1]
- 길이 : len(리스트)
- 정렬 : 리스트.sort()
- 뒤집기 : 리스트.reverse()
- 위치반환 : 리스트.index(데이터)
- 포함 개수 : 리스트.count(데이터)
- 확장 : 리스트.extend(리스트)
```
```python
# 1. 리스트 만들기
animals = ["강아지", "고양이", "뱀"] # 인덱스는 0부터 시작하여 0, 1, 2가 된다.
plus_animals = ["토끼", "사자"] # 인덱스는 0부터 시작하여 0, 1이 된다.

# 추가
animals.append("말")

print(animals)

# 인덱스 2번에 기린 추가
animals.insert(2, "기린")

print(animals)

# 변경
animals[3] = "코알라"

print(animals)

# 삭제
del animals[4] # 인덱스 삭제
animals.remove("기린") # 데이터 삭제
animals.pop() # 마지막 삭제

print(animals)

# 확장
animals.extend(plus_animals)

print(animals)

# 정렬
animals.sort()

print(animals)

# 뒤집기
animals.reverse()

print(animals)

print(len(animals)) # 길이
print(animals[1:3]) # 슬라이싱
print(animals.index("강아지")) # 위치
print(animals.count("강아지")) # 강아지 개수
```

### 반복문

> 반복적인 작업을 코드로 작성하기 위해서 사용

```python
# while문 : 보통 반복 횟수가 정해지지 않았을 때 사용한다.

# 예시 1
i = 0
while i < 10: # 조건식
    print(f"{i}번째 반복") # 반복할 명령

    i += 1 # 증감식

# 예시 2
while True:
    x = input("종료하려면 exit를 입력하여 주세요>>") # 반복할 명령

    if x == "exit":
        break        # 반복 종료

# for문 예제
for 변수 in 시퀀스 자료형(순서가 있는 자료형, 리스트 또는 튜플, 문자열, 딕셔너리, range 객체):
    수행할 문장1
    수행할 문장2
    ...
```

## 5. 함수

## 함수

> 어떤 작업을 수행하는 코드를 모아 이름을 붙인 것

### 사용하는 이유

```
 - 재사용성이 좋다.
 - 유지보수가 편리하다.
 - 가독성이 좋아진다.
```

### 사용법

```python
# 정의하기
def 함수이름():
   명령블록

# 호출하기
함수이름()

# 매개변수 o
def 함수이름(매개변수1, 매개변수2):
   명령블록

# 호출하기
함수이름(인자1, 인자2)

# 반환값 o
def 함수이름():
   명령블록

   return 반환값

# 호출하기
함수이름()
```

### 사용 예시

```python
# 함수를 사용하지 않는 경우
print('안녕하세요, Lee님')
print('현재 사용 기간이 15일 남았습니다.')


# 함수를 사용한 경우
def printMessage(name, date):
    print(f'안녕하세요, {name}님')
    print(f'현재 사용 기간이 {date}일 남았습니다.')

printMessage('Lee', 15)

# 기본형

# 1. 정의하기
import random

def printHello():
    print("Hello")

printHello()  # 호출

# 2. 매개변수가 있는 함수
def sum(a, b):
    print(a + b)

sum(3, 4)  # 호출

# 3. 반환값이 있는 함수
def getRandom():
    number = random.randint(1, 10)

    return number

print(getRandom())

# 4. 매개변수와 반환값이 있는 함수
def add(a, b):
    result = a + b

    return result

print(add(5, 6))
```

## 6. 튜플과 딕셔너리

## 튜플이란?

```
- 시퀀스 자료형
- 수정, 추가, 삭제가 불가능한 리스트
- 메모리 사용이 효율적
- 읽기만 가능하기 때문에 데이터 손실 염려가 없다.
- 형태 : 튜플 = (데이터, 데이터, 데이터)
```

### 사용 예시

```python

# 리스트 < - > 튜플
# 변수명 = tuple(리스트), 변수명 = list(튜플)
x = list(range(10))

a = tuple(x)
b = list(a)

# 패킹 : 여러개의 데이터를 하나의 변수에 할당하는 것
# 변수명1 = 3, 4, 5 
numbers = 3, 4, 5

# 언패킹 : 컬렉션의 각 데이터를 각각의 변수에 할당하는 것
# 변수명2, 변수명3, 변수명4 = 변수명1 
c, d, e = numbers

# 튜플 함수 : 수정 및 추가 및 삭제가 불가능!!

# 인덱스 값 구하기 : 튜플[인덱스]
# 인덱스 구하기 : 튜플.index(데이터)
print(a[0])
print(a.index(0))

# 슬라이싱 : 튜플[시작:끝+1]
print(a[0:1])

# 값 개수 : 튜플.count(데이터)
print(a.count(3))

# 최대, 최소 : max(튜플), min(튜플)
print(max(a), min(a))

# 합계 : sum(튜플)
print(sum(a))
```

## 딕셔너리란?

```
- 시퀀스 자료형
- 키와 데이터를 가지고 있는 사전형 자료형
- 사전 형태의 자료를 만들 때 편리
- 형태 : {키1:데이터1, 키2:데이터2} # 데이터가 시퀀스일수도 있음.
```

### 사용 예시

```python
# 딕셔너리 만들기
stock = {'삼성전자': 82000, 'LG전자': 150000, '기업은행':70000}

stocks = {'삼성전자': [81000, 82000, 83000, 84000]}

# 접근하기, 할당하기, 삭제하기
print(stock['삼성전자'])
stock['삼성전자'] = 83000
del stock['삼성전자'] 

# 모두 삭제 : 딕셔너리.clear()
stocks.clear()
print(stocks)

# 딕셔너리 함수 (Key&Value, Key, Value)
print(stock.items())
print(stock.keys())
print(stock.values())

# key 유무 : '키' in 딕셔너리
print('LG전자' in stock)

# key로 value 얻기 : 딕셔너리.get('키')
print(stock.get('기업은행'))
```

## 7. 클래스

## 클래스

### 정의

```python
- 클래스 : 객체를 만들기 위한 설계도
  - 객체 : 설계도로부터 만들어낸 제품
  - 상속 : 클래스들에 중복된 코드를 제거하고 유지보수를 편하게 하기 위해서 사용
          - 부모클래스 <- 자식클래스
```

### 사용법

```python
# 클래스를 사용하는 경우
class 클래스명:

    # 생성자 : 인스턴스를 만들 때 호출되는 메서드
    def __init__(self, 매개변수1, 매개변수2):
        self.매개변수1 = 매개변수1
        self.매개변수2 = 매개변수2

    def 함수명(self):
        print(f'{self.매개변수1}, {self.매개변수2}')

# 호출
변수명 = 클래스명(인자1, 인자2)

변수명.함수명()

# 상속
class 자식클래스(부모클래스):
   pass
   # 추가 함수 설정 가능
   # 메서드 오버라이딩도 가능
```

### 사용 예시

```python
# 클래스를 사용하지 않는 경우
champion1_name = '이즈리얼'
champion1_health = 700
champion1_attack = 90

print(f"{champion1_name}님 소환사의 협곡에 오신 것을 환영합니다.")

def basic_attack(name, attack):
    print(f'{name} 기본공격 {attack}')

basic_attack(champion1_name, champion1_attack)

# 클래스를 사용하는 경우
class Champion:

    # 생성자 : 인스턴스를 만들 때 호출되는 메서드
    def __init__(self, name, health, attack):
        self.name = name
        self.health = health
        self.attack = attack
        print(f'{name}님 소환사의 협곡에 오신 것을 환영합니다.')

    def basic_attack(self):
        print(f'{self.name} 기본공격 {self.attack}')


ezreal = Champion('이즈리얼', 700, 90)

ezreal.basic_attack()

# 상속
# 부모 클래스
class Monster:
    max_num = 10000  # 클래스 변수 : 인스턴스들이 모두 공유하는 변수
    
    # 생성자 : 인스턴스를 만들 때 호출되는 메서드
    def __init__(self, name, health, attack):
        self.name = name
        self.health = health
        self.attack = attack

    # 메서드
    def move(self):
        print(f'[{self.name}] 지상에서 이동하기')


# 자식 클래스
class Wolf(Monster):
    pass

class Shark(Monster):
    def move(self):  # 메서드 오버라이딩
        print(f'[{self.name}] 헤엄치기')

class Dragon(Monster):
    def __init__(self, name, health, attack):
        super().__init__(name, health, attack)
        self.skills = ('불뿜기', '날개치기')

    def move(self):  # 메서드 오버라이딩
        print(f'[{self.name}] 날기')

    def skill(self):
        print(f"[{self.name}] 스킬 사용 {self.skills[random.randint(0, 2)]}")


dragon = Dragon('드래곤', 1500, 200)
dragon.move()
dragon.skill()
```

## 8. 모듈

## 모듈이란?

### 정의

```
- 함수나 변수 또는 클래스를 모아 놓은 파일
- 모듈은 다른 파이썬 프로그램에서 불러와 사용할 수 있게끔 만든 파이썬 파일이라고도 할 수 있다.
- 프로그램 기능별로 파일을 나누어서 유지보수 등 관리를 편하게 하기 위해서 사용
```

### 사용법

```python
# 외부 모듈은 pip install 모듈이름 후 사용
import 모듈이름
from 모듈이름 import 함수1, 함수2

모듈이름.변수
모듈이름.함수()
```

## 9. 파일 입출력

## 파일 입출력

### 사용하는 이유

```
- 파일로부터 데이터를 읽어와서 프로그램에 사용하기 위해
- 프로그램에서 만든 데이터를 파일 형태로 저장하기 위해
```

### 파일 열기 모드

```
- w : 쓰기 모드
- a : 추가 모드
- r : 읽기 모드
```

### 사용법

```python
# 파일 열기 > 파일 작업 > 파일 닫기
파일객체 = open("파일이름", "파일모드")
파일객체.write(데이터) or 변수 = 파일객체.read()
파일객체.close()

# with 구문
with open("파일이름", "파일모드") as 파일객체:
   변수명 = 파일객체.read()
```

## 10. 예외처리

## 예외처리

> 프로그램 실행 중에 발생하는 에러를 미연에 방지

### 사용 방법

```python
try:
   예외가 발생할 수 있는 코드
except:
   예외 발생 시 실행할 코드
else:
   예외 발생하지 않은 경우 실행할 코드
finally:
   항상 실행할 코드
```

### 예외 만들기

```python
class 예외(Exception):
   def __init__(self):
      super().__init__("에러 메세지")
```

## 11. 자료형 심화

## 문자열 다루기

### 문자열 메서드

```python
# 소문자를 대문자로 바꾸는 방법
문자열.upper()

# 대문자를 소문자로 바꾸는 방법
문자열.lower()

# 문자열 변경
문자열.replace("변경 전 문자", "변경 후 문자")

# 문자열 위치 찾기
문자열.find("찾을 문자")

# 문자열 개수
문자열.count("찾을 문자")

# 문자열 분리
문자열.split()
OR
문자열.split("구분자")

# 문자열 연결
"".join([문자열1, 문자열2,...])
OR
"구분자".join([문자열1, 문자열2,...])

# 공백 삭제
공백 문자열.lstrip() # 왼쪽
공백 문자열.rstrip() # 오른쪽
공백 문자열.strip() # 양쪽
```

### 문자열 포매팅

```python
# format 메서드
"{인덱스}{인덱스}".format("데이터","데이터")

# f-string
f"{데이터}...{데이터}"
```

## 리스트 다루기 : CH 03. 제어문편 참조   

### 리스트 내포

```python
# for문 사용
[표현식 for 변수 in 순회가능한 데이터]

# if 문
[표현식 for 변수 in 순회가능한 데이터 if 조건식]
```

### 사용 예시

```python
# 리스트 메서드

# 리스트 데이터 삭제
fruits = ['apple', 'orange', 'mango']
del fruits[1]
print(fruits)

# 리스트 정렬
numbers = [5, 1, 2, 8, 3]
numbers.sort()
print(numbers)

# enumerate
titles = ['출석!!', '출석인증합니다!', '출석이요!!']

for index, title in enumerate(titles, 1):
    print(f'{index} 번째 글입니다. 제목 : {title}')
```

## 할당과 복사

```python
# 변수가 데이터를 가리킨다. 
# y 변경 시 x도 변경
x = [1, 2, 3, 4, 5]
y = x

# 따라서 복사를 하려면 다음을 사용하여야 한다.
x = [1, 2, 3, 4, 5]
y = x.copy()

# 다차원 리스트일 경우
x = [[1, 2], [3, 4, 5]]
import copy
y = copy.deepcopy(x)
```

## 12. 함수 중급

## 매개변수

> 함수에 입력으로 전달된 값을 받는 변수

### 위치 매개변수

```python
"""
- 가장 기본적인 매개변수
- 함수를 호출할 때 순서대로 데이터(인자)를 넘겨줘야 한다.
- 다른 매개변수와 함께 쓸 때는 항상 맨 앞에 써야 한다.
"""

def my_func(a, b):
    print(a, b)

my_func(2, 3)
```

### 기본 매개변수

```python
"""
- 매개변수의 기본적인 값
- 함수를 정의할 때 매개변수의 기본 값을 지정할 수 있다.
"""

def post_info(title, content='내용없음'):
    print('제목 :', title)
    print('내용 :', content)

post_info('출석합니다!')
```

### 키워드 매개변수

```python
"""
- 함수 호출 시에 키워드를 붙여 호출한다.
- 매개변수의 순서를 지키지 않아도 된다.
"""

def post_info(title, content):
    print('제목 :', title)
    print('내용 :', content)

post_info(content='없어요', title='여자친구 만드는 방법')
```

### 위치 가변 매개변수

```python
"""
- 가변 매개변수 = 개수가 정해지지 않은 매개변수
- 매개변수 앞에 *가 붙는다.(튜플형)
"""

def print_fruits(*args):
    for arg in args:
        print(arg)

print_fruits('apple', 'orange', 'mango', 'grape')
```

### 키워드 가변 매개변수

```python
"""
- 가변 매개변수 = 개수가 정해지지 않은 매개변수
- 매개변수 앞에 **가 붙는다.(딕셔너리형)
"""

def comment_info(**kwargs):
    for key, value in kwargs.items():
        print(f'{key} : {value}')

comment_info(name='파린이', content='정말 감사합니다!')
```

### 매개변수 작성 순서

```python 
# 위치 - 기본 - 위치 가변 - 키워드(기본) - 키워드 가변
def post_info(*tags, title, content, **kwargs):
    print(f'제목 : {title}')
    print(f'내용 : {content}')
    print(f'태그 : {tags}')

post_info('#파이썬', '#함수',title='파이썬 함수 정리!', content='다양한 매개변수 정리합니다.')
```

## 람다 함수란?

```python
- 이름을 지을 필요도 없을 간단한 형태의 함수
- 다른 함수의 인자로 넣을 수 있다.
- 코드가 간결해지고, 메모리가 절약된다.
```

### 사용 예시

```python
# 함수, 호출하기
# lambda 매개변수 : 결과
# lambda 매개변수 : 결과(인자)

# 기존 함수
def minus_one(a):
    return a-1

# 람다 함수 - 이름이 필요없는 간단한 함수
lambda a : a-1

# 람다 함수 호출방법 1. 함수 자체를 호출
print((lambda a : a-1)(10))

# 람다 함수 호출방법 2. 변수에 담아서 호출
minus_one_2 = lambda a : a-1
print(minus_one_2(100))

# 람다 함수에서 if 문 사용

# 기존 함수
def is_positive_number(a):
    if a > 0:
        return True
    else:
        return False

# 람다 함수
lambda a : True if a > 0 else False

# 람다 함수 호출 (1)
print((lambda a : True if a > 0 else False)(-2))

# 람다 함수 호출 (2)
is_positive_number = lambda a : True if a > 0 else False
print(is_positive_number(2))
```

## map, filter 함수

### 사용 예시

```python
# map 함수, filter 함수
# map(함수, 순서가 있는 자료형)
# filter(함수, 순서가 있는 자료형)

# 1. map 함수
# - 사용이유
# 기존 리스트를 수정해서 새로운 리스트를 만들때

# - 사용방법
# map(함수, 순서가있는자료형)
print(list(map(int, ['3', '4', '5', '6'])))

# - 예제
# 리스트 모든 요소의 공백 제거
items = ['  로지덱마우스  ', '  앱솔키보드  ']

# 1) for 사용
# for i in range(len(items)):
#     items[i] = items[i].strip()
# print(items)

# 2) map 사용
# def strip_all(x):
#     return x.strip()
# items = list(map(strip_all, items))
# print(items)

# 3) 람다 함수 사용
items = list(map(lambda x : x.strip(), items))
print(items)

# 2. filter 함수
# - 사용 이유
# 기존 리스트에서 조건을 만족하는 요소만 뽑고 싶을 때

# - 사용 방법
# filter(함수, 순서가있는자료형)
def func(x):
    return x < 0
print(list(filter(func, [-3, -2, 0, 5, 7])))

# - 예제
# 리스트에서 길이가 3이하인 문자들만 필터링
animals = ['cat', 'tiger', 'dog', 'bird', 'monkey']

# 1) for 사용
# result = []
# for i in animals:
#     if len(i) <= 3:
#         result.append(i)
# print(result)

# 2) filter 사용
# def word_check(x):
#     return len(x) <= 3
# result = list(filter(word_check, animals))
# print(result)

# 3) 람다 함수 사용
result = list(filter(lambda x : len(x) <= 3, animals))
```

## 13. 클래스2

## 클래스 

> [7. 클래스 참고](#7-클래스)

### 절차 지향 VS 객체 지향

```sh
# 절차 지향 프로그래밍 ( 규모가 작은 경우 )
- 기능들을 어떤 순서로 처리할 것인가에 초점을 맞춘다.

# 객체 지향 프로그래밍 ( 규모가 큰 경우 )
- 객체가 중심이 되고, 객체를 정의하고 객체 간 상호작용에 초점을 맞춘다.
```

### 여러가지 속성

```
# 인스턴스 속성
- 객체마다 다르게 가지는 속성
- 클래스 안 : self.속성명
- 클래스 밖 : 객체명.속성명

# 클래스 속성
- 모든 객체가 공유하는 속성

# 비공개 속성
- 클래스 안에서만 접근 가능한 속성
- self.__속성명으로 사용
```

### 여러가지 메서드

```
# 인스턴스 메서드 (instance method)
- 인스턴스 속성에 접근할 수 있는 메서드
- 항상 첫번째 파라미터로 self를 갖는다.

# 클래스 메서드 (class method)
- 클래스 속성에 접근하기 위해서 사용한다.
- 클래스를 의미하는 cls를 파라미터로 받는다.

# 정적 메서드 (static method)
- 인스턴스를 만들 필요가 없는 메서드
- self를 받지 않는다.
- 메서드가 인스턴스 유무와 관계없이 독립적으로 사용될 때

# 매직 메서드
- 클래스 안에 정의할 수 있는 스페셜 메서드
- 특별한 상황에 호출된다.
- __이름__의 형태로 되어있다.
```

### 상속

```
# 개념
- 클래스들의 공통된 속성과 메서드를 뽑아내서 부모 클래스를 만든다.
- 이를 자식 클래스에서 상속받아서 사용한다.

# 장점
- 코드 중복을 제거할 수 있다.
- 유지보수가 편리해 진다.
```

### 사용 예시

```python
# Unit 클래스
class Unit:
    """
    인스턴스 속성 : 이름, 체력, 방어막, 공격력
    클래스 속성 : 전체 유닛 개수
    비공개 속성
    """
    count = 0 # 클래스 속성

    # 생성자 (constructor) : 객체를 생성할 때 호출되는 메서드 (매직 메서드)
    def __init__(self, name, hp, shield, demage):
        self.name = name # self는 객체 자기 자신을 의미
        self.__hp = hp # 비공개 속성
        self.shield = shield
        self.demage = demage
        Unit.count += 1
        print(f"[{self.name}](이)가 생성 되었습니다.")

    # 객체를 출력할 때 호출되는 메서드 (매직 메서드)
    def __str__(self):
        return f"[{self.name}] 체력 : {self.hp} 방어막 : {self.shield} 공격력 : {self.demage}"

    # 인스턴스 메서드
    def hit(self, demage):
        # 방어막 변경
        if self.shield >= demage:
            self.shield -= demage
            demage = 0
        else:
            demage -= self.shield
            self.shield = 0
        
        # 체력 변경
        if demage > 0:
            if self.hp > demage:
                self.hp -= demage
            else:
                self.hp = 0
    
    # 클래스 메서드
    @classmethod
    def print_count(cls):
        print(f"생성된 유닛 개수 : [{cls.count}]개")

# 프로브 객체를 생성
probe = Unit("프로브", 20, 20, 5)

# 질럿 객체를 생성
zealot = Unit("질럿", 100, 60, 16)

# 드라군 객체를 생성
dragoon = Unit("드라군", 100, 80, 20)

# 객체의 속성 정보를 출력
print(probe, zealot, dragoon)

# 인스턴스 속성 수정
probe.demage += 1
print(probe)

# 비공개 속성 접근
probe.__hp = 9999
print(probe)

# 네임 맹글링 (name mangling)
probe._Unit__hp = 9999
print(probe)

# 전체 유닛 개수
print(Unit.count)

# 인스턴스 메서드
probe.hit(16)
print(probe)
probe.hit(16)
print(probe)

# 클래스 메서드
Unit.print_count()

# 매직 메서드 관련
print(dir(probe))

class Math:

    # 정적 메서드
    @staticmethod
    def add(x, y):
        return x + y

    @staticmethod
    def sub(x, y):
        return x - y

print(Math.add(3, 4))
print(Math.sub(3, 4))
```
### 상속
```python
from abc import *

class Item(metaclass=ABCMeta):
    """
    속성 : 이름
    메서드 : 줍기, 버리기
    """
    def __init__(self, name):
        self.name = name
    
    def pick(self):
        print(f"[{self.name}]을(를) 주웠습니다.")

    def discard(self):
        print(f"[{self.name}]을(를) 버렸습니다.")

    @abstractmethod
    def use(self):
        pass

class Weapon(Item):
    """
    속성 : 공격력
    메서드 : 공격하기
    """
    def __init__(self, name, demage):
        super().__init__(name)
        self.demage = demage

    def use(self):
        print(f"[{self.name}]을(를) 이용해 {self.demage}로 공격합니다.")

class HealingItem(Item):
    """
    속성 : 회복량
    메서드 : 사용하기
    """
    def __init__(self, name, recovery_amount):
        super().__init__(name)
        self.recovery_amount = recovery_amount

    def use(self):
        print(f"[{self.name}]을(를) 사용합니다. {self.recovery_amount} 회복")

m16 = Weapon("m16", 110)
bungdae = HealingItem("붕대", 20)

m16.use()
bungdae.use()
```

## 14. 정규표현식

## 정규표현식

> 특정한 규칙을 가진 문자열의 집합을 표현하는 데 사용하는 형식 언어

### 장점 및 단점

```
# 장점
- 문자열 추출, 유효성 검사에서 유용하게 쓰일 수 있다.
- 거의 모든 언어에서 지원(범용성이 높다)

# 단점
- 가독성이 좋지 못하다.
- 유지보수가 힘들다
```

### 사용 참고

> 참고 사이트 : https://regexr.com/639t5

```
한글 : [가-힣], 영어 : [a-zA-Z], 숫자 : [0-9]
```

### re 모듈 사용법

```python
import re

# 1. re 모듈의 메서드

str = 'love people around you, love your work, love yourself'

# 1) match : 문자열의 처음부터 검색 (결과 : 1개의 match 객체)
result = re.match('love', str)
print(result)

# 2) search : 문자열의 전체를 검색 (결과 : 1개의 match 객체)
result = re.search('people', str)
print(result)

# 3) findall : 문자열의 전체를 검색 (결과 : 문자열 리스트)
results = re.findall('love', str)
print(results)

# 4) finditer : 문자열의 전체를 검색 (결과 : match 객체 이터레이터)
results = re.finditer('love', str)
print(results)

for result in results:
    print(result)

# 5) fullmatch 패턴과 문자열이 완벽하게 일치하는지 검사
str2 = 'Hey Guys, read books'
result = re.fullmatch('.*', str2)
print(result)

# 2. match object의 메서드
result = re.search('people', str)

# 1) group() : 매칭된 문자열을 반환
print(result.group())

# 2) start() : 매칭된 문자열의 시작 위치 반환
print(result.start())

# 3) end() : 매칭된 문자열의 끝 위치 반환
print(result.end())

# 4) span() : 매칭된 문자열의 (시작, 끝) 위치 튜플을 반환
print(result.span())

# 전화번호 정규표현식 연습
# https://regexr.com/63bls

# 1. Group 그룹

# 1) 매칭되는 문자열 한개
str1 = '010-2343-3333'
result = re.match('\d{2,3}-\d{3,4}-(\d{4})$', str1)
print(result.group(1))

# 2) 매칭되는 문자열 여러개
str2 = '010-2343-7888,010-2343-1234,010-2343-5678,010-2343-9999,010-2343-2222'
results = re.finditer('\d{2,3}-\d{3,4}-(\d{4})(?=,|$)', str2)

for idx, result in enumerate(results, 1):
    print(f'{idx}. {result.group(1)}')

# 2. Substitution (교체)
str3 = '010-2343-3333'
result = re.sub('(?<=\d{3}-\d{4}-)\d{4}', '****', str3)
print(result)
```

## 15. 동시성과 병렬성

## 스레드와 프로세스

```
# 프로그램
- 작업을 수행하는 명령어 집합

# 프로세스
- 실행중인 프로그램

# 스레드
- 프로세스에서 실행되는 작업
```

### 스레드의 특징

```
- 프로세스는 기본적으로 하나의 스레드로 구성
- 경우에 따라 여러 개의 스레드로 구성이 가능하다(=>멀티스레딩)
```

### 멀티 스레딩

```
- 동시성 프로그래밍
- 동시에 실행되는 것처럼 보이는 것
- 스레드 여러 개를 번갈아 가면서 실행
```

### 멀티 프로세싱

```
- 병렬성 프로그래밍
- 실제로 작업이 동시에 실행되는 것
- 프로세스를 여러 개 만들어서 동시에 실행
```

### 멀티스레드 사용하기

```python
import threading
import time

# 스레드에서 실행할 함수
def work():
    print("[sub] start")
    keyword = input("[sub] 검색어를 입력하세요 >>>")
    print(f"[sub] {keyword}로 검색을 시작합니다...")
    print("[sub] end")

# 메인스레드 실행되는 부분
print("[main] start")

worker = threading.Thread(target=work)
worker.daemon = True # 메인이 종료되면 서브도 종료
worker.start()

print("[main] 메인 스레드는 자기할일을 합니다..")
print("[main] end")

# 주식 자동매매
# 매수, 매도

# 매수 스레드
def buyer():
    for i in range(5):
        print("[매수] 데이터 요청 중...")
        time.sleep(1)
        print("[매수] 데이터 분석 중...")
        time.sleep(1)
        print("[매수] 오!! 지금이 매수 타이밍인가!!...")
        time.sleep(1)
        print("[매수] 풀매수 가즈아!!...")
        time.sleep(1)

# 매도 스레드
def saler():
    for i in range(5): 
        print("[매도] 데이터 요청 중...")
        time.sleep(1)
        print("[매도] 데이터 분석 중...")
        time.sleep(1)
        print("[매도] 손절할까? 익절할까?...")
        time.sleep(1)
        print("[매도] 눈물을 머금고 손절합니다...")
        time.sleep(1)

# 메인 스레드
print("[메인] start")
buyer = threading.Thread(target=buyer)
saler = threading.Thread(target=saler)
buyer.start()
saler.start()

buyer.join() # 매수 스레드가 종료될때까지 메인 스레드가 기다림 
saler.join() # 매도 스레드가 종료될때까지 메인 스레드가 기다림 
print("[메인] 장이 종료되었습니다.") 
```

### 멀티프로세싱 사용하기

```python
import multiprocessing as mp

# 프로세스에서 실행할 함수
def sub_process(name):
    print("[sub] start")
    print(name)
    cp = mp.current_process()
    print(f"[sub] pid : {cp.pid}")
    print("[sub] end")


# 메인 프로세스
if __name__ == "__main__":
    print("[main] start")
    p = mp.Process(target=sub_process, args=('startcoding',))
    p.start()
    cp = mp.current_process()
    print(f"[main] pid : {cp.pid}")
    print("[main] end")

# if __name__ == "__main__" 사용하는 이유 
# https://docs.python.org/2/library/multiprocessing.html#multiprocessing-programming
```
```python
from multiprocessing import Process
import time

class Subprocess(Process):
    
    def __init__(self, name):
        Process.__init__(self)
        self.name = name

    def run(self):
        print(f"[sub] {self.name} start")
        time.sleep(5)
        print(f"[sub] {self.name} end")

if __name__ == "__main__":
    print("[main] start")
    p = Subprocess(name='startcoding')
    p.start()
    # p.join()

    time.sleep(1)

    # 프로세스가 살아있는지 검사
    if p.is_alive:
        p.terminate()

    print("[main] end")

# 추가학습
# 1. 스레드간 데이터 처리 (lock)
# 2. 프로세스간 데이터 전송 (Queue, Pipe)
# 3. 속도 비교
# 4. 운영체제와 메모리
```

## 16. 함수 고급

## 일급 객체

```python
# 일급객체란?
# - 다음과 같은 특징을 만족하는 객체를 말한다. 
# 1. 데이터 처럼 사용이 가능하다. 
# 2. 매개변수에 넘겨 줄 수 있다.
# 3. 리턴값으로 사용될 수 있다. 

# 1. 데이터 처럼 사용이 가능하다.

# 1) 함수를 변수에 할당 가능
def func(x, y):
    return x+y

add = func
print(add(3,4))

# 2) 리스트(튜플, 딕셔너리 등)에 할당 가능
def mul(x, y):
    return x * y

def div(x, y):
    return x / y

calculator = [mul, div]
print(calculator[0](5,6))

# 2. 매개변수에 넘겨 줄 수 있다.
def inputData():
    data = input("데이터 입력>>>")
    return data

def start(func):
    print("입력한 데이터는", func())

start(inputData)

# 3. 리턴값으로 사용될 수 있다. 
def plusTen(a):
    return a + 10

def func(x):
    return plusTen(x)

print(func(5))
```

## 클로저

```python
# 1. 내부 함수
# 함수 안에 또다른 함수를 정의할 수 있다.

def outer(name):
    def inner():
        print(name, "님 안녕하세요!")
    return inner

func = outer("startcoding")
func()

# 2. 클로저
# 함수가 종료되어도 자원을 사용할 수 있는 함수

# ** 클로저가 될 조건
# 1) 내부 함수 여야 한다.
# 2) 외부 함수의 변수를 참조해야 한다.
# 3) 외부 함수가 내부 함수를 반환해야 한다.

def greeting(name, age, gender):
    def inner():
        print(name, "님 안녕하세요!")
        print("나이: ", age)
        print("성별: ", gender)
    return inner

closure = greeting('나미', 27, 'female')
closure()

# print(closure.__closure__[0].cell_contents)

for i in closure.__closure__:
    print(i.cell_contents)

# 전역변수를 사용해서 대체가 가능하다.
# 전역변수 사용을 최소화 하는 것이 좋다 (네이밍문제, 스코프문제)
```

## 이터레이터

```python
# 이터러블 객체 (iterable object)
# 순서가 있는 자료형 : 문자열, 리스트, 튜플, 딕셔너리, range 객체

# 확인 사항
iter_obj = [10, 20, 30].__iter__() 

print(iter_obj.__next__())
print(iter_obj.__next__())
print(iter_obj.__next__())
print(iter_obj.__next__()) # StopIteration

# 이터레이터 생성방법
# 이터레이터 클래스를 정의해준다.
class Seasons:
    def __init__(self):
        self.season_list = ['spring', 'summer', 'autumn', 'winter']
        self.idx = 0
        self.max_num = 4

    # __iter__ 메서드를 정의해준다.
    def __iter__(self):
        return self

    # __next__ 메서드를 정의해준다.
    def __next__(self):
        if self.idx < self.max_num:
            curr_idx = self.idx
            self.idx += 1
            return self.season_list[curr_idx]
        else:
            raise StopIteration

# for i in Seasons():
#     print(i)

iter_obj = Seasons().__iter__()

print(iter_obj.__next__())
print(iter_obj.__next__())
print(iter_obj.__next__())
print(iter_obj.__next__())
print(iter_obj.__next__())
```

## 제너레이터

```python
# 제너레이터

# 1. 이터레이터를 만드는 함수

# 생성방법 : 함수에서 yield를 사용하면 된다.

# 3가지 특징
# 1. 함수안에 yield를 사용한다.
# 2. 제너레이터 표현식을 사용할 수 있다.
# 3. 메모리 사용이 효율적이다.

def season_generator(*args):
    for arg in args:
        yield arg

g = season_generator('spring', 'summer', 'autumn', 'winter')

print(g.__next__())
print(g.__next__())
print(g.__next__())
print(g.__next__())
# print(g.__next__())

def func():
    print("첫번째 작업 중...")
    yield 1

    print("두번째 작업 중...")
    yield 2

    print("세번째 작업 중...")
    yield 3

ge = func()
data = ge.__next__()
print(data)
data = ge.__next__()
print(data)
data = ge.__next__()
print(data)

# 2. 제너레이터 표현식
double_generator = (i * 2 for i in range(1,10))

for i in double_generator:
    print(i)

# 3. 메모리 사용을 효율적으로 하기 위해서 사용
# ex) 숫자 1 - 10000 3배로 만든 결과 리스트 vs 제너레이터

# 리스트 : 데이터 저장에 필요한 메모리를 모두 사용
# 제너레이터 : 나중에 필요할 때 값을 만들어 사용 (메모리 매우 적게필요)
import sys

list_data = [i * 3 for i in range(1, 10000 + 1)]
generator_data = (i * 3 for i in range(1, 10000 + 1))

print(sys.getsizeof(list_data))
print(sys.getsizeof(generator_data))
```

## 데코레이터

```python
# 데코레이터
# 함수의 앞, 뒤로 부가적인 기능을 넣어주고 싶을 때 사용
# 로깅, 권한확인
# 사용 방법 : 클로저를 이용해서 생성 > 적용하고 싶은 함수 앞에 @데코레이터

# 데코레이터 생성하기
def logger(func):
    def wrapper(arg):
        print("함수 시작")
        func(arg) # 함수 실행
        print("함수 끝")
    return wrapper

@logger
def print_hello(name):
    print("hello", name)

@logger
def print_bye(name):
    print("bye", name)

print_hello('startcoding')
print_bye('fastcampus')
```
