 
## 사용자 진행중 미션 리스트 조회
 |메소드|경로|짧은설명|
 |:----:|:---:|:---:|
 |GET|/api/users/{userId}/missionInfos|사용자 진행중 미션 리스트 조회|

## 요청 헤더 
```
content-type: application/json
```

## 요청 파라미터
```
userId: 사용자의 Id
```

## 응답 바디
### 조회 성공
```
[
  {
    "missionInfoId": 22,
    "missionId": 6,
    "missionPictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/tooth.jpg",
    "missionInfoStatus": "IN_PROGRESS",
    "finishCount": 28,
    "progress": 1,
    "remainPeriod": 30,
    "startDate": "2020-07-19T20:24:11",
    "endDate": "2020-08-18T20:24:11"
  },
  {
    "missionInfoId": 27,
    "missionId": 4,
    "missionPictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/tumblr.jpg",
    "missionInfoStatus": "IN_PROGRESS",
    "finishCount": 1,
    "progress": 0,
    "remainPeriod": 1,
    "startDate": "2020-07-19T21:13:53",
    "endDate": "2020-07-20T21:13:53"
  },
  {
    "missionInfoId": 25,
    "missionId": 13,
    "missionPictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/tooth.jpg",
    "missionInfoStatus": "IN_PROGRESS",
    "finishCount": 28,
    "progress": 0,
    "remainPeriod": 30,
    "startDate": "2020-07-19T21:11:48",
    "endDate": "2020-08-18T21:11:48"
  }
]
```


