## 1. **자바스크립트의 역사와 현재 그리고 미래**

### 자바스크립트의 탄생

웹페이지의 보조적인 기능을 수행하기 위해 브렌던 아이크가 자바스크립트를 개발한다.

### 자바스크립트의 표준화

모든 브라우저에서 정상적으로 동작하는 표준화된 자바스크립트의 필요성이 대두되어 1997년 ECMAScript를 발표한다.  2015년에 공개된 ECMAScript는 let/ const 키워드, 화살표 함수, 클래스 등과 같은 범용 프로그래밍 언어로서 갖춰야 기능을 도입했다.

### 자바스키립트 성장의 역사

자바스크립트를 이용해 서버와 브라우저가 비동기 방식으로 데이터를 교환할 수 있는 **Ajax**가 등장하였다.

 * **렌더링** 

HTML, CSS, Javscript로 작성된 문서를 해석해서 브라우저에서 시각적으로 출력한 것이다.

 * **동기 (Synchronous)와 비동기(Asynchronous)**

- 동기 방식은 서버에서 요청을 보냈을 때 응답이 돌아와야 다음 동작을 수행할 수 있다. 즉 A작업이 모두 진행 될때까지 B작업은 대기해야한다.
- 비동기 방식은 반대로 요청을 보냈을 때 응답 상태와 상관없이 다음 동작을 수행 할 수 있다. 즉 A작업이 시작하면 동시에 B작업이 실행된다. A작업은 결과값이 나오는대로 출력된다.

 * **라이브러리**

주로 소프트웨어를 개발할 때 컴퓨터 프로그램이 사용하는 비휘발성 자원의 모임이다. 여기에는 구성 데이터, 문서, 도움말 자료, 메시지 틀, 미리 작성된 코드, 서브루틴(함수), 클래스, 값, 자료형
 사양을 포함할 수 있다.

 * SPA(single-page application)

웹 사이트의 전체 페이지를 하나의 페이지에 담아 동적으로 화면을 바꿔가며 표현하는 것이 SPA이다.

서버로부터 완전한 새로운 페이지를 불러오지 않고 현재의 페이지를 동적으로 다시 작성함으로써 사용자와 소통하는 웹 애플리케이션이나 웹사이트
를 말한다. 이러한 접근은 연속되는 페이지들 간의 사용자 경험의 간섭을 막아주고 애플리케이션이 더 데스크톱 애플리케이션처럼 동작하도록 만들어준다.

→ React, Vue, Angular

→ backend : Node.js

## 2. Javascript2 - Dream coding

**Console API**
코드의 특정 지점에서 값이나 변수를 기록하고, 작업의 소요 시간을 알아내는 등 개발자가 사용할 수 있는 디버깅 기능을 제공합니다.

**Dev tool**

HTML, CSS 및 JavaScript를 검사하는 것부터 페이지에서 요청한 자산과 로드하는 데 걸린 시간 표시에 이르기까지 다양한 작업을 수행합니다

## **async vs defer**

스크립트의 실행시점을 조절한다.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/73b74f51-dc7e-4fc1-878f-08912f360648/Untitled.png)

### head + async

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/70eb2da4-b05a-4583-9399-fee9923b5fed/Untitled.png)

### head + defer

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/98a37d22-f9fe-4716-88d9-ff538a96f8d9/Untitled.png)

‘**Use strict’ ;**

- 기존에는 조용히 무시되던 에러들을 throwing합니다.
- JavaScript 엔진의 최적화 작업을 어렵게 만드는 실수들을 바로잡습니다. 가끔씩 엄격 모드의 코드는 비-엄격 모드의 동일한 코드보다 더 빨리 작동하도록 만들어집니다.
- 엄격 모드는 ECMAScript의 차기 버전들에서 정의 될 문법을 금지합니다.

3.

Global scope

Block scope

{

}

 * **[hoist](https://en.dict.naver.com/#/entry/enko/114b49fa02184741bef08323d0cc6cde)**

 ****끌어 올리다.

 * hoisting 

어디에서 선언한 것과 상관없이 선언한 것을 위로 끌어올리는 것을 말한다.

### 출처

**웹사이트**

 [https://velog.io/@daybreak/동기-비동기-처리](https://velog.io/@daybreak/%EB%8F%99%EA%B8%B0-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC)

[https://ulms.ulsan.ac.kr](https://ulms.ulsan.ac.kr/)

**유튜브**

드림코딩 자바스크립트1, 2, 3

**책**

모던 자바스크립트 deep dive