**JWT = Json Web Token**

구조 : Header, Payload, Signature 

구분자 : "."

``` xxxxx.yyyyy.zzzzz ```

JWT 사용 시나리오
권한 부여(Authorization):
이것은 JWT를 사용하는 가장 일반적인 시나리오입니다. 사용자가 로그인한 후, 각 후속 요청은 JWT를 포함하여 사용자가 해당 토큰으로 허용된 경로, 서비스 및 리소스에 액세스할 수 있게 합니다. 싱글 사인 온(Single Sign On)은 작은 오버헤드와 다양한 도메인에서 쉽게 사용할 수 있는 능력 때문에 요즘 널리 사용되고 있습니다.

정보 교환(Information Exchange):
JSON 웹 토큰은 당사자 간에 정보를 안전하게 전송하는 좋은 방법입니다. 예를 들어, JWT는 공개/개인 키 쌍을 사용하여 서명할 수 있기 때문에 발신자가 자신이 주장하는 사람인지 확인할 수 있습니다. 또한, 서명이 헤더와 페이로드를 사용하여 계산되므로 콘텐츠가 변조되지 않았음을 확인할 수 있습니다.

**Header** : 타입 + 알고리즘 
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload **: 
```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```
Claim은 사용자에 대한 데이터를 이야기합니다. 그래서 발급자, 토큰 만료시간, 식별자 등을 포함할 수 있습니다.

- Registered Claims
- Public Claims
- Private Claims

**서명된 토큰의 경우 이 정보는 변조로부터 보호되지만 누구나 읽을 수 있습니다. 암호화되지 않은 경우 JWT의 페이로드 또는 헤더 요소에 비밀 정보를 넣지 마세요.**

**Signature **: 열람은 누구든지 가능하지만 서명은 위조가 불가능하다.

For example if you want to use the HMAC SHA256 algorithm, the signature will be created in the following way:
```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)
```
메시지가 전송 중에 변경되지 않았음을 확인하는 데 사용됩니다. 또한, 개인 키로 서명된 토큰의 경우 JWT의 발신자가 자신이 주장하는 사람임을 확인할 수 있습니다.

작동 👍
- 인증 시 사용자가 자격 증명을 사용하여 성공적으로 로그인하면 JSON 웹 토큰이 반환
- 사용자가 보호된 경로나 리소스에 액세스하려고 할 때마다 사용자 에이전트는 일반적으로 Bearer 스키마를 사용하여 Authorization 헤더 에 JWT를 보내야 합니다 . 
```
Authorization: Bearer <token>
```

<img src="https://github.com/tmdgus717/issue-tracker/assets/67327887/0be77186-8382-4724-a026-667ac2659e30" width="50%" height="50%">

<a href = "https://jwt.io/introduction" > jwt.io </a>

<a href= "https://github.com/jwtk/jjwt#quickstart">jwt 라이브러리 문서</a>