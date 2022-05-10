* unexpected indent: 사용하는 Tab이 문제다.

### 4-6.퀴즈 #3

```python
#비밀번호를 만들어 주는 프로그램을 작성해라.
#처음 만나는 점 이후 부분은 제외

#규칙1 :http:// 부분은 제외 = > naver.com
#규칙2 : 처음 만나는 점 이후 부분은 제외 -> Naver
#규칙3 : 남은 글자 중 처음 세자리 + 글자 갯수 + 글자 내 'e' 개수 + "!" 로 구성

url = "http://naver.com"
my_str = url.replace("http://", " ")
my_str = my_str[:6]
print(my_str)
password = my_str[:4] + str(len(my_str) - 1) + str(my_str.count("e")) + "!"
print(password)
print("이 사이트의 비밀번호는 {} 입니다.".format(password))
```

### 5-1.리스트

```python
from re import sub

subway = ["유재석", "하하", "정형돈"]
print(subway)
#사람 추가하기
subway.append("조세호")
print(subway)
#사람을 위치 사이에 넣기
subway.insert(1,"박명수")
print(subway)
subway.pop()
subway.pop()
subway.pop()
print(subway)

#같은 이름의 사람이 몇 명 있는지 확인
subway.append("유재석")
print(subway.count("유재석"))

#정렬하기
num_list = [5,4,3,2,1]
print(num_list)
num_list.sort()
print(num_list)

#순서 뒤집기
num_list.reverse()
print(num_list)

#모두 지우기
num_list.clear()
print(num_list)

#리스트 확장
mix_list = [20, true, "조세호"]
num_list.extend(mix_list)
print(num_list)
```

### 5-2.사전

대응관계를 나타내는 자료형

```python

cabinet = {5:"유재석", 100:"김태호"}
print(cabinet)

print(cabinet.get(5))
print(cabinet.get(100))
print(cabinet[100])

# 딕셔너리에 내 키가 있는지 확인하기
print(5 in cabinet) #True
print(12 in cabinet) #False

#캐비넷 키 정수형
cabinet = {"A-3" : "유재석", "B-10" : "김종국"}
print(cabinet)
cabinet["A-3"] = "박명수"
print(cabinet)

#새 손님
cabinet["A-5"] = "정형돈"
print(cabinet)

#간 손님
del cabinet["A-3"]
print(cabinet)

#key들만 출력
print(cabinet.keys())

#value만 출력
print(cabinet.values())

#key,value 쌍으로 출력
print(cabinet.items())

#목욕탕 폐정
cabinet.clear()
print(cabinet)
```

### 5-3.튜플

리스트는 []으로 둘러싸지만 튜플은 ()으로 둘러싸인다. 리스트는  그 값의 생성, 삭제, 수정이 가능하지만 튜플은 그 값을 바꿀 수 없다.

```python
menu = ("돈가스" , "떡볶이")
print(menu)

name = "김종국"
age = 20
hobby = "코딩"

print(name, age, hobby)
(name, age, hobby) = ("김종국", 20, "코딩")
print(name, age, hobby)
```

사용이유 

값을 변화시킬려면 리스트를 아니면 튜플을 사용한다.

### 5-4.세트

```python
# 집합(set)
#중복 안됨, 순서 없음

my_set = {1,2,3,4,5,5,5}
print(my_set)

java = {"유재석", "정형돈", "박명수"}
python = set(["유재석", "박명수"])

# 교집합(java와 python을 모두할 수 있는 개발자)
print(java & python)

#합집합(java도 할 수 있고, python도 할 수 있는 개발자)
print(java | python)

#차집합(java는 할 수 있지만 python은 할 줄 모르는 개발자)
print(java - python)

#python할 줄 아는 사람이 늘어남
python.add("김태호")
print(python)

#python 할 줄 모르게 됨
python.remove("김태호")
print(python)
```

사용이유 

자료가 중복이 안됨, 순서가 없다.

### 5-5.자료구조의 변경

```python
# 자료구조의 변경
# 커피숍

menu = {"커피", "우유"}

print(menu, type(menu))

menu = list(menu)
print(menu, type(menu))

menu = tuple(menu)
print(menu, type(menu))

menu = set(menu)
print(menu, type(menu))
```

### 5-6.퀴즈#4

```python
qz1 댓글 작성자 1명은 치킨, 3명은 커피 쿠폰

조건1: 댓글은 20명이 작성 아이디는 1~20
조건2: 댓글 내용과 상관없이 무작위로 추첨, 중복불가
조건3: random 모듈의 shuffle과 sample을 활용

활용예제
from random import *
lst = [1,2,3,4,5]
print(lst)
shuffle(lst)
print(lst)
print(sample(lst, 1))
```

### 6-1.if

```python
weather = "맑아요"
if weather == "비" :
  print("우산을 챙겨요.")
elif weather == "눈" :
    print("옷을 두껍게 입어요.")
else:
      print("아무것도 챙길 필요 없어요.") //아무것도 챙길 필요 없어요.

temp = int(input("기온이 몇도 예요?"))
if temp >= 30 and temp < 40:
  print("너무 더워요")
elif 10 <= temp and temp < 30:
  print("괜찮은 날씨예요.")
elif 0 <= temp and temp < 10:
  print("외투를 챙기세요")
else:
  print("날씨가 너무 추워요.") //기온이 몇도 예요?
```

### 6-2.for

### for문의 기본 구조

```python
for 변수 in 리스트(또는 튜플, 문자열):
    수행할 문장1
    수행할 문장2
    ...
```

 

```python
 for waiting_num in range(1,8):
 print("대기번호: {0}".format(waiting_num)) """

starbucks = ["아이스크림", "토르", "아메리카노"]
for customer in starbucks:
  print("{}, 커피가 준비되었습니다.".format(customer))

# 아이스크림, 커피가 준비되었습니다.
# 토르, 커피가 준비되었습니다.
# 아메리카노, 커피가 준비되었습니다.
```

### 6-3.while

```python
#while
from operator import index

customer = "토르"
index = 5
while index >= 1:
  print("{}, 커피가 준비되었습니다." .format(customer,index))
  index -= 1
  if index == 0:
    print("커피가 폐기처분되었습니다.")

customer = "아이언맨"
index = 1
while True: 
  print("{0}, 커피가 준비되었습니다. 호출{1}회".format(customer, index))
  index +=1
#아이언맨, 커피가 준비되었습니다. 호출1회
#아이언맨, 커피가 준비되었습니다. 호출2회
#아이언맨, 커피가 준비되었습니다. 호출3회
...
```

```python
#내가 원하는 손님이 오면 반복문을 멈춘다.
customer = "토르"
person = "Unknown"
while person != customer:
   print("{}님, 커피가 준비되었습니다.".format(customer))
   person = input("당신의 이름은?")
```

### 6-4.continue 와 break