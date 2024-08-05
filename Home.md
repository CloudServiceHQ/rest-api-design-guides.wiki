<p align="center">
  <img src = "https://github.com/user-attachments/assets/a0c2b99b-2fb2-47a1-808e-e123764fc4bd" width="80%" height="30%">
</p>

> 이 Wiki는 REST API에 대한 디자인 가이드를 설명하는 문서로 [HTTP](https://ko.wikipedia.org/wiki/HTTP), [API](https://ko.wikipedia.org/wiki/API), [URI](https://ko.wikipedia.org/wiki/%ED%86%B5%ED%95%A9_%EC%9E%90%EC%9B%90_%EC%8B%9D%EB%B3%84%EC%9E%90) 등에 대해서는 자세히 다루지 않습니다.

<br/>

# REST API의 왜 탄생하게 되었나요?
- **REST**는 **Representational State Transfer**라는 용어의 약자로서 2000년도에 로이 필딩(Roy Fielding)의 박사학위 논문에서 최초로 소개되었습니다.
- 로이 필딩은 HTTP의 주요 저자 중 한 사람으로 그 당시 **웹(HTTP) 설계**의 우수성에 비해 제대로 사용되어지지 못하는 모습에 안타까워하여 웹의 장점을 최대한 활용할 수 있는 **아키텍처**로써 REST를 발표했다고 합니다.

<br/>

# REST는 어떻게 구성 되어있나요?
- 쉽게 말해 REST API는 다음과 같은 구성으로 이루어져있습니다.
  - 자원(Resource) - **URI**  
  - 행위(Verb) - **HTTP METHOD**    
  - **표현(Representations)**  

<br/>

# REST의 특징은 무엇인가요?
## 1. Uniform (유니폼 인터페이스)
- Uniform Interface는 **URI로 지정한 리소스에 대한 조작**을 **통일**되고 한정적인 인터페이스로 수행하는 **아키텍처 스타일**을 말합니다.

<br/>

## 2. Stateless (무상태성)
- REST는 무상태성 성격을 갖습니다.
- 다시 말해 **작업을 위한 상태정보를 따로 저장하고 관리하지 않습니다.**
  > 세션 정보나 쿠키 정보를 별도로 저장하고 관리하지 않기 때문에 API 서버는 들어오는 요청만을 단순히 처리하면 됩니다.   
    때문에 서비스의 자유도가 높아지고 서버에서 불필요한 정보를 관리하지 않음으로써 구현이 단순해집니다.

<br/>

## 3. Cacheable (캐시 가능)
- REST의 가장 큰 특징 중 하나는 **HTTP라는 기존 웹표준을 그대로 사용**하기 때문에, 웹에서 사용하는 기존 인프라를 **그대로 활용이 가능**합니다.
- 따라서 HTTP가 가진 **캐싱 기능이 적용 가능**합니다.
- HTTP 프로토콜 표준에서 사용하는 `Last-Modified` 태그나 `E-Tag`를 이용하면 캐싱 구현이 가능합니다.

<br/>

## 4. Self-descriptiveness (자체 표현 구조)
- REST의 또 다른 큰 특징 중 하나는 **REST API 메시지만 보고도 이를 쉽게 이해** 할 수 있는 자체 표현 구조로 되어 있다는 것입니다.

<br/>

## 5. Client - Server 구조
- **REST 서버는 API 제공**, **클라이언트는 사용자 인증이나 컨텍스트(세션, 로그인 정보)등을 직접 관리**하는 구조로 각각의 역할이 확실히 구분되기 때문에 클라이언트와 서버에서 개발해야 할 내용이 명확해지고 서로간 의존성이 줄어들게 됩니다.

<br/>

## 6. 계층형 구조
- **REST 서버**는 **다중 계층으로 구성**될 수 있으며 보안, 로드 밸런싱, 암호화 계층을 추가해 구조상의 유연성을 둘 수 있고 PROXY, 게이트웨이 같은 네트워크 기반의 중간매체를 사용할 수 있게 합니다.
