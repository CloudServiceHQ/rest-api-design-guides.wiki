# REST API 디자인 가이드
- REST API 설계 시 가장 중요한 항목은 다음의 2가지로 요약할 수 있습니다.  

  📌 URI는 **정보의 자원을 표현**해야 한다.  

  📌 자원에 대한 행위는 HTTP Method(**`GET`**, **`POST`**, **`PUT/PATCH`**, **`DELETE`**)로 표현한다.  
    
### HTTP Method
- **POST, GET, PUT/PATCH, DELETE 이 5가지의 Method를 가지고 CRUD를 할 수 있습니다.**

| METHOD             | 역할                                                                |
| ----------------- | ------------------------------------------------------------------ |
| POST | POST를 통해 해당 URI를 요청하면 리소스를 **생성**한다. |
| GET | GET을 통해 리소스를 **조회**합니다. 리소스를 **조회**하고 해당 도큐먼트에 대한 자세한 정보를 가져온다. |
| PUT | PUT을 통해 해당 리소스를 **수정**한다. |
| PATCH | PATCH를 통해 해당 리소스를 **수정**한다. |
| DELETE | DELETE를 통해 해당 리소스를 **삭제**한다. |

> [PUT과 PATCH 차이](https://velog.io/@vagabondms/%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%84%B0%EB%94%94-PUT%EA%B3%BC-PATCH-%EC%B0%A8%EC%9D%B4)

<br />

# REST API URI 설계 규칙
## URI는 직관적으로
- URI만 봐도 무엇을 하는 것인지 상세 스펙을 보지 않아도 알 수 있어야 한다.
- 본인만 인지하고 있는 축약어라면 사용하지 않고 가능한 풀네임을 사용한다.

_나쁜 예_
```text
GET /store/item-mngt/{item-id}
```  

_좋은 예_
```text
GET /store/item-management/{item-id}
```  

<br/>

## URI에 API 표기
- API임을 URI에서 표현되어야 한다.


<br/>

## 리소스명은 동사보다는 명사를 사용
- URI는 정보의 자원을 표현해야 한다.
- URI는 자원(리소스)를 표현하는데 중점을 두어야 하므로 **행위에 대한 표현**이 들어가서는 안된다.

_나쁜 예_
```text
GET /members/delete/{member-id} 

PATCH /members/change/password
```  

_좋은 예_
```text
DELETE /members/{member-id} 

PATCH /members/{member-id}/password
```

<br />

## 자원에 대한 행위는 HTTP Method(`GET`, `POST`, `PUT/PATCH`, `DELETE` 등)로 표현
> 회원 정보를 가져올 때는 `GET`  
  회원 추가 시의 행위를 표현하고자 할 때는 `POST` Method를 사용하여 표현한다.

_나쁜 예_
```text
GET /members/show/{member-id} ❌ show는 행위. 보겠다는 의도는 알겠지만 권장하지 않음

PATCH /members/change/password ❌ change는 행위. 바꾼다는 의도는 알겠지만 권장하지 않음

GET /members/insert ❌ GET 메서드는 리소스 생성에 맞지 않음 
```  

_좋은 예_
```text
GET /members/{member-id} ✅

PATCH /members/{member-id}/password ✅

POST /members ✅
```

<br />

## 슬래시 구분자(`/`)는 계층 관계를 나타내는 데 사용

_좋은 예_
```text
GET /houses/apartments

GET /animals/mammals/whales
```

<br />

## URI 마지막 문자로 슬래시 구분자(`/`) 포함하지 않기
- URI에 포함되는 모든 글자는 리소스의 유일한 식별자로 사용되어야 한다.
  > URI가 다르다는 것은 리소스가 다르다는 것이고, 역으로 리소스가 다르면 URI도 달라져야 한다.
- REST API는 분명한 URI를 만들어 통신을 해야 하기 때문에 혼동을 주지 않도록 URI 경로의 마지막에는 슬래시(`/`)를 사용하지 않는다.

_나쁜 예_
```text
GET /houses/apartments/
```  

_좋은 예_
```text
GET /houses/apartments
```

<br />

## 하이픈(`-`)은 URI 가독성을 높이는데 사용
- URI를 쉽게 읽고 해석하기 위해, 불가피하게 긴 URI 경로를 사용하게 된다면 하이픈(`-`)을 사용한다.

_나쁜 예_
```text
GET /store/vendormanagement/{vendor-id}

GET /store/itemmanagement/{item-id}
```  

_좋은 예_
```text
GET /store/vendor-management/{vendor-id}

GET /store/item-management/{item-id}
```

<br />

## 언더스코어(`_`) 사용 금지
- 글꼴에 따라 다르긴 하지만 언더스코어(`_`)는 보기 어렵거나 밑줄 때문에 문자가 가려지기도 한다.
- 이런 문제를 피하기 위해 밑줄 대신 하이픈(`-`)을 사용한다.

_나쁜 예_
```text
GET /store/vendor_management/{vendor-id}

GET /store/item_management/{item-id}
```  

_좋은 예_
```text
GET /store/vendor-management/{vendor-id}

GET /store/item-management/{item-id}
```

<br />

## URI에는 소문자만 허용
- 대소문자에 따라 다른 리소스로 인식하게 되기 때문에 URI 경로에 소문자만 사용한다.

_나쁜 예_
```text
POST /Members/{member-id}/Image
```  

_좋은 예_
```text
POST /members/{member-id}/image
```

<br />

## 파일 확장자는 URI에 포함 금지
- 메시지 바디 내용의 포맷을 나타내기 위한 파일 확장자를 URI 안에 포함시키지 않는다. 

_나쁜 예_
```text
POST /members/{member-id}/image.jpg
```  

_좋은 예_
```text
✅ Accept header를 사용

POST /members/{member-id}/image HTTP/1.1
HOST: xxx.xxx.xxx
Accept: image/jpg
```

<br />

## REST 리소스 간 연관 관계는 슬래시 구분자(`/`)로 계층 관계로 표현
- 일반적으로 소유 `has`의 관계를 표현할 때 `/리소스명/리소스ID/관계가 있는 다른 리소스명`으로 표현할 수 있다.

_좋은 예_
```text
GET /members/{member-id}/devices
```

<br />

- 만일 관계명이 복잡하다면 이를 서브 리소스에 명시적으로 표현하는 것을 용인한다. 
 
> 예를 들어 사용자가 `좋아하는` 디바이스 목록을 표현해야 하는 경우 아래와 같다.

_좋은 예_
```text
GET /members/{member-id}/like/devices (관계명이 애매하거나 구체적 표현이 필요할 때)
```