# REST API `Request Body`, `Response Body` 설계 규칙

## 최소 스펙 유지하기 (YAGNI, You Aren't Going to Need It)

- 가능한 **API의 크기를 최소화**한다.
- API를 만들때는 현재 필요한 것들만 포함시킨다.
- 항상 필요 스펙에 한해서만 추가하며, **확실하지 않은 필드를 미리 추가하지 않는다.**
- **사용하지 않는 필드가 확실하다면 해당 필드는 꼭 삭제**한다.

> API에 **신규 필드를 넣는 것은 전혀 어렵지 않다.**  
>  기존 사용자들에게 전혀 영향을 끼치지 않으면서 추가할 수 있다.  
>  하지만, **이미 존재하는 필드를 수정/삭제 하는 것은 너무나 어렵다.**

<br/>

## `camelCase` 사용하기

- Request Body, Response Body의 필드들을 `camelCase`를 사용한다.
- `kebab-case`를 사용하지 않는다.
- `snake_case`를 사용하지 않는다.

_나쁜 예_

```json
{
  "animal-type": "dog",
  "animal_name": "happy"
}
```

_좋은 예_

```json
{
  "animalType": "dog",
  "animalName": "happy"
}
```

<br/>

## 표준 포맷 사용하기

- API의 데이터는 누가 봐도 **직관적으로 무슨 데이터인지 이해할 수 있는 형태**여야 한다.
  > 예를 들어, (특별한 이유가 없는 한) **UNIX 타임스탬프 등을 날짜 데이터로 사용하면 안된다.**  
  > 일시 데이터로 `1423314000`로 오면 이 값이 무엇을 뜻하는지 바로 알기 어렵다.  
  > 가능하면 일시 등의 날짜 데이터는 `RFC 3339` 혹은 `ISO-8601` 정의된 날짜 및 시간 형식을 사용한다.
  >
  > - 일자: `2024-08-06`
  > - 일시: `2024-08-06T14:07:17` 혹은 `2024-08-06 14:07:17`

_나쁜 예_

```json
{
  "createdDate": 1423314000
}
```

_좋은 예_

```json
{
  "createdDate": "2024-08-06T14:07:17"
}
```

<br/>

## Boolean 타입에 `null` 사용 금지

- Boolean은 기본적으로 **참과 거짓 두 값의 열거형**과 다를바 없다.
- 의미 있는 `null` 값이 있는 경우라면 **Enum으로 대체**하는 것이 좋다.
  > 예를 들어 `null`, `true`, `false`에 각각 의미가 있다면 `YES`, `NO`, `UNKNOWN`으로 표현하는 것이 더 좋다.

_나쁜 예_

```json
{
  "isPassed": null // or true or false
}
```

_좋은 예_

```json
{
  "passStatus": "READY" // or PASS or FAIL
}
```

<br/>

## 제한된 문자열 값은 열거형(`Enum`)으로 표현

- Enum 은 제한된 문자열 값의 집합을 의미한다.
- `ADMIN`, `MANAGER`, `USER` 와 같이 제한된 문자열 값이 있는 경우 ENUM 으로 표현하는 것이 좋다.
- 단순 문자열로 표현할 경우 무슨 값이든 나올 수 있음을 의미하기 때문에 **사용자 측에서 값을 예상하기 힘들다.**
- **제한된 값 외에는 없음**을 표현해야 한다.

<br/>

## 열거형(`Enum`)은 문자열로 표현

- Enum은 기본적으로 `ordinal`값을 가지고 있으며, `ordinal`은 숫자값이다.
- `ordinal`은 Enum의 순서를 의미하며, Enum의 순서가 바뀌면 `ordinal` 값도 바뀐다.
- 특히 어떤 값을 의미하는 지 명확하지 않다.
- 따라서, REST API에서 **Enum을 사용할 때는 항상 문자열 값을 사용**한다.

_나쁜 예_

```json
{
  "passStatus": 1 // or 2 or 3
}
```

_좋은 예_

```json
{
  "passStatus": "READY" // or PASS or FAIL
}
```

<br/>

## 복수형 빈 값은 빈 배열로

- 흔히 사용하는 `ORM(JPA, TypeORM 등)`을 보면 복수형을 조회할 때 **값이 없으면 빈 배열을 반환**한다.
- 이로 인해 복수형 조회 시에 `Null` 혹은 `Undefined` 문제를 대응할 필요가 없다.
- 따라서, 복수형 필드는 조회 결과가 없을 경우 무조건 빈배열(`[]`)을 사용한다.

_나쁜 예_

```json
{
  "users": null
}
```

_좋은 예_

```json
{
  "users": []
}
```
