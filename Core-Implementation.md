[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/back.svg)](https://github.com/BBD-AES/user)

# 사용자 변경과 권한 반영

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/home.svg)](https://github.com/BBD-AES/user/wiki/Home) [![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/architecture.svg)](https://github.com/BBD-AES/user/wiki/Architecture) ![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/core-selected.svg)

인사 정보가 바뀌어도 Redis에 이전 Snapshot이 남아 있으면 업무 서비스가 과거 역할로 접근을 판단할 수 있습니다.

**구현 사례 바로가기**

[![첫 번째 구현 사례](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/case-1.svg)](#캐시-삭제와-실패-복구) [![두 번째 구현 사례](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/case-2.svg)](#실패-복구)

<br><br>

![핵심 구현 처리 흐름](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/flow.svg)

<br>

## 캐시 삭제와 실패 복구

사용자 변경과 삭제 작업을 같은 DB 트랜잭션에 기록합니다. 커밋 직후 Snapshot을 삭제하고, 작업이 남으면 스케줄러가 다시 처리합니다. 여러 스케줄러가 동시에 실행될 때 PostgreSQL의 `FOR UPDATE SKIP LOCKED`로 다른 트랜잭션이 잡은 작업 행을 건너뜁니다.

## 실패 복구

Redis 삭제가 성공한 뒤 DB에 완료 상태를 저장하지 못하면 작업이 다시 실행될 수 있습니다. 동일 키에 대한 삭제를 반복해도 오류로 취급하지 않으므로 완료 상태를 다시 기록할 수 있습니다.

<br>

> [!NOTE]
> **운영 조건**
>
> 삭제가 성공하면 다음 조회는 원본 정보를 읽어 Snapshot을 채웁니다. 삭제가 지연되는 동안에는 이전 Snapshot이 남아 있을 수 있습니다.

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/user/assets/back.svg)](https://github.com/BBD-AES/user)
