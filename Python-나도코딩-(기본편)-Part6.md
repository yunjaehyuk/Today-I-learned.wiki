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