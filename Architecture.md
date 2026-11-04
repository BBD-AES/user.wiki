[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/back.svg)](https://github.com/BBD-AES/user)

# User Service 아키텍처

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/home.svg)](https://github.com/BBD-AES/user/wiki/Home) [![API 명세](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/api.svg)](https://github.com/BBD-AES/user/wiki/API) ![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/architecture-selected.svg) [![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/core.svg)](https://github.com/BBD-AES/user/wiki/Core-Implementation)

<br>

인사 시스템의 계정 변경을 SCIM으로 받아 ERP 사용자 상태와 역할을 관리합니다.

<br>

![User Service의 세 가지 처리 경로](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/request-sequence.svg)

인사 시스템의 SCIM 요청으로 사용자 정보를 변경하고, 캐시 삭제 이후에는 다음 인가 요청이 DB 원본을 다시 읽습니다.

<br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/back.svg)](https://github.com/BBD-AES/user)
