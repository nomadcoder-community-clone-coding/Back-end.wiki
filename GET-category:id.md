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
// http://localhost:8080/category/3

[
  {
   "id":8,
   "title":"코코아톡 17기 첼린지 후기",
   "category":"html_css",
   "writer":"dmdtkrlfdn",
   "writerPhoto":null,
   "createdDate":"2021-05-26T15:00:00.000+00:00",
   "commentNum":1,
   "likes":3
  },
  {
   "id":7,
   "title":"코코아톡 17기 챌린지 후기!",
   "category":"html_css",
   "writer":"jywoo9",
   "writerPhoto":null,
   "createdDate":"2021-05-26T15:00:00.000+00:00",
   "commentNum":1,
   "likes":3
  },
  {
   "id":5,
   "title":"코코아톡 17기 챌린지 후기",
   "category":"html_css",
   "writer":"ckh2156",
   "writerPhoto":null,
   "createdDate":"2021-05-27T15:00:00.000+00:00",
   "commentNum":2,
   "likes":4
  },
  {
   "id":2,
   "title":"CSS Master course 후기",
   "category":"html_css",
   "writer":"utillyong",
   "writerPhoto":null,
   "createdDate":"2021-05-30T08:17:00.000+00:00",
   "commentNum":0,
   "likes":0
  }

]
```