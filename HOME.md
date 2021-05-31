# Nomadcoder Community API
### GET category
카테고리 목록 반환
```json
// http://localhost:8080/category

[
  {
    "id": 1,
    "name": "all",
    "postNum": 0
  },
  {
    "id": 2,
    "name": "to-do-list",
    "postNum": 0
  },
  {
    "id": 3,
    "name": "html_css",
    "postNum": 0
  },
  {
    "id": 4,
    "name": "javascript",
    "postNum": 0
  },
  {
    "id": 5,
    "name": "bla-bla",
    "postNum": 1
  },
  {
    "id": 6,
    "name": "python",
    "postNum": 0
  },
  {
    "id": 7,
    "name": "side_projects",
    "postNum": 0
  },
  {
    "id": 8,
    "name": "hello",
    "postNum": 0
  },
  {
    "id": 9,
    "name": "dev_resources",
    "postNum": 0
  },
  {
    "id": 10,
    "name": "jobs",
    "postNum": 0
  },
  {
    "id": 11,
    "name": "react",
    "postNum": 0
  },
  {
    "id": 12,
    "name": "uber_eats",
    "postNum": 0
  },
  {
    "id": 13,
    "name": "announcement",
    "postNum": 0
  },
  {
    "id": 14,
    "name": "instaclone",
    "postNum": 0
  },
  {
    "id": 15,
    "name": "type_test",
    "postNum": 0
  }
]
```
### GET post/:id 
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