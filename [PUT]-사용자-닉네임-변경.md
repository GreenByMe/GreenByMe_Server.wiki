 
## 사용자 닉네임 변경
 |메소드|경로|짧은설명|
 |:----:|:---:|:---:|
 |PUT|/api/users/nickname|사용자 닉네임 변경 |

## 요청 헤더 
```
content-type: application/json
```

## 요청 바디
```
String nickName: 사용자 닉네임
Long userId: 사용자 Id
```

## 응답 바디
### 변경 성공
```
{
  "userId": 2
}
```


