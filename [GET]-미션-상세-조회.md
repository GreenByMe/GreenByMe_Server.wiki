 
## 미션 상세 조회
 |메소드|경로|짧은설명|
 |:----:|:---:|:---:|
 |GET|/api/missions/{mission_id}|미션 상세 조회|

## 요청 헤더 
```
content-type: application/json
```

## 요청 파라미터
```
mission_id: 미션 Id
```

## 응답 바디
### 조회 성공
```
{
  "id": 4,
  "category": "NONE",
  "dayCategory": "DAY",
  "subject": "텀블러 사용하기",
  "description": "<h1>이번 한달 <b>텀블러</b>를<br>사용해보는 건 어떨까요?</h1>",
  "expectTree": 0.08086253369272237,
  "expectCo2": 0.3,
  "pictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/tumblr.jpg",
  "missionCertificationMethod": {
    "title": "<h2>왜 텀블러 인가요?</h2><br>",
    "text": "<h3>매년 수많은 일회용 컵이<br>생산되고 폐기되고 있습니다.</h3><br>텀블러를 사용해 낭비되는 자원을 절약할 수 있습니다.",
    "missionCertificateCount": "ONE_DAY"
  },
  "startDate": "2020-07-19T22:45:24.512",
  "endDate": "2020-07-20T22:45:24.512",
  "passCandidatesCount": 1,
  "progressByMissionId": 1
}
```


