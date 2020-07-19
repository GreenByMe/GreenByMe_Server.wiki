 
## 사용자 기대 감소 탄소량, 나무량 조회
 |메소드|경로|짧은설명|
 |:----:|:---:|:---:|
 |GET|/api/users/{userId}/expectTreeCo2}|사용자 미션 진행으로 인한 기대 감소 탄소량, 나무량 조회|

## 요청 헤더 
```
content-type: application/json
```

## 요청 파라미터
```
userId: 사용자의 Id

```

## 응답 바디
### 사용자 기대 감소 탄소량, 나무량 조회 출력
```
{
  "nickNameSentence": "string",
  "expectTreeSentence": "지금까지 벌써 <br><font color=\"#26B679\">0.0개의 나무를</font><br>심으셨군요!",
  "expectCo2": 0,
  "expectTree": 0,
  "progressMissions": 1,
  "progressRates": 100
}
```


