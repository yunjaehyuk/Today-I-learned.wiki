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
파이썬의 반복문(while 문 또는 for 문)에서 빠져나오려면 break라는 키워드를 사용하면 됩니다.

반복문 전체를 빠져나오는 것이 아니라 해당 조건만 건너뛰고 싶을 때에는 continue를 사용한다.

```python
#결석이 학생은 책 읽는 것을 건너뛰고 책을 가져오지 않은 학생이 있을 경우 반복문을 중단한다.

absent = [2,5]
no_books = [7]
for students in range(1,9):
      if students in absent:
          continue
      elif students in no_books:
            print("{}번은 선생님을 따라와라".format(students))
            break
      print("{}번은 책을 읽어라".format(students))
```

 *들여쓰기 간격은 마지막 문장에 맞추어라

## Part 6-5 한줄 for문

리스트 안에 for문을 포함하는 리스트 내포(List comprehension)를 사용하면 좀 더 편리하고 직관적인 프로그램을 만들 수 있다.

```python
#숫자에 100을 붙여라 한줄 for문으로
students = [1,2,3,4]
students = [i+100 for i in students]
print(students)

#글자 길이를 구하여라

str_length = ["Python", "Java is Amazing","React"]
str_length = [len(i) for i in str_length]
print(str_length)
```

## Part 6-6 퀴즈6
''' 당신은 50명의 승객과 매칭 기회가 있을 떄 총 탑승 승객 수를 구하는 프로그램을 작성하시오.
조건1: 승객별 운행 소요 시간은 5분 ~ 50분 사이의 난수로 정해집니다.
조건2 : 당신은 소요시간 5분 ~15분 사이의 승객만 매칭해야합니다.

(출력문 예제)
[0]1번쨰 손님 (소요시간:15분)
[0]2번쨰 손님 (소요시간:15분)
[]3번쨰 손님 (소요시간:25분)
...
[]50번쨰 손님 (소요시간:35분)
총 탑승 승객 :2분 '''

from random import *
cnt = 0
for i in range(1,51):
    time = randint(5,51)
    if 5 <= time <= 15:
        print("[0] {}번쨰 손님(소요시간: {}분".format(i,time))
        cnt += 1
    else:
         print("[ ] {}번쨰 손님(소요시간: {}분".format(i,time))
print("총 탑승 승객: {}".format(cnt))
