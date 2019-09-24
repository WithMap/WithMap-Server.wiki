# WithMap API 문서



## 📝 목차

- 회원 API

  - [로그인](https://github.com/WithMap/WithMap-Server/wiki/login)

  - [회원가입](https://github.com/WithMap/WithMap-Server/wiki/signup)

  - [내 정보 조회](https://github.com/WithMap/WithMap-Server/wiki/myinfo)

  - [내가 등록한 핀 조회](https://github.com/WithMap/WithMap-Server/wiki/mypins)

    

- 핀 API

  - [주위 모든 핀 조회](https://github.com/WithMap/WithMap-Server/wiki/pins)
  - [핀 상세조회](https://github.com/WithMap/WithMap-Server/wiki/selectpin)
  - [핀 작성하기](https://github.com/WithMap/WithMap-Server/wiki/writepin)
  - [핀 수정하기](https://github.com/WithMap/WithMap-Server/wiki/updatepin)
  - [핀 삭제하기](https://github.com/WithMap/WithMap-Server/wiki/deletepin)
  - [핀 추천하기](https://github.com/WithMap/WithMap-Server/wiki/recommendpin)
  - [핀 신고하기](https://github.com/WithMap/WithMap-Server/wiki/reportpin)

  

- ErrorType

  - [400](https://github.com/WithMap/WithMap-Server/wiki/400)

  - [401](https://github.com/WithMap/WithMap-Server/wiki/401)

  - [403](https://github.com/WithMap/WithMap-Server/wiki/403)

  - [404](https://github.com/WithMap/WithMap-Server/wiki/404)

  - [409](https://github.com/WithMap/WithMap-Server/wiki/409)

    

- 비고

  -Status 200, 204일 경우 응답 바디 없음

  -Status에 따라 errorType이 바뀜

  -회원가입, 로그인 api 요청을 제외한 모든 api 요청 header에 token 필요

  -token의 만료기간은 7일 (변경될 수 있음)







# 로그인

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```
{
"email" : "daye@ds.com",
"password" : "dayedaye"
}
```





# 회원가입

### 요청 헤더

```
Content-Type: application/json
```

### 요청 바디

```
{
  "password" : "dayedaye",
  "email": "daye@dss.com",
  "name": "daye",
  "gender": "f",
  "year": 1995,
  "disable": "n",
  "point": 1000000
}

** 비밀번호는 꼭 8자리 이상
```

### 





# 내가 정보 조회, 내가 등록한 핀 조회

### 요청 헤더

```
Content-Type: application/json
Authorization : token
```







# 주위 모든 핀 조회

### 요청 헤더

```
Content-Type: application/json
Authorization : token
```







# 핀 작성하기

### 요청 헤더

```
Content-Type: application/json
Authorization : token
```

### 요청 바디

```
{
  "address": "address",
  "improvedName": "iname",
  "latitude": 0.000,
  "longitude": 0.0000,
  "state": false,
  "type": 1,
  "likeCount" : 0,
  "unimprovedName": "uiname",
  "userId": 1
}
```







# 400

### 응답 형식

```
{
	"ErrorType" : "bad request",
	"message" : "토큰 형식이 유효하지 않습니다."
}
```



