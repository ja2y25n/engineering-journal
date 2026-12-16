# SQL은 정상적으로 실행되는데 왜 업무 데이터가 정상적으로 저장되지 않을까?

Tracing Data Integrity Issues Across Application Layers

| Category | Information |
|---|---|
| Area | Troubleshooting |
| Stack | Java, Spring, MyBatis, PostgreSQL |
| Status | Resolved Cases & Retrospective |

## Summary

업무시스템의 오픈 이후 안정화 및 운영 과정에서
데이터 저장, 참조 관계 및 업무 상태 처리와
관련된 장애를 분석하고 해결했다.

개별 SQL의 실행 여부보다
데이터가 각 계층에서 어떻게 전달되고
업무 결과로 연결되는지에 집중했다.

## 1. Case 01 — PK Propagation

### Problem

INSERT 실행 로그가 확인되었지만
실제 업무 데이터가 정상적으로
반영되지 않는 문제가 발생했다.

### Investigation

저장 SQL과 Service 계층의
파라미터 전달 흐름을 검토했다.

채번 과정에서 생성된 PK가
실제 저장에 사용되는 파라미터로
정상적으로 전달되지 않는 부분을 확인했다.

### Resolution

Service에서 확보한 식별자를
저장 파라미터에 명시적으로 연결하도록
데이터 전달 구조를 수정했다.

연관 테이블을 연속으로 저장하는 별도 업무에서도
생성된 식별자를 공유하는 구조를 적용했다.

```mermaid
flowchart LR
    A[Generated PK] --> B[Service]
    B --> C[Main Record]
    B --> D[Related Record]
```

조치 이후 데이터의 정상 반영을 확인했다.

당시 상세 트랜잭션 로그가 남아 있지 않아
미반영 과정의 정확한 롤백 경로까지
확정하지는 않는다.

## 2. Case 02 — Business State Transition

### Problem

상위 업무가 특정 상태로 변경되었지만
함께 변경되어야 하는 연관 데이터의
상태가 반영되지 않는 문제가 발생했다.

### Investigation

개별 UPDATE문의 실행 여부가 아니라
업무 절차에 따른 데이터 간 종속 관계와
변경 대상의 범위를 확인했다.

### Resolution

Service 계층에서 연관 대상의 존재 여부를
확인하고, 업무상 함께 처리되어야 하는
데이터만 갱신하도록 수정했다.

조치 이후 연관 업무의 상태 처리가
정상화되었다.

데이터베이스의 FK 관계가 유효하더라도
업무적으로 필요한 상태 전이는
별도의 규칙으로 관리해야 한다.

## 3. Case 03 — Identifier Concurrency

### Problem

연속적인 식별값을 사용하는 업무에서
애플리케이션의 증가 연산 방식으로 인해
식별자 중복 위험이 존재했다.

### Resolution

애플리케이션에서 증가값을 결정하는 방식 대신
DB Sequence를 이용하도록 채번 구조를 개선했다.

동시 요청이 동일한 현재 값을 기준으로
다음 번호를 계산하는 구조를 제거하고,
DB가 채번을 담당하도록 변경했다.

Sequence의 사용은 식별자 생성의 동시성 문제를
완화하지만 PK·UNIQUE 제약조건과
별도의 식별자 관리도 필요하다.

## 4. Troubleshooting Approach

운영 장애를 처리할 때는
문제가 발생한 위치와 원인이 존재하는 위치를
동일하게 가정하지 않았다.

다음 영역을 구분하여 검토했다.

| Layer | Investigation |
|---|---|
| UI | 데이터셋과 요청·응답 매핑 |
| Service | 파라미터 전달 및 업무 규칙 |
| Mapper | SQL 실행 및 데이터 바인딩 |
| Database | 저장값, 식별자, 참조 관계 |
| Transaction | 커밋 및 롤백 조건 |

장애 조치 이후에는 실제 업무 결과를 확인하고
문제와 조치 내용을 기술 기록으로 정리했다.

## 5. Retrospective

당시 해결하지 못한 사례 중에는
이미 완료된 업무를 이전 상태로 되돌리는
업무적 원복 기능이 있었다.

이는 미커밋 데이터의 변경을 취소하는
DB 트랜잭션 롤백과는 다른 문제다.

이미 완료된 업무의 영향을 검토하고,
관련 데이터와 업무 상태를 다시 변경하는
별도의 처리 규칙이 필요했다.

해결되지 않은 장애는 원인과 개선 방향을
구분하여 기록했다.

운영 장애 대응을 통해 데이터 정합성은
DB 제약조건뿐 아니라 실제 업무 규칙과
함께 관리해야 한다는 점을 배웠다.

---

System-specific details are omitted.
