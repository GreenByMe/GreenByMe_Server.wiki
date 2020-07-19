 
## 사용자 미션 상세 정보 조회
 |메소드|경로|짧은설명|
 |:----:|:---:|:---:|
 |GET|/api/missionInfos/{missionInfo_id}|사용자 미션 상세 정보 조회 |

## 요청 헤더 
```
content-type: application/json
```

## 요청 파라미터
```
missionInfo_Id: 사용자 미션 Id
```

## 응답 바디
### 조회 성공
```
{
  "userNickName": "angelHack",
  "missionDetailsDto": {
    "id": 4,
    "category": "NONE",
    "dayCategory": "DAY",
    "subject": "텀블러 사용하기",
    "description": "<h1>이번 한달 <b>텀블러</b>를<br>사용해보는 건 어떨까요?</h1>",
    "expectTree": 0.08086253369272237,
    "expectCo2": 0.3,
    "missionCertificationMethod": {
      "title": "<h2>왜 텀블러 인가요?</h2><br>",
      "text": "<h3>매년 수많은 일회용 컵이<br>생산되고 폐기되고 있습니다.</h3><br>텀블러를 사용해 낭비되는 자원을 절약할 수 있습니다.",
      "missionCertificateCount": "ONE_DAY"
    }
  },
  "finishCount": 1,
  "progress": 1,
  "remainPeriod": 1,
  "startDate": "2020-07-19T21:13:51",
  "endDate": "2020-07-20T21:13:51",
  "missionInfoStatus": "FINISH"
}

```


