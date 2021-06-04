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
// http://localhost:8080/category/1

[
 {
  "id":8,
  "title":"코코아톡 17기 첼린지 후기",
  "category":"all",
  "writer":"dmdtkrlfdn",
  "writerPhoto":null,
  "createdDate":"2021-05-26T15:00:00.000+00:00",
  "commentNum":1,
  "likes":3
},
{
  "id":7,
  "title":"코코아톡 17기 챌린지 후기!",
  "category":"all",
  "writer":"jywoo9",
  "writerPhoto":null,
  "createdDate":"2021-05-26T15:00:00.000+00:00",
  "commentNum":1,
  "likes":3
},
{
  "id":6,
  "title":"나에게 어울리는 해리포터 주문 \uD83D\uDCAB (feat. 별이 빛나는 밤)",
  "category":"all",
  "writer":"jyoonsong",
  "writerPhoto":null,
  "createdDate":"2021-05-27T15:00:00.000+00:00",
  "commentNum":6,
  "likes":8
},
{
  "id":5,
  "title":"코코아톡 17기 챌린지 후기",
  "category":"all",
  "writer":"ckh2156",
  "writerPhoto":null,
  "createdDate":"2021-05-27T15:00:00.000+00:00",
  "commentNum":2,
  "likes":4
},
{
  "id":4,
  "title":"나만의 반려식물 찾기 테스트 \uD83C\uDF31",
  "category":"all",
  "writer":"313yang",
  "writerPhoto":null,
  "createdDate":"2021-05-28T15:00:00.000+00:00",
  "commentNum":3,
  "likes":5
},
{
  "id":3,
  "title":"플레이어 버그를 제보합니다.",
  "category":"all",
  "writer":"beliemun",
  "writerPhoto":null,
  "createdDate":"2021-05-28T15:00:00.000+00:00",
  "commentNum":1,
  "likes":2
},
{
  "id":2,
  "title":"CSS Master course 후기",
  "category":"all",
  "writer":"utillyong",
  "writerPhoto":null,
  "createdDate":"2021-05-30T08:17:00.000+00:00",
  "commentNum":0,
  "likes":0
},
{
  "id":1,
  "title":"코린이도 뚝딱! \uD83D\uDC7B 심리테스트 \uD83D\uDC7B 만들기! 상품은 호캉스?!",
  "category":"all",
  "writer":"lynn",
  "writerPhoto":null,
  "createdDate":"2021-03-27T15:00:00.000+00:00",
  "commentNum":10,
  "likes":16
}

]
```