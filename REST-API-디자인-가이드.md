# REST API 디자인 가이드

- REST API 설계 시 가장 중요한 항목은 다음의 2가지로 요약할 수 있습니다.

  📌 URI는 **정보의 자원을 표현**해야 한다.

  📌 자원에 대한 행위는 HTTP Method(**`GET`**, **`POST`**, **`PUT/PATCH`**, **`DELETE`**)로 표현한다.

### HTTP Method

- **POST, GET, PUT/PATCH, DELETE 이 5가지의 Method를 가지고 CRUD를 할 수 있습니다.**

| METHOD | 역할                                                                                                   |
| ------ | ------------------------------------------------------------------------------------------------------ |
| POST   | POST를 통해 해당 URI를 요청하면 리소스를 **생성**한다.                                                 |
| GET    | GET을 통해 리소스를 **조회**합니다. 리소스를 **조회**하고 해당 도큐먼트에 대한 자세한 정보를 가져온다. |
| PUT    | PUT을 통해 해당 리소스를 **수정**한다.                                                                 |
| PATCH  | PATCH를 통해 해당 리소스를 **수정**한다.                                                               |
| DELETE | DELETE를 통해 해당 리소스를 **삭제**한다.                                                              |

> [PUT과 PATCH 차이](https://velog.io/@vagabondms/%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%84%B0%EB%94%94-PUT%EA%B3%BC-PATCH-%EC%B0%A8%EC%9D%B4)

<br />

# REST API URI 설계 규칙

## URI는 직관적으로

- URI만 봐도 무엇을 하는 것인지 상세 스펙을 보지 않아도 알 수 있어야 한다.
- 본인만 인지하고 있는 축약어라면 사용하지 않고 가능한 풀네임을 사용한다.

_나쁜 예_

```text
GET /store/serv/{item-id}
```

_좋은 예_

```text
GET /store/service/{item-id}
```

<br/>

## URI에 API 표기

- API임을 URI에서 표현되어야 한다.
- 별도의 백엔드 API 서버로 분리되어 있다면 **3차 도메인**으로 표기한다.
- 단일 프로젝트에서 웹 페이지와 API를 모두 다루고 있다면 **API Path**에서 API 요청임을 표기해야한다.

_나쁜 예_

```text
GET www.example.com/v1/members

GET member.example.com/v1/members
```

_좋은 예_

```text
GET api.example.com/v1/members

GET member.example.com/api/v1/members
```

<br/>

## URI에 버전을 명시

- URI 경로에 API 버전을 포함시킨다.
- 버저닝 표기는 `/api/{version}/` 리소스 템플릿을 사용한다.
- URI는 상위 → 하위 계층으로 내려가야한다.
- 다시 말해 **변화가 더 적은 곳이 앞에 선언 되어야 한다.**

_나쁜 예_

```text
GET www.example.com/v1/api/members
```

_좋은 예_

```text
GET www.example.com/api/v1/members

GET api.example.com/v1/members
```

<br/>

## 리소스명은 가능한 동사보다는 명사를 사용

- URI는 정보의 자원을 표현해야 한다.
- URI는 자원(리소스)를 표현하는데 중점을 두어야 하므로 **행위에 대한 표현**이 들어가서는 안된다.
- 단, **복잡한 행위에 대해서만 동사를 URI에 포함시키는 것을 용인**한다.
  - 동사를 포함하는 URI 규칙은 `/리소스/{리소스ID}/행위` 템플릿을 따른다.

_나쁜 예_

```text
GET /members/delete/{member-id}

PATCH /members/init/password
PATCH /members/change/password
```

_좋은 예_

```text
DELETE /members/{member-id}

✅ 비밀번호 초기화 → 비밀번호 변경 비지니스 로직일 때 초기화와 변경을 함께 표현하기 모호함
✅ 따라서 행위에 대해서 동사 사용을 용인
PATCH /members/{member-id}/password/init
PATCH /members/{member-id}/password/change
```

<br />

## 자원에 대한 행위는 HTTP Method(`GET`, `POST`, `PUT/PATCH`, `DELETE` 등)로 표현

> 회원 정보를 가져올 때는 `GET`  
>  회원 추가 시의 행위를 표현하고자 할 때는 `POST` Method를 사용하여 표현한다.

_나쁜 예_

```text
GET /members/show/{member-id} ❌ show는 행위. 보겠다는 의도는 알겠지만 권장하지 않음

PATCH /members/change/profile-image ❌ change는 행위. 바꾼다는 의도는 알겠지만 권장하지 않음

GET /members/insert ❌ GET 메서드는 리소스 생성에 맞지 않음
```

_좋은 예_

```text
GET /members/{member-id} ✅

PATCH /members/{member-id}/profile-image ✅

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

## URI는 `kebab-case` 사용

- URI를 쉽게 읽고 해석하기 위해, 불가피하게 긴 URI 경로를 사용하게 된다면 `kebab-case`를 사용한다.
- `camelCase`를 사용하지 않는다.
- `snake_case`를 사용하지 않는다.
- 공백을 포함하지 않는다.
- 특수 문자를 포함하지 않는다.

_나쁜 예_

```text
GET /store/vendor_management/{vendor-id}

GET /store/itemManagement/{item-id}
```

_좋은 예_

```text
GET /store/vendor-management/{vendor-id}

GET /store/item-management/{item-id}
```

<br />

## Parameter, Body는 `camelCase` 사용

- Request Parameter와 Request Body에서 사용되는 변수, 객체는 `camelCase`를 사용한다.

_나쁜 예_

```text
GET /users?user_id=
```

_좋은 예_

```text
GET /users?userId=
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

## 리소스는 복수형으로

- 리소스는 **복수형**과 **단수형**으로 표현할 수 있다.
- **복수형**과 **단수형** 을 구분하기 위해 **Collection**과 **Document**의 차이점을 알아야 한다.
  - `Document` : 단순히 문서로 이해해도 되고, 한 객체라고 이해한다.
  - `Collection` : 문서(`Document`)들의 집합, 객체(`Document`)들의 집합이라고 이해한다.
- 즉, **Collection**은 **복수형**으로, **Document**는 **단수형**으로 표기한다.

_나쁜 예_

```text
GET /reply

GET /reply/{reply-id}
```

_좋은 예_

```text
GET /replies - 댓글 컬렉션을 조회한다.

POST /replies - 댓글 컬렉션에 새로운 댓글을 추가한다.

GET /replies/{reply-id} - 댓글 컬렉션에서 댓글 ID에 해당하는 특정 리소스를 조회한다.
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

## Path에 리소스 ID는 가능한 1개만 사용

- 가능한 URI는 비교적 간단하게 유지한다.
- 따라서 찾고자 하는 리소스의 ID를 URI에 포함시킬때는 **가능한 1개만 Path Variable에 포함**시킨다.
  > 특정 리소스의 특정 하위 리소스를 찾는게 필요하면 **상위 리소스의 ID 없이 하위 리소스를 중심으로 한 API를 통해 하위 리소스 ID로 직접 조회**한다.
- 가능한 `/리소스/{리소스ID}/하위 리소스` 보다 더 복잡하게 구성하지 않는 것이 좋다.

_나쁜 예_

```text
GET /api/v1/orders/{order-id}/courses/{course-id} - 특정 주문의 특정 강의 조회
```

_좋은 예_

```text
GET /api/v1/orders/{order-id} - 특정 주문 조회

GET /api/v1/orders/{order-id}/courses - 특정 주문의 모든 강의 조회

GET /api/v1/courses/{course-id} - 특정 주문의 특정 강의 조회
```

<br />

## REST 리소스 간 연관 관계는 슬래시 구분자(`/`)로 계층 관계로 표현

- 일반적으로 소유 `has`의 관계를 표현할 때 `/리소스명/{리소스ID}/관계가 있는 다른 리소스명`으로 표현할 수 있다.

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

<br />

## 일관성 유지하기

- URI에 일관된 용어를 사용한다.
  > 예를 들어 `사용자`를 `member`로 하기로 했다면 `사용자`에 대해서는 `member`를 유지해야 한다.  
  >  어디는 `member`, 어디는 `user`, 어디는 `client` 등으로 진행해서는 일관성이 떨어지고, API를 보는 사람마다 서로 다르게 해석할 수 있게 되므로 이런 사용은 허용하지 않는다.

_나쁜 예_

```text
GET /api/v1/members

GET /api/v1/users/{user-id}

GET /api/v1/members/{user-id}
```

_좋은 예_

```text
GET /api/v1/members

GET /api/v1/members/{member-id}
```
