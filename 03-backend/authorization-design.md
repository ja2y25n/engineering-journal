# 권한 검증은 왜 단순한 문자열 비교의 문제가 아닌가?

Designing a Reliable Authorization Architecture

| Category | Information |
|---|---|
| Area | Backend Architecture |
| Stack | Java, Spring MVC, MyBatis |
| Status | Authorization Refactoring |

## Summary

레거시 시스템 전환 과정에서
문자열 기반 권한 판정과 반복적인
권한 조회 구조를 분석했다.

권한의 표현 방식, 데이터 조회 및
업무별 판정 책임을 분리하여
일관된 권한 처리 구조로 개선했다.

## 1. Permission Representation

기존 시스템에서는 권한 정보를
문자열 형태로 관리하고 있었다.

권한의 포함 여부를 판단하는 과정이
문자열 표현 및 비교 방식에 의존한다는 점에서
구조적인 개선 필요성을 확인했다.

권한은 일반적으로 순서보다
특정 요소의 보유 여부가 중요하다.

따라서 권한 정보를 Set<String>으로 구성하고
개별 권한 요소를 정확하게 비교하도록
판정 구조를 개선했다.

```java
Set<String> permissions = Set.of(
    "DOCUMENT_READ",
    "DOCUMENT_EDIT"
);

permissions.contains("DOCUMENT_EDIT");   // true
permissions.contains("DOCUMENT_DELETE"); // false
```

위 코드는 실제 업무 권한과 무관한 예시다.

자료구조의 변경 목적은 단순한 성능 개선보다
권한 데이터의 의미를 판정 방식에
직접 반영하는 데 있었다.

## 2. Permission Loading

기존 권한 조회 구조에서는
사용자가 소속된 그룹별로
권한 데이터를 반복 조회하고 있었다.

이를 그룹 목록에 대한 일괄 조회 방식으로
변경하고, 조회된 권한을 집합으로 구성했다.

```mermaid
flowchart LR
    A[User Groups] --> B[Batch Permission Query]
    B --> C[Permission Set]
    C --> D[Policy Evaluation]
```

조회 구조를 개선하면서
활성 그룹에 대한 처리 조건도 검토했다.

기존 권한 정책의 의미를 유지하면서
반복적인 DB 접근을 줄이는 것이 목적이었다.

실제 응답시간 개선율은 측정하지 않았다.

## 3. Separation of Concerns

업무별로 달랐던 권한 판정 방식을
공통 규칙으로 표현하도록 정리했다.

각 계층의 책임은 다음과 같이 구분했다.

| Layer | Responsibility |
|---|---|
| Service | 업무 실행에 필요한 권한 검증 |
| Controller | 요청 처리 및 화면용 판정 결과 전달 |
| JSP | 전달된 결과에 따른 화면 표시 |
| Common Policy | 일관된 권한 판정 기준 |

화면에 버튼을 표시하지 않는 것과
서버에서 실제 업무 실행을 제한하는 것은
서로 다른 책임으로 구분했다.

공통화 과정에서도 업무별 접근 범위와
리소스에 따른 추가 검증 조건은
별도의 업무 규칙으로 유지해야 한다.

## 4. Result & Limitations

전환 개발 과정에서 다음 구조를 적용했다.

- Set 기반 권한 포함 여부 판정
- 그룹별 권한 조회의 일괄 처리
- 공통 권한 판정 규칙
- Service와 화면 계층의 역할 분리

추가적인 접근통제 조건에 대해서는
반복 구현을 줄이기 위한 공통화 설계를 진행했다.

해당 설계는 전체 보안 기능의 구현 완료나
운영환경의 보안 검증 완료를 의미하지 않는다.

## 5. Retrospective

공통화의 대상은 모든 업무 규칙이 아니라
반복되는 판단 방식이다.

권한 데이터의 표현과 판정 정책,
실제 접근통제의 책임을 구분하면
업무별 차이를 유지하면서도
일관된 권한 처리 구조를 만들 수 있다.

---

Permission examples are synthetic.
