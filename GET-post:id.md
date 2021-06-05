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
| createdDate | String | 생성된 지 얼마나 되었는지에 대한 정보            |
| commentNum  |         Int          | 댓글 수             |
|   writer    |        String        | 글쓴이              |
| writerPhoto |        String        | 글쓴이의 프로필사진 |
|    likes    |         Long         | 좋아요 수           |


### Response Example
```json
// http://localhost:8080/post/1

{
  "id": 1,
  "title": "코린이도 뚝딱! 👻 심리테스트 👻 만들기! 상품은 호캉스?!",
  "content": "작지만 하나라도 결과물을 직접 만들어보는건 어때요?\n    
주말에 심리 테스트. 뚝딱. 만들어보기! 어떠신지?\n\n    
다들 한번씩은 눌러본. 000 심리/성향 테스트. (예를 들면. 이런거 )\n    
만들기 엄청 쉬운거 알죠? HTML. CSS 만 알면 누구나 할 수 있슴!\n    
사실 개발 몰라도 No Code 로도 만들 수 있음...읍읍.... (개발 없이 만든 심리 테스트 예시 )\n\n    
지금이 기회에요!\n    
창의력 뿜뿜! 하여 심리 테스트도 만들어보고.\n    
혹시 알아요? 바이럴 홍보 뿜뿜 퍼트려 봅시다.\n\n    
상품은?\n    
노마드가 시원하게~~ << ⭐️ 호캉스 1박 2일⭐️ >> 보내드립니다!",
  "category": "type_test",
  "categoryId": 15,
  "createdDate": "2 weeks ago",
  "commentNum": 10,
  "writer": "lynn",
  "writerPhoto": "https://d1telmomo28umc.cloudfront.net/media/public/avatars/lynn-1608029862.jpg",
  "likes": 16
}

```