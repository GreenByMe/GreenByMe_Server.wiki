Welcome to the GreenByMe_Server wiki!
# API 명세서

BASE URL : http://ec2-13-58-104-154.us-east-2.compute.amazonaws.com:8080

- 사용자
  - [[POST] 회원가입](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BPOST%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85입)
  - [[PUT] 사용자 프로필 사진 변경](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BPUT%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%94%84%EB%A1%9C%ED%95%84-%EC%82%AC%EC%A7%84-%EB%B3%80%EA%B2%BD)
  - [[GET] 사용자 게시물 리스트 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
  - [[GET] 사용자 기대 감소 탄소량, 나무량 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EA%B8%B0%EB%8C%80-%EA%B0%90%EC%86%8C-%ED%83%84%EC%86%8C%EB%9F%89,-%EB%82%98%EB%AC%B4%EB%9F%89-%EC%A1%B0%ED%9A%8C)
  - [[GET] 사용자 상세정보 리스트 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%83%81%EC%84%B8%EC%A0%95%EB%B3%B4-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
  - [[GET] 사용자 진행중 미션 리스트 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A7%84%ED%96%89%EC%A4%91-%EB%AF%B8%EC%85%98-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
  - [[PUT] 사용자 닉네임 변경](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BPUT%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%8B%89%EB%84%A4%EC%9E%84-%EB%B3%80%EA%B2%BD)


- 게시물
  - [[POST] 게시물 저장](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BPOST%5D-%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EC%A0%80%EC%9E%A5)
  - [[PUT] 게시물 변경](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BPUT%5D-%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EB%B3%80%EA%B2%BD)
  - [[DELETE] 게시물 삭제](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BDELETE%5D-%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EC%82%AD%EC%A0%9C)
  - [[GET] 게시물 상세 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)
  - [[GET] 동일한 미션의 전체 게시물 리스트 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EB%8F%99%EC%9D%BC%ED%95%9C-%EB%AF%B8%EC%85%98%EC%9D%98-%EC%A0%84%EC%B2%B4-%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
  - [[GET] 사용자 게시물 리스트 간단 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EA%B0%84%EB%8B%A8-%EC%A1%B0%ED%9A%8CC)
  - [[PUT] 게시물 좋아요 증가](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BPUT%5D-%EA%B2%8C%EC%8B%9C%EB%AC%BC-%EC%A2%8B%EC%95%84%EC%9A%94-%EC%A6%9D%EA%B0%80)



- 사용자 선택 미션
  - [[POST] 사용자 선택 미션 저장](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BPOST%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%84%A0%ED%83%9D-%EB%AF%B8%EC%85%98-%EC%A0%80%EC%9E%A5)
  - [[GET] 사용자 미션 상세 정보 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%AF%B8%EC%85%98-%EC%83%81%EC%84%B8-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)
  - [[DELETE] 사용자 미션 삭제](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BDELETE%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%AF%B8%EC%85%98-%EC%82%AD%EC%A0%9C)
  - [[GET] 사용자 선택 미션 리스트 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%84%A0%ED%83%9D-%EB%AF%B8%EC%85%98-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)




- 미션
  - [[POST] 새로운 미션 저장](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BPOST%5D-%EC%83%88%EB%A1%9C%EC%9A%B4-%EB%AF%B8%EC%85%98-%EC%A0%80%EC%9E%A5)
  - [[DELETE] 미션 삭제](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BDELETE%5D--%EB%AF%B8%EC%85%98-%EC%82%AD%EC%A0%9C)
  - [[GET] 미션 상세 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EB%AF%B8%EC%85%98-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)
  - [[GET] 인기 미션 리스트 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%9D%B8%EA%B8%B0-%EB%AF%B8%EC%85%98-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
  - [[GET] 전체 미션 조회](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%A0%84%EC%B2%B4-%EB%AF%B8%EC%85%98-%EC%A1%B0%ED%9A%8C)
  - [[GET] 카테고리 기반 미션 리스트 검색](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EA%B8%B0%EB%B0%98-%EB%AF%B8%EC%85%98-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EA%B2%80%EC%83%89)
  - [[GET] 카테고리 및 기간 기반 미션 리스트 검색](https://github.com/GreenByMe/GreenByMe_Server/wiki/%5BGET%5D-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%B0%8F-%EA%B8%B0%EA%B0%84-%EA%B8%B0%EB%B0%98-%EB%AF%B8%EC%85%98-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EA%B2%80%EC%83%89)


