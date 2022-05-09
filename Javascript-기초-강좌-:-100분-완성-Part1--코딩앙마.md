# Javascript 기초 강좌 : 100분 완성 Part1 -코딩앙마
**자바스크립트 기초 강좌 : 100분 완성**

**모던 자바스크립트 04장 변수**

### 변수

 변수를 선언할때는 **변하지 않는 값은 const**, **변할 수 있는 값은 let** 으로 선언해야한다.

### * 변수 규칙

변수는 문자와 숫자, $와 _만 사용

첫글자는 숫자가 될 수 없습니다.

예약어는 사용할 수 없습니다.

가급적 상수는 대문자로 적는 것이 좋다.

변수명은 읽기 쉽고 이해할 수 있게 선언

`let name = “Mike”`

let :키워드(예약어)

name : 변수명

=: 값을 할당한다.

Mike : 할당 값

### 4.1 변수란 무엇인가?

메모리는 데이터를 저장할 수 있는 집합체다. 메모리 셀 하나의 크기는 1바이트(8비트), 1바이트 단위로 저장하거나 읽는다.

각 셀은 메모리 주소를 갖는다. 예제의 숫자값은 메모리 상 임의의 위치(메모리주소에 기억되고 CPU는 이 값을 읽어들여 연산을 수행한다.

변수는 하나의 값을 저장하기 위해 확보한 메모리 공간 자체 또는 메모리 공간을 식별하기 위해 붙인 이름이다.

 * 변수 사용이유

프로그래밍 언어는 기억하고 싶은 값을 메모리에 저장하기 때문에

 * 리터럴(literal)

소스 코드의 고정된 값을 대표하는 용어다.

데이터 그 자체를 뜻 한다.

변수에 넣는 변하지 않는 **데이터**를 의미하는 것이다.

### 4.2 식별자

식별자는 어떤 값을 구별해서 식별할 수 있는 고유한 이름을 말한다. 식별자로 값을 구별해서 식별한다는 것은 식별자가 기억하고 있는 메모리 주소를 통해 메모리 공간에 저장된 값에 접근할 수 있다.

### **자료형**

**문자열 타입**

데이터 타입을 나타낼 때 쓰인다.

**숫자 타입**

숫자로 표현한다.

**boolean타입**

논리적인 연산을 나타내고 true와 false가 있다.

**undefined**

참조한 변수가 선언 이후 값이 할당된 적 없는 초기화되지 않은 변수라는 것이다.

### **alert, prompt, confirm**

**alert** 

사용자에게 알려주고 확인을 받음

**prompt** 

입력 받음, 인수를 2개이상을 가질 수 있으며 하나의 인수는 프롬프트 박스에 포함되며, 또 하나의 인수는 프롬프트 텍스트 박스에 포함한다.

**confirm** 

확인 받음, 확인과 취소 버튼이 함께있다.

예시)

- 이름을 입력하면 ‘환영합니다, name 님’ 으로 나오는 명령을 입력하시오.
    
    `const name = prompt("이름을 입력하세요");
    alert("환영합니다, " + name + "님");`
    

- 2개의 인수를 가지는 prompt를 명령하시오.
    
    
    `let name = prompt("이름을 입력하세요.", "name: ")`
    

## 형변환

### **String()**

괄호 안의 자료형을 문자열로 변환

### Number()

괄호 안의 자료형을 숫자열로 변환

### **boolean()**

**false로 변환** 

숫자 0 

빈 문자열

null

undefined

NAN

**true로 변환**

나머지

 * 주의사항

Number(null) // 0

Number(undefined) //NAN

Number(0) // false

Number(’0’) // true

Number(’’) // false

Number(’ ‘) // true

prompt을 입력받으면 문자형이 된다.

 예시)

- 사용자에게 수학 점수와 영어 점수를 입력받아 평균을 구하시오.

## 기본 연산자

### 나머지(%)를 어디에 쓸까?

 홀수 : X % 2 = 1

 짝수 : Y % 2 = 0

### 어떤 값이 들어와도 5를 넘기면 안돼

  X % 5 = 0 ~ 4 사이의 값만 반환

### 거듭제곰

  let a = 2 ** 3

### 연산자 줄이기

num += 5;

### 단항 산술 연산자

1개의 피연산자를 산술 연산하여 숫자 값을 만든다.

  ++

   - -

**증가/ 감소 연산자는 위치에 의미가 있다.**

 선증가자를 앞에 위치하면 선증가/후할당

 선증가자를 뒤에 위치하면 선할당/후증가

## 비교 연산자, 조건문

### 동등/일치 비교 연산자

 ==, ===, ! = ,

### 조건문

변수 선언 값;

if (조건) {

}

console.log(”환영합니다.”);

else {

}

console.log(”안녕히가세요”);
   
### 논리 연산자

**|| ( OR)**
   
여러개 중 하나라도 true면 true

모든 값이 false일때만 false
   
**&&(AND)**

모든 값이 true이면 true

하나라도 false이면 false
   
**!(NOT)**

true면 false

false면 true
   
- * 이름이 TOM이거나 성인이면 통과
    
    `let name = "Mike";
    let age = 18;`
    
    `if (name == "TOM" || age == 18) {
    console.log("통과")
    }
    else {
    console.log("통과 못합니다.")
    }`
    
- 나이를 입력받아 성인이 아니면 돌아가라
    
    `let age = prompt("당신의 나이는?");
    let result = age > 19
    if(result) {
    console.log("들어오세요")
    }
    else{
    console.log("돌아가라")
    }`
    

tips

변수 선언을 한 번 더 할 필요도 있다.

## 반복문(for, while, do while)

### for

`for(let i =0;i < 10; i++) {`

`//반복할 코드`

`}`

### while

`let i = 0;
while (i<10)
{
console.log(i);
i++;
}`

 * 명확한 횟수가 정해져 있으면 for문을  횟수가 정해져 있지 않으면 while을 쓴다.

break, continue

//break
while(true) {
let answer = confirm("계속할까요?");

if(!answer) {
break;
}
}

**break**

:멈추고 빠져나옴

- //break
    
    while(true) {
    let answer = confirm("계속할까요?");
    
    if(!answer) {
    
    break;
    
    }
    
    }
    

continue

멈추고 다음 반복으로 진행

- //continue
    
    for(i = 0; i <10; i++)
    
    {
    
    if(i%2)
    
    {
    
    continue;
    
    }
    
    console.log(i);
    
    }
    

### switch문

switch문

주어진 표현식을 평가하여 그 값과 일치하는 표현식을 갖는 case문으로 실행 흐름을 옮긴다. 

일치하는 case문이 없다면 default 문으로 이동한다.

case문

상황을 의미하는 표현식을 지정하고 콜론으로 마친다.

switch(함수이름) {

case 표현식1:

표현식1에 일치하면 실행될 문;

break;

default;

break;

}

- // 과일을 입력받고 가격을 알려주기
    
    `let fruit = prompt("이 과일의 가격은 얼마인가요?");`
    
    `switch(fruit) {
    case "사과":
    console.log("500원입니다");
    break;
    case "바나나":
    console.log("400원입니다");
    break;
    case "키위":
    console.log("300원입니다");
    break;
    case "땅콩":
    console.log("200원입니다");
    break;`
    
    `default:
    console.log("그런 과일은 없습니다.");
    break;`
    
    `}`
    
    사용하는 이유
    
    조건이 너무 많거나 사용했을 때 가독성을 좋게 하기 위해서
    
    ### 함수(function)의 기초
    

함수(function)

function sayHello(name) {
console.log(`Hello, ${name}`);

}

sayHello(jake)

- // hello, Mike 구문을 함수, if구문을 써서 만들 것
    
    `function paragraph(name) {
    let msg = "hello";
    if(name){`
    
    ```
    msg += `, ${name}`;
    
    ```
    
    `}
    console.log(msg);
    }`
    
    `paragraph("Mike");`
    

스코프 

모든 식별자는 자신이 선언된 위치에 의해 다른 코드가 식별자 자신을 참조할 수 있는 유효범위가 결정된다. 

식별자가 유효한 범위

전역 변수

함수 코드의 바깥쪽에 있는 설명

지역변수 

함수 내부에서 사용할 수 있는 함수

- //지역 변수는 Hello, Mike를 출력, 전역 변수는 welcome을 출력해라
    
    let home = "welcome";
    console.log(home);
    function sayHello(name)
    {
    let my = "hello"
    console.log(my + ' '  + name);
    
    }
    sayHello("Mike")
    

전역 변수, 지역 변수 사용이유 

같은 이름을 갖는 변수는 충돌을 일으키므로 프로그램 전체에서 하나 밖에 사용할 수 없다.

함수 리터럴

자바스크립트의 함수는 객체 타입의 값이다. 일반 객체는 호출할 수 없지만 함수는 호출할 수 있다.

함수를 사용하는 이유

중복되는 코드를 줄이고 유지보수를 편하게 하고, 가독성을 향샹시키기 위해서

### 함수 표현식, 화살표 함수(arrow function)

함수 표현식

자바스크립트 함수는 일급 객체이다. 함수를 값처럼 자유롭게 움직일 수 있다는 것이다.

다른 객체들에 일반적으로 적용 가능한 연산을 모두 지원하는 객체를 가리킨다

코딩 팁

${}를 이용하면 ` `를 이용해 문자를 닫는다.

### 출처

웹사이트

[https://mommoo.tistory.com/14](https://mommoo.tistory.com/14)

[개발자로 홀로 서기]

동영상 

코딩앙마 자바스크립트 기초 강좌 : 100분 완성