
### Mockup API 도입 이유

**상황**  
Todo App 개발 프로젝트를 시작했다. 기획서만 주어졌다. API, DB 설계할 시간 없이 동시에 클라이언트(안드로이드), 백엔드 개발이 시작됐다. 

**문제**  
API, DB 설계안 없이 시작하다 보니 클라이언트 개발자는 단순 view, 디자인을 그릴 수 있었지만 비즈니스 로직을 구현할 수 없었다. API 서버가 없기 때문이다. 백엔드 입장에서 당장 API 서버를 제공해주고 싶었지만 API, DB 설계할 시간과 서버 구현할 시간도 필요했다.

**해결**  
이런 상황 속에서 Mockup API를 도입하기로 했다.
Mockup API Server 란 말 그대로 가짜(모형)의 API 서버이다. 클라이언트 요청에 실제 서버처럼 동작하기 보다는 미리 저장된 데이터를 단순하게 돌려주는 형태이다. 다시 말해 가짜 서버를 사용해 실제 서버와 통신하는 것처럼 만들 수 있다. 아무것도 없는 상황에서 Mockup API를 간단하게 만들며 API와 DB를 설계를 동시에 했다. 또한 만들어진 Mockup API를 클라이언트 팀에게 전달하여 의견을 공유할 수 있었다.  

**생각**  
- Mockup API는 비교적 간단하기 때문에 API 설계가 되어있고 API 서버가 아직 개발되지 않은 상황이라면 클라이언트 개발자가 스스로 만들어 사용할 수 있겠다는 생각이 든다.  
- 백엔드 입장에서 Mockup API와 API, DB 설계를 함께할 수 있다. 클라이언트 개발자가 마냥 기다리지 않도록 만들 수 있다.

---

### Mockup API 기술 선택

| 기술 | 장점 | 단점 |
| --- | --- | --- |
| **Postman - Mock Server** | - GUI로 설치 없이 간단한 사용  <br> - Postman 자체에서 Mock Server에 대한 URI 제공하여 서버 접속 가능 <br>- API 문서화 제공 | - 커스텀한 URI 설정이 어려움 (e.g. GET /api/todos/{id} 요청 시 {id}를 특정한 id로 지정해야함) |
| Node.js - JSON Server | - 프론트 엔드 개발자가 있다면 동일한 js 환경이기에 프론트 엔드가 수정하기 손쉬움 <br> - 커스텀한 URI, Json 응답이 쉬움 | - js 기초 지식이 있어야 함 <br> - 외부 uri 사용하려면 배포를 따로해야함 |
| Node.js - express | - express를 활용한 node 서버 | - 위 기술들보다 비교적 더 오래걸림 <br> - js 기초 지식이 있어야 함 <br> - 외부 uri 사용하려면 배포를 따로해야함 |


현재 상황에서 클라, 백엔드 팀 모두 js가 익숙하지 않고 손쉽게 사용하고 서버 URI를 제공해주는 postman을 사용하기로 결정했다.

### Postman을 활용한 Mockup API Server

[구현한 Mockup API 문서](https://documenter.getpostman.com/view/20358957/UVyuRuZa)

요청 서버 {{uri}} : https://f278a12c-c825-466b-aa01-65337bbdf28a.mock.pstmn.io

| 요청 | 기능 | 상태코드 |
| --- | --- | --- |
| `GET {{uri}}/api/todos` | 모든 Todo를 List 형태로 보낸다. | 200 |
| `GET {{uri}}/api/todos/{id}` | 해당 id의 Todo 보낸다. | 200 |
| `POST {{uri}}/api/todos` | 새로운 Todo를 생성한다. | 201 |
| `DLELTE {{uri}}/api/todos/{id}` | 해당 id의 Todo를 삭제한다. | 204 |
| `PATCH {{uri}}/api/todos/{id}` | 해당 id의 Todo를 업데이트한다. | 200 |
|  |  |  |
| `GET {{uri}}/api/histories` | 모든 히스토리를 보내준다. | 200 |

---
