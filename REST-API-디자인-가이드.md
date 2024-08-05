# REST API 디자인 가이드
- REST API 설계 시 가장 중요한 항목은 다음의 2가지로 요약할 수 있습니다.  

  📌 URI는 **정보의 자원을 표현**해야 한다.  

  📌 자원에 대한 행위는 HTTP Method(**`GET`**, **`POST`**, **`PUT/PATCH`**, **`DELETE`**)로 표현한다.

<br />

# REST API URI 설계 규칙
## 1. 리소스명은 동사보다는 명사를 사용
- URI는 정보의 자원을 표현해야 한다.
- URI는 자원(리소스)를 표현하는데 중점을 두어야 하므로 **행위에 대한 표현**이 들어가서는 안된다.

_나쁜 예_
```text
GET /members/delete/{memberId} 

PATCH /members/change/password
```  

_좋은 예_
```text
DELETE /members/{memberId} 

PATCH /members/{memberId}/password
```

<br />

## 2. 자원에 대한 행위는 HTTP Method(`GET`, `POST`, `PUT/PATCH`, `DELETE` 등)로 표현
> 회원 정보를 가져올 때는 `GET`  
  회원 추가 시의 행위를 표현하고자 할 때는 `POST` Method를 사용하여 표현한다.

_나쁜 예_
```text
GET /members/show/{memberId} ❌ show는 행위. 보겠다는 의도는 알겠지만 권장하지 않음

GET /members/insert ❌ GET 메서드는 리소스 생성에 맞지 않음 
```  

_좋은 예_
```text
GET /members/{memberId} ✅

POST /members ✅
```