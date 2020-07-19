 
## 사용자 선택 미션 리스트 조회
 |메소드|경로|짧은설명|
 |:----:|:---:|:---:|
 |GET|/api/missionInfos/users/{userId}|사용자 선택 미션 리스트 조회 |

## 요청 헤더 
```
content-type: application/json
```

## 요청 파라미터
```
userId: 사용자 Id
```

## 응답 바디
### 조회 성공
```
[
  {
    "missionInfoId": 22,
    "missionTitle": "양치컵 사용하기",
    "finishCount": 28,
    "progress": 1,
    "manyPeople": 3,
    "startDate": "2020-07-19T20:24:11",
    "endDate": "2020-08-18T20:24:11",
    "pictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/tooth.jpg"
  },
  {
    "missionInfoId": 25,
    "missionTitle": "일회용품 줄이기",
    "finishCount": 28,
    "progress": 0,
    "manyPeople": 1,
    "startDate": "2020-07-19T21:11:48",
    "endDate": "2020-08-18T21:11:48",
    "pictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/tooth.jpg"
  },
  {
    "missionInfoId": 27,
    "missionTitle": "텀블러 사용하기",
    "finishCount": 1,
    "progress": 0,
    "manyPeople": 1,
    "startDate": "2020-07-19T21:13:53",
    "endDate": "2020-07-20T21:13:53",
    "pictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/tumblr.jpg"
  },
  {
    "missionInfoId": 30,
    "missionTitle": "양치컵 사용하기",
    "finishCount": 28,
    "progress": 1,
    "manyPeople": 3,
    "startDate": "2020-07-19T22:27:59",
    "endDate": "2020-08-18T22:27:59",
    "pictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/tooth.jpg"
  }
]

```


