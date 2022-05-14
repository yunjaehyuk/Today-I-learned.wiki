##  6-1.if
### if문이 필요한 이유 
프로그래밍에서 조건을 판단하여 해당 조건에 맞는 상황을 수행하는데 쓰는 것
### if문의 기본 구조
```
if 조건문: 
   수행할 문장1
else:
   수행할 문장2
```

### 들여쓰기 
if문을 만들 때는 모든 문장에 들여쓰기를 해주어야한다.

### 예제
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
##  * tip 
**[조건문 다음에 콜론을 잊지말자]**


### x in s, x not in s
### 예제
1 in [1,2,3]
->리스트안에 1이 있는가?
1 not in [1,2,3]
->리스트안에 1이 없는가?

### 다양한 조건을 판단하는 elif




## Part 6-2 for문
반복해서 문장을 수행해야 할 경우 while문을 사용한다.
### 기본구조

```python
for 변수 in 리스트:
    수행할 문장
```
for문과 함께 자주 사용하는 range 함수
range(10)은 0부터 10미만의 숫자를 포함하는 range 객체를 만들어준다.
### 예제

```python
for waiting_no in [0,1,2,3,4]:
    print("대기번호 : {0}".format(waiting_no))

#스타벅스에 있는 사람들을 한명씩 출력

starbucks = ["토르", "아이언맨", "헐크"]
for come in starbucks:
      print("{0}님 나와주세요.".format(come))

```
```#for range를 활용한 구구단
for i in range(1,10):
    for j in range(1,10):
        print(i * j, end="")
    print('') ```
### end를 넣어준 이유
end = ''를 사용한 이유는 다음줄로 넘기지 않고 그 줄에 계속해서 출력하기 위해서 
print('')는 2단과 3단을 구분하기 위해서

print() 함수로 행 바꾸지 않고 출력하기
print(end ="")
print()행 바꾸기
print("")

 * 리스트에는 range(범위)가 들어올 수 있다.

 *  리스트의 첫번쨰 요소부터 마지막 요소까지 차례대로 변수에 대입하여 출력한다.

 * 문자열은 변수를 불러온다.

## Part 6-3 while문
반복해서 문장을 수행해야 할 경우 while문을 사용한다.
### 기본구조

```python
while <조건문>:
    <수행할 문장1>
    <수행할 문장2>
    <수행할 문장3>
    ...
```
### while문 강제로 빠져나가기
break
### while문의 맨 처음으로 돌아가기
continue
### 무한루프 
무한 루프란 무한히 반복한다는 의미이다
### 예제

```python
customer = "토르"
index = 5
while index >= 1:
      print("{0}님 커피가 준비되었습니다. {1}번 남았어요.".format(customer,index))
      index -= 1
      if index == 0:
            print("커피는 폐기처분되었습니다.")
#무한 루프
customer = "토르"
index = 1
while True:
      print("{}님 커피가 준비되었습니다. {}번 남았습니다.".format(customer,index))
      index += 1

#조건이 만족할때까지 이름을 묻기
customer = "토르"
person = "Unknown"
while customer != person:
      print("{}님 커피가 준비되었습니다." .format(customer))
      person = input("당신의 이름은?")
```

 * .format의 매개변수는 따옴표를 쓰지 않아도 된다.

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
```당신은 50명의 승객과 매칭 기회가 있을 떄 총 탑승 승객 수를 구하는 프로그램을 작성하시오.
조건1: 승객별 운행 소요 시간은 5분 ~ 50분 사이의 난수로 정해집니다.
조건2 : 당신은 소요시간 5분 ~15분 사이의 승객만 매칭해야합니다.

(출력문 예제)
[0]1번쨰 손님 (소요시간:15분)
[0]2번쨰 손님 (소요시간:15분)
[]3번쨰 손님 (소요시간:25분)
...
[]50번쨰 손님 (소요시간:35분)
총 탑승 승객 :2분 

from random import *
cnt = 0
for i in range(1,51):
    time = randint(5,51)
    if 5 <= time <= 15:
        print("[0] {}번쨰 손님(소요시간: {}분".format(i,time))
        cnt += 1
    else:
         print("[ ] {}번쨰 손님(소요시간: {}분".format(i,time))
print("총 탑승 승객: {}".format(cnt))```
