```
description: 한 게시물의 상세 정보를 반환
```
### Attribute Definition
|  attribute  |      data type       | description         |
| :---------: | :------------------: | ------------------- |
|     id      |         Long         | post 고유의 id      |
|    title    |        String        | 제목                |
|   content   |        String        | 내용                |
|  category   |        String        | 카테고리 이름       |
| categoryId  |         Long         | 카테고리 고유의 id -> 클릭 시 GET /category/:id를 호출하는 것도 좋을 것 같아서 혹시 몰라 json으로 보내드립니다!  |
| createdDate | Timestamp (datetime) | 생성일자            |
| commentNum  |         Int          | 댓글 수             |
|   writer    |        String        | 글쓴이              |
| writerPhoto |        String        | 글쓴이의 프로필사진 |
|    likes    |         Long         | 좋아요 수           |


### Response Example
```json
// http://localhost:8080/post/1

{
  "id": 1,
  "title": "제목",
  "content": "내용 - 긺",
  "category": "bla-bla",
  "writerPhoto": "http://~~~.png",
  "createdDate": "2011-08-21T05:11:09.000+00:00",
  "writer": "lynn",
  "commentNum": 34,
  "categoryId": 5,
  "likes": 12
}
```