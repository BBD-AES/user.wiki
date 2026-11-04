[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/back.svg)](https://github.com/BBD-AES/user)

# User Service 핵심 구현

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/home.svg)](https://github.com/BBD-AES/user/wiki/Home) [![API 명세](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/api.svg)](https://github.com/BBD-AES/user/wiki/API) [![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/architecture.svg)](https://github.com/BBD-AES/user/wiki/Architecture) ![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/core-selected.svg)

<br>

![요청 처리 흐름](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/request-sequence.svg)

<br>

## SCIM 사용자 프로비저닝

인사 시스템은 Gateway의 `/user/scim/**` 경로로 요청합니다. User Service는 `/scim/v2/Users`에서 사용자 목록과 상세를 조회하고, POST로 계정을 생성하며, PATCH로 속성을 변경합니다. DELETE 요청은 계정 비활성화에 사용합니다.

<br><br>

## 커밋 이후 캐시 삭제

사용자 정보 변경과 Snapshot 삭제 작업을 같은 DB 트랜잭션에 기록합니다. 커밋 이후 Redis의 이전 Snapshot을 삭제합니다. 실패하거나 완료되지 않은 작업은 스케줄러가 가져가며, PostgreSQL의 `FOR UPDATE SKIP LOCKED`로 다른 스케줄러가 잡은 행을 건너뜁니다.

> [!NOTE]
> Redis 삭제 뒤 DB 완료 기록에 실패해도 동일 키의 삭제를 재실행할 수 있습니다. 삭제가 지연되는 동안에는 이전 Snapshot이 남을 수 있습니다.

<br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/back.svg)](https://github.com/BBD-AES/user)
