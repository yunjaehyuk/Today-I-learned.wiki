## [Python] in, not in 연산

in, not in 연산자는 데이터 안에 찾고자 하는 것이 있는지 없는지 확인하는 연산자입니다.

**in 연산자의 결과는 bool 타입이며 확인하고자 하는 데이터가 있는 경우 True, 없는 경우 False를 반환합니다.**

**반대로 not in 연산자는 확인하고자 하는 데이터가 있으면 False, 없으면 True를 반환합니다.**
   
**예시**
### 파이썬 in 리스트
<pre><code>arr = ['a', 'b', 'c', 'd', 'e', 'f'] 
print(f"'a' in arr : {'a' in arr}")      # 'a' in arr: True </code></pre>

### 파이썬 in 딕셔너리
<pre><code>d = {"a": 123, "b": 456, "c": 789} 
print(f"'a' in t : {'a' in d}") 
print(f"'a' not in t : {'a' not in d}")

# keys 
if 'c' in d.keys(): 
print("'c' in d.keys() : True") 
else: 
print("'c' in d.keys() : False")   

# values 
if 456 in d.values(): 
print("456 in d.values() : True") 
else: 
print("456 in d.values() : False")

#출력
dict_keys(['a', 'b', 'c'])
dict_values([123, 456, 789])
'c' in d.keys() : True
456 in d.values() : True
</code></pre>



### 출처
https://blockdmask.tistory.com/547 [개발자 지망생]
