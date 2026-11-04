[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/back.svg)](https://github.com/BBD-AES/user)

# User Service 아키텍처

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/home.svg)](https://github.com/BBD-AES/user/wiki/Home) ![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/architecture-selected.svg) [![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/core.svg)](https://github.com/BBD-AES/user/wiki/Core-Implementation)

![구성 요소별 처리 흐름](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/flow.svg)

<br>

## 구성 요소와 책임

| 구성 | 역할 |
| --- | --- |
| SCIM 어댑터 | 인사 시스템의 사용자 요청 수신 |
| User DB | 사용자 상태와 역할의 원본 저장 |
| Snapshot API | 경량 프레임워크의 원본 조회 요청 처리 |
| Redis와 Outbox | 이전 Snapshot 삭제와 실패한 작업 재처리 |

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/back.svg)](https://github.com/BBD-AES/user)
