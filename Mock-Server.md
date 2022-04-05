[Mock API Server](https://en.wikipedia.org/wiki/MockServer) 란 말 그대로 가짜 써버


mock server url : https://f278a12c-c825-466b-aa01-65337bbdf28a.mock.pstmn.io

https://documenter.getpostman.com/view/20358957/UVyuRuZa

---

| 요청 | 기능 | 응답 | 상태코드 |
| --- | --- | --- | --- |
| GET /api/todos | 모든 투두 리스트를 보내준다. | 투두 list | 200 |
| GET /api/todos/{id} | 해당 id의 투두 리스트를 보내준다. | 투두 | 200 |
| POST /api/todos | 새로운 투두리스트를 생성한다. | 생성된 투두 | 201 |
| DLELTE /api/todos/{id} | 해당 id의 투두 리스트 삭제한다. |  | 204 |
| PATCH /api/todos/{id} | 해당 id의 투두 리스트를 업데이트한다. |  | 200 |
|  |  |  |  |
| GET /api/histories | 모든 히스토리를 보내준다. | 히스토리 list | 200 |
|  |  |  |  |