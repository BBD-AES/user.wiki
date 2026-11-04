[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/back.svg)](https://github.com/BBD-AES/user)

# API 명세

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/home.svg)](https://github.com/BBD-AES/user/wiki/Home) ![API 명세](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/api-selected.svg) [![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/architecture.svg)](https://github.com/BBD-AES/user/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/core.svg)](https://github.com/BBD-AES/user/wiki/Core-Implementation)

<br>

## SCIM 프로비저닝

아래 경로는 User Service 컨트롤러 기준입니다. Gateway에서는 앞에 `/user`를 붙여 호출합니다. SCIM 호출에는 허용된 클라이언트의 Bearer JWT가 필요합니다.

| 메서드와 경로 | 동작 |
| --- | --- |
| `GET /scim/v2/Users` | 사용자 목록 조회 |
| `GET /scim/v2/Users/{userId}` | 사용자 상세 조회 |
| `POST /scim/v2/Users` | 사용자 생성 |
| `PUT /scim/v2/Users/{userId}` | 사용자 정보 교체 |
| `PATCH /scim/v2/Users/{userId}` | 사용자 속성 변경 |
| `DELETE /scim/v2/Users/{userId}` | 사용자 비활성화 |
| `GET /scim/v2/Groups` | 그룹 목록 조회 |
| `GET /scim/v2/ServiceProviderConfig` | SCIM 기능 정보 조회 |
| `GET /scim/v2/ResourceTypes` | 리소스 유형 조회 |
| `GET /scim/v2/Schemas` | 스키마 조회 |

## 사용자 API

| 메서드와 경로 | 동작 |
| --- | --- |
| `GET /api/v1/users` | 관리자 사용자 목록 조회 |
| `GET /api/v1/users/{userId}` | 사용자 상세 조회 |
| `GET /api/v1/users/me` | 내 사용자 정보 조회 |
| `PATCH /api/v1/users/{userId}/status` | 관리자 사용자 상태 변경 |
| `GET /api/v1/users/internal/snapshot?keycloakSub={sub}` | 인가에 사용할 UserSnapshot 조회 |
| `GET /health` | 서비스 상태 확인 |

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/back.svg)](https://github.com/BBD-AES/user)
