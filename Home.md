<p align="center">
  <img src = "https://github.com/user-attachments/assets/a0c2b99b-2fb2-47a1-808e-e123764fc4bd" width="80%" height="30%">
</p>

> 이 Wiki는 REST API에 대한 컨벤션을 설명하는 문서로 [HTTP](https://ko.wikipedia.org/wiki/HTTP), [API](https://ko.wikipedia.org/wiki/API), [URI](https://ko.wikipedia.org/wiki/%ED%86%B5%ED%95%A9_%EC%9E%90%EC%9B%90_%EC%8B%9D%EB%B3%84%EC%9E%90)에 대해서는 자세히 다루지 않습니다.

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