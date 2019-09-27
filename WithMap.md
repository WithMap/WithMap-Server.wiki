# WithMap API 문서



## 📝 목차

- 회원 API

  - [로그인](https://github.com/WithMap/WithMap-Server/wiki/WithMap#%EB%A1%9C%EA%B7%B8%EC%9D%B8)

  - [회원가입](https://github.com/WithMap/WithMap-Server/wiki/WithMap#%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
  
  - [중복확인](https://github.com/WithMap/WithMap-Server/wiki/WithMap#%EC%A4%91%EB%B3%B5%ED%99%95%EC%9D%B8)

  - [내가 등록한 핀 조회](https://github.com/WithMap/WithMap-Server/wiki/WithMap#%EB%82%B4%EA%B0%80-%EB%93%B1%EB%A1%9D%ED%95%9C-%ED%95%80-%EC%A1%B0%ED%9A%8C)

  - [내 정보 조회](https://github.com/WithMap/WithMap-Server/wiki/WithMap#%EB%82%B4-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)



    

- 핀 API

  - [주위 모든 핀 조회](https://github.com/WithMap/WithMap-Server/wiki/WithMap#%EC%A3%BC%EC%9C%84-%EB%AA%A8%EB%93%A0-%ED%95%80-%EC%A1%B0%ED%9A%8C)
  - [핀 상세조회](https://github.com/WithMap/WithMap-Server/wiki/WithMap#%EC%83%81%EC%84%B8-%ED%95%80-%EC%A1%B0%ED%9A%8C)
  - [핀 작성하기](https://github.com/WithMap/WithMap-Server/wiki/WithMap#%ED%95%80-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)
  - [핀 수정하기](https://github.com/WithMap/WithMap-Server/wiki/WithMap#%ED%95%80-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)
  - [핀 추천하기](https://github.com/WithMap/WithMap-Server/wiki/recommendpin)
  - [핀 신고하기](https://github.com/WithMap/WithMap-Server/wiki/reportpin)

  

- ErrorType

  - [400](https://github.com/WithMap/WithMap-Server/wiki/WithMap#400)

  - [401](https://github.com/WithMap/WithMap-Server/wiki/WithMap#401)

  - [403](https://github.com/WithMap/WithMap-Server/wiki/WithMap#403)

  - [404](https://github.com/WithMap/WithMap-Server/wiki/WithMap#404)

  - [409](https://github.com/WithMap/WithMap-Server/wiki/WithMap#409)

    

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

** type
0 : OBSTACLE;
1 : CURB;
2 : DIRTROAD;
3 : NARROWROAD;
4 : RESTROOM;
5 : RESTAURANT;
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
[
{
"crtDate":2019-09-21 16:06:00,
"updDate":2019-09-24 18:57:39,
"id":1,"userId":null,
"unimprovedName":null,
"improvedName":"세종문화회관 광화문아띠(지하1층) 남측",
"type":4,
"latitude":37.57261267,
"longitude":126.9757016,
"address":"종로구 세종로 81-4",
"state":true,
"likeCount":3
},...
]

```

# 상세 핀 조회

### 요청 헤더

```
Content-Type: application/json
Authorization : token
```

### 응답 바디
```
{
"pin": {
       "crtDate":2019-09-26 18:07:32,
       "updDate":2019-09-26 18:43:06,
       "id":4643,
       "userId":1,
       "unimprovedName":"dfssd",
       "improvedName":"iname",
       "type":4,
       "latitude":0.0,
       "longitude":0.0,
       "address":"address",
       "state":true,
       "likeCount":1
       },
"pinImages": [
             {
               "crtDate":2019-09-26 18:07:35,
               "updDate":2019-09-26 18:07:35,
               "imagePath":"https://storage.cloud.google.com/withmap-253307.appspot.com/-2019-09-26-          
                           180732894.jpg",
               "state":false
             },
              ...],
"mine":true,
"recommended":true,
"detailContents":
                { // type 0,1,2,3
                 "id" : 1,
                 "comment" : "길이 불편해요"
                }
                 { // type 4
                  "id":1,
                  "useableTime":"정시(09:00 ~ 22:30)",
                  "departmentNumber":"02-399-1553"
                 }
                { // type 5
                 "id" : 1,
                 "number" : "010-1234-1234",
                 "classification" : 0,
                 "site" : "www.~~~.com",
                 "useableTime" : "24시",
                 "comment" : "여기 맛집이네요"
                }

}

** mine : 자신이 쓴 글일땐 true
** recommended : 이미 추천할 글일땐 true
** classification 0(식당), 1(까페), 2(기타)
```

# 핀 작성하기

### 요청 헤더

```
Content-Type: multipart/form-data
Authorization : token
```

### 요청 바디

```
pin (key 는 "pin")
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

files : multipart.body 타입의 이미지 배열

**DetailContent

type - 0, 1, 2, 3 (road)
{
   "comment" : "여기 너무 불편해요"
}

type - 4 (restroom)
{
   "useableTime" : "오전 11시 ~ 오후 12시까지"
   "departmentNumber" : "010-1234-1231"
}

type - 5 (restaurant)
{
   "name" : "홍대밀방"
   "number" : "02)312-2323"
   "Classification" : 0
   "url" : "www.dsfdsf.com"
   "useableTime" : "오전 11시 ~ 오후 12시"
   "comment" : "여기 맛있어요"
}

** type5(식당)의 Classification
0 -> 식당
1 -> 까페
2 -> 기타
```

- [요청 참고링크](https://github.com/parkdaye/boostcamp3_A/blob/develop/app/src/main/java/com/aone/menurandomchoice/repository/remote/APIInterface.java)
: @multipart 보내는 부분 참고



# 400

### 응답 형식

```
{
	"ErrorType" : "bad request",
	"message" : "요청 쿼리가 유효하지 않습니다."
}
```

# 401

### 응답 형식

```
{
	"ErrorType" : "unauthorized",
	"message" : "토큰 형식이 유효하지 않습니다."
}
```

# 403

### 응답 형식

```
{
	"ErrorType" : "forbidden",
	"message" : "해당 페이지에 접근 권한이 없습니다."
}
```

# 404

### 응답 형식

```
{
	"ErrorType" : "not found",
	"message" : "해당 페이지를 찾을 수 없습니다."
}
```

# 409

### 응답 형식

```
{
	"ErrorType" : "conflict",
	"message" : "이미 존재하는 데이터입니다."
}
```

