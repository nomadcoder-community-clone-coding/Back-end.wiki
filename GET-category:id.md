```
description: 카테고리 선택 시 해당 카테고리의 게시물 리스트 반환
```
### Attribute Definition
|  attribute  |      data type       | description         |
| :---------: | :------------------: | ------------------- |
|     id      |         Long         | post 고유의 id      |
|    title    |        String        | 제목                |
|  category   |        String        | 카테고리 이름       |
|   writer    |        String        | 글쓴이              |
| writerPhoto |        String        | 글쓴이의 프로필사진 |
| createdDate | Timestamp (datetime) | 생성일자            |
| commentNum  |         Int          | 댓글 수             |
|    likes    |         Long         | 좋아요 수           |


### Response Example
최신 순으로 정렬되어 있음.
```json
// http://localhost:8080/category/5

[
  {
    "id": 2,
    "title": "dsf",
    "category": "bla-bla",
    "writerPhoto": null,
    "createdDate": "2011-08-22T06:03:18.000+00:00",
    "writer": "sdfsdf",
    "commentNum": 34,
    "likes": 12
  },
  {
    "id": 1,
    "title": "제목",
    "category": "bla-bla",
    "writerPhoto": null,
    "createdDate": "2011-08-21T05:11:09.000+00:00",
    "writer": "lynn",
    "commentNum": 12,
    "likes": 3
  }
]
```