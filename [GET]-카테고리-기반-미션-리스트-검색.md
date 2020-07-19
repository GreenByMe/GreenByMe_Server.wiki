 
## 카테고리 기반 미션 리스트 검색 
 |메소드|경로|짧은설명|
 |:----:|:---:|:---:|
 |GET|/api/missions/categorys/{category}|카테고리 기반 미션 리스트 검색  |

## 요청 헤더 
```
content-type: application/json
```

## 요청 파라미터
```
category: enum type, 미션 카테고리
```

## 응답 바디
### 조회 성공
```
{
  "content": [
    {
      "id": 15,
      "category": "DISPOSABLE",
      "dayCategory": "DAY",
      "subject": "일회용품 줄이기",
      "description": "<h1>오늘 <b>일회용품</b> 사용을<br>줄여 보는 건 어떨까요?</h1><h2>왜 일회용품 인가요?</h2><br><h3>일회용품의 생산과 폐기에<br>배출되는 이산화 탄소가 매우 많습니다.</h3><br>일회용품 사용을 줄여<br> 배출을 막을 수 있습니다.",
      "startDate": "2020-07-19T22:52:30.583",
      "endDate": "2020-07-20T22:52:30.583",
      "pictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/35458_45907_215.jpg",
      "passCandidates": 0
    },
    {
      "id": 14,
      "category": "DISPOSABLE",
      "dayCategory": "WEEK",
      "subject": "일회용품 줄이기",
      "description": "<h1>이번 한 주 <b>일회용품</b>사용을<br>줄여 보는 건 어떨까요?</h1><h2>왜 일회용품 인가요?</h2><br><h3>일회용품의 생산과 폐기에<br>배출되는 이산화 탄소가 매우 많습니다.</h3><br>일회용품 사용을 줄여<br> 배출을 막을 수 있습니다.",
      "startDate": "2020-07-19T22:52:30.583",
      "endDate": "2020-07-26T22:52:30.583",
      "pictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/35458_45907_215.jpg",
      "passCandidates": 0
    },
    {
      "id": 10,
      "category": "DISPOSABLE",
      "dayCategory": "DAY",
      "subject": "일회용품 줄이기",
      "description": "<h1>오늘 하루 <b>일회용품</b>사용을<br>줄여 보는 건 어떨까요?</h1>",
      "startDate": "2020-07-19T22:52:30.583",
      "endDate": "2020-07-20T22:52:30.583",
      "pictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/35458_45907_215.jpg",
      "passCandidates": 0
    },
    {
      "id": 9,
      "category": "DISPOSABLE",
      "dayCategory": "WEEK",
      "subject": "일회용품 줄이기",
      "description": "<h1>이번 한 주 <b>일회용품</b>사용을<br>줄여 보는 건 어떨까요?</h1>",
      "startDate": "2020-07-19T22:52:30.583",
      "endDate": "2020-07-26T22:52:30.583",
      "pictureUrl": "http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080/api/missions/images/35458_45907_215.jpg",
      "passCandidates": 0
    }
  ],
  "pageable": {
    "sort": {
      "sorted": true,
      "unsorted": false,
      "empty": false
    },
    "pageNumber": 0,
    "pageSize": 10,
    "offset": 0,
    "unpaged": false,
    "paged": true
  },
  "last": true,
  "totalPages": 1,
  "totalElements": 4,
  "sort": {
    "sorted": true,
    "unsorted": false,
    "empty": false
  },
  "numberOfElements": 4,
  "first": true,
  "size": 10,
  "number": 0,
  "empty": false
}
```


