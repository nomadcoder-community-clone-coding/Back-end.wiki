# Nomadcoder Community API
### GET category [#](https://github.com/nomadcoder-community-clone-coding/backEnd/wiki/GET-category)
카테고리 목록 반환

### GET post/:id [#](https://github.com/nomadcoder-community-clone-coding/backEnd/wiki/GET-post:id)
한 게시물의 상세 정보를 반환
```json
// http://localhost:8080/post/1

{
  "id": 1,
  "title": "dsf",
  "content": "sdflsadkfjwefnvkwef",
  "category": "bla-bla",
  "writerPhoto": null,
  "createdDate": "2011-08-21T05:11:09.000+00:00",
  "writer": "sdfsdf",
  "commentNum": 34,
  "categoryId": 5,
  "likes": 12
}
```
### GET category/:id 
카테고리 선택 시 글의 리스트를 반환
```json
// http://localhost:8080/category/5

[
  {
    "id": 1,
    "title": "dsf",
    "category": "bla-bla",
    "writerPhoto": null,
    "createdDate": "2011-08-21T05:11:09.000+00:00",
    "writer": "sdfsdf",
    "commentNum": 34,
    "likes": 12
  },
  {
    "id": 2,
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