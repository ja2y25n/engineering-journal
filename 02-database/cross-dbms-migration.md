# DBMS 전환은 왜 단순한 SQL 변환이 아닌가?

Beyond SQL Syntax: Cross-DBMS Migration

| Category | Information |
|---|---|
| Area | Database Engineering |
| Stack | CUBRID, PostgreSQL, Java, MyBatis |
| Status | Schema Migration & Sample Data Validation |

## Summary

레거시 시스템 전환 과정에서
CUBRID 기반 데이터베이스를
PostgreSQL 구조로 전환하고,
표본 데이터를 이용한 호환성 검증을 진행했다.

SQL 문법뿐 아니라 데이터의 표현 방식,
식별자 생성 및 애플리케이션 동작에 미치는
영향을 함께 검토했다.

## 1. Database Architecture

기존 시스템은 복수의 DB 계정을 사용하고
여러 데이터 접근 경로를 가지고 있었다.

신규 시스템에서는 테이블명 충돌 여부와
데이터 참조 관계를 검토한 뒤,
단일 DB 및 스키마로 통합하는 구조를 구성했다.

DataSource와 트랜잭션 관리 구조를
단순화할 수 있었지만,
실제 업무의 원자성은 Service 계층의
트랜잭션 경계에 따라 별도로 검증해야 한다.

## 2. Schema Compatibility

DDL 전환 과정에서 주요하게 검토한 항목은
다음과 같다.

| Area | Migration Consideration |
|---|---|
| Data Types | 자료형 및 표현 범위의 차이 |
| Identifier Generation | AUTO_INCREMENT와 IDENTITY |
| Constraint Naming | 제약조건 및 관련 인덱스 이름 |
| SQL Functions | DBMS별 함수와 문법 차이 |
| Execution Order | 스키마 생성 및 데이터 적재 순서 |

DDL 실행 구조를 단계별로 분리하고,
로컬 PostgreSQL 환경에서 스키마를 구성했다.

## 3. Data Semantics — CHAR Padding

표본 데이터를 이용한 테스트 과정에서
DB에는 정상적으로 저장된 값이
Java의 문자열 비교에서 일치하지 않아
업무 화면에 반영되지 않는 문제를 확인했다.

고정 길이 CHAR 자료형의 후행 공백이
문자열 비교에 영향을 주는 사례였다.

다음은 비교 원리를 보여주는 예시다.

```java
"Y".equals("Y");     // true
"Y".equals("Y   ");  // false
```

SQL 실행이나 데이터 존재 여부만으로는
발견하기 어려운 문제였다.

실제 데이터의 표현 방식과
애플리케이션의 비교 조건을 확인하고,
문자열 정규화 및 자료형 호환성에 대한
처리 기준을 검토했다.

자료형 변경과 후행 공백 처리는
대상 컬럼의 업무적 의미에 맞게
판단해야 한다.

## 4. Identifier Generation

기존 데이터의 PK를 유지하면서
신규 데이터베이스에 적재하는 경우,
이후 자동 채번에 사용되는 Sequence의
상태도 함께 확인해야 한다.

명시적인 식별자 적재만으로
Sequence가 항상 자동 동기화되는 것은 아니다.

이관 후 신규 INSERT에서
기존 PK와 충돌할 가능성을 검토하고,
Sequence 재설정 시점과 확인 절차를
이관 체크리스트에 반영했다.

이는 실제 운영에서 발생한 PK 충돌 사고가
아니라 사전에 식별한 이관 위험이다.

## 5. Verification & Retrospective

확인된 작업 범위:

- 로컬 PostgreSQL 스키마 구성
- 기존 SQL 및 자료형 호환성 검토
- 표본 데이터 적재 및 애플리케이션 동작 확인
- CHAR 후행 공백에 따른 비교 문제 식별
- 본 이관 시 식별자 충돌 위험에 대한 점검 기준 정리

이후 프로젝트의 대상 DBMS 변경이 결정되면서
추가적인 SQL 및 데이터 호환성 검토가
필요한 상태가 되었다.

전체 운영 데이터 이관과 후속 DBMS 전환의
완료를 의미하지 않는다.

DBMS 전환의 검증 기준은
SQL이 정상적으로 실행되는가에 그치지 않는다.

기존 데이터의 의미와 업무 처리 결과가
신규 환경에서도 유지되는지 확인해야 한다.

## Related Article

[SQL은 정상적으로 실행되는데 왜 업무 데이터가 정상적으로 저장되지 않을까?](../04-troubleshooting/data-integrity-troubleshooting.md)

---

Examples are independently constructed.
