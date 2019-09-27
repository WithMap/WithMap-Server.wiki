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

  -Status 200, 204일 경우 응답 바디 없을 수도 있음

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
** gender : f/m
** disable : y/n
```

### 





# 중복확인

### 요청 헤더

```
Content-Type: application/json
```

### 요청 url

```
/withmap/users/{content}/check

** content는 "email" 또는 "name" 
ex) /withmap/users/email/check?query=daye@ds.com
ex) /withmap/users/name/check?query=name
```

### 



# 내가 등록한 핀 조회

### 요청 헤더

```
Content-Type: application/json
Authorization : token
```

### 응답 바디

```
[
   {
      "crtDate":2019-09-26 18:07:32,
      "updDate":2019-09-26 18:43:06,
      "id":4643,
      "userId":1,
      "unimprovedName":"dfssd",
      "improvedName":"iname",
      "type":1,
      "latitude":0.0,
      "longitude":0.0,
      "address":"address",
      "state":true,
      "likeCount":1
    }
]
```


# 내 정보 조회

### 요청 헤더

```
Content-Type: application/json
Authorization : token
```

### 응답 바디

```
{
  "id": 1,
  "name": "최선재",
  "email": "homeskin@naver.com",
  "gender": "m",
  "year": 1996,
  "disable": "n",
  "point": 5000
}
```





# 주위 모든 핀 조회

### 요청 헤더

```
Content-Type: application/json
Authorization : token
```

### 응답 바디
```
[{"crtDate":2019-09-21 16:06:00,"updDate":2019-09-24 18:57:39,"id":1,"userId":null,"unimprovedName":null,"improvedName":"세종문화회관 광화문아띠(지하1층) 남측","type":4,"latitude":37.57261267,"longitude":126.9757016,"address":"종로구 세종로 81-4","state":true,"likeCount":3},{"crtDate":2019-09-21 16:06:00,"updDate":2019-09-26 09:42:39,"id":2,"userId":null,"unimprovedName":null,"improvedName":"세종문화회관 충무공이야기(지하2층)","type":4,"latitude":37.57261267,"longitude":126.9757016,"address":"종로구 세종로 81-4","state":true,"likeCount":1},{"crtDate":2019-09-21 16:06:00,"updDate":2019-09-26 09:43:20,"id":3,"userId":null,"unimprovedName":null,"improvedName":"세종문화회관 예술동가동 예인홀 로비(1층)","type":4,"latitude":37.57261267,"longitude":126.9757016,"address":"종로구 세종로 81-4","state":true,"likeCount":1},{"crtDate":2019-09-21 16:06:00,"updDate":2019-09-21 16:06:00,"id":2239,"userId":null,"unimprovedName":null,"improvedName":"세종문화회관 사무동 1층2층 로비","type":4,"latitude":37.57261267,"longitude":126.9757016,"address":"종로구 세종로 81-4","state":true,"likeCount":0},{"crtDate":2019-09-21 16:06:00,"updDate":2019-09-21 16:06:00,"id":2240,"userId":null,"unimprovedName":null,"improvedName":"세종문화회관 광화문아띠(지하1층) 북측","type":4,"latitude":37.57261267,"longitude":126.9757016,"address":"종로구 세종로 81-4","state":true,"likeCount":0},{"crtDate":2019-09-21 16:06:00,"updDate":2019-09-21 16:06:00,"id":4579,"userId":null,"unimprovedName":null,"improvedName":"세종문화회관 광화문아띠(지하1층) 남측","type":4,"latitude":37.57261267,"longitude":126.9757016,"address":"종로구 세종로 81-4","state":true,"likeCount":0},{"crtDate":2019-09-21 16:06:00,"updDate":2019-09-21 16:06:00,"id":4580,"userId":null,"unimprovedName":null,"improvedName":"세종문화회관 광화문아띠(지하1층) 남측","type":4,"latitude":37.57261267,"longitude":126.9757016,"address":"종로구 세종로 81-4","state":true,"likeCount":0}]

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



