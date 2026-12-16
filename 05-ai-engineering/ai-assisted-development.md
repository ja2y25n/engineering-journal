# AI와 함께 개발할 때 개발자는 무엇을 통제해야 하는가?

Beyond Code Generation: AI-assisted Software Engineering

> AI를 활용한 개발에서 중요한 것은
> 얼마나 많은 코드를 생성할 수 있는가보다,
> 생성된 결과를 얼마나 신뢰하고
> 검증할 수 있는가에 있다.

| Metadata | Description |
|---|---|
| Category | AI Engineering |
| Type | Engineering Case Study |
| Published | 2026-12-16 |
| Status | Applied Practices & Technical Retrospective |
| Keywords | Context Engineering, Human-in-the-Loop, Verification, Automation |

## 1. Context

기존 레거시 업무시스템을 Java/Spring 기반으로
전환하는 과정에서 AI를 개발 보조 수단으로
활용했다.

해당 프로젝트에서는 기존 시스템 분석,
요구사항 도출, 신규 아키텍처 설계,
업무 기능 구현 및 검증을 함께 수행해야 했다.

AI는 복잡한 레거시 소스를 분석하고,
반복적인 코드 작성을 지원하며,
발생한 오류의 원인을 검토하는 데
활용할 수 있는 도구였다.

그러나 프로젝트의 복잡성이 증가하면서
개별적인 질문과 답변만으로는
일관된 개발 결과를 얻기 어려웠다.

기존 프로젝트의 구조와 업무 규칙을
충분히 반영하지 못한 코드가 생성되거나,
이미 해결했던 문제가 다른 업무 기능을
개발하는 과정에서 반복될 수 있었다.

이러한 경험을 통해 AI를 단순한 코드 생성
도구로 사용하는 것과 개발 프로세스의
일부로 관리하는 것은 서로 다른 문제라는
점을 이해하게 되었다.

## 2. Problem Definition

일반적인 코드 생성 요청은 다음과 같은
형태를 가진다.

- 특정 기능을 구현한다.
- 발생한 오류를 분석한다.
- 기존 코드를 개선한다.
- SQL을 다른 DBMS에 맞게 변환한다.

그러나 실제 업무시스템에서는
이러한 요청만으로 충분하지 않다.

동일한 기능이라도 프로젝트마다
다음과 같은 조건이 다르기 때문이다.

- 프레임워크 및 실행환경
- 기존 애플리케이션의 아키텍처
- 데이터베이스 구조
- 업무별 처리 규칙
- 권한 및 접근통제 정책
- 공통 컴포넌트
- 외부 시스템과의 의존 관계

AI가 기술적으로 타당한 코드를 생성하더라도
해당 코드가 현재 프로젝트에 적합하다는
보장은 없다.

따라서 AI 협업 개발의 문제를
다음과 같이 정의했다.

1. AI가 어떤 정보를 근거로 판단하는가?
2. 프로젝트의 제약조건을 어떻게 유지하는가?
3. 생성된 결과를 어떻게 검증하는가?
4. 동일한 오류의 반복을 어떻게 줄이는가?
5. 최종 변경에 대한 결정권은 누구에게 있는가?

## 3. From Prompting to Context Engineering

### 3.1. Prompt and Context

프롬프트는 AI에게 수행할 작업을
전달하는 요청이다.

반면 컨텍스트는 해당 작업을
올바르게 수행하기 위해 필요한
배경, 근거, 제약 및 판단 기준이다.

예를 들어 단순히 목록 화면을
개발해 달라고 요청하는 것과,
기존 업무 흐름 및 공통 개발 규칙을
기준으로 목록 화면을 구현하도록
요청하는 것은 서로 다른 접근이다.

| Area | Prompt-oriented | Context-oriented |
|---|---|---|
| Objective | 개별 작업 수행 | 프로젝트 기준에 맞는 작업 수행 |
| Reference | 현재 질문 중심 | 관련 소스 및 명세 |
| Constraint | 요청에 포함된 조건 | 지속적으로 관리되는 개발 규칙 |
| Validation | 생성 결과 확인 | 실제 시스템과의 일치 여부 확인 |

이 비교는 두 개념을 절대적으로
구분하기 위한 정의라기보다,
실무에서 경험한 AI 활용 방식의
차이를 설명하기 위한 것이다.

### 3.2. Context Sources

레거시 시스템 전환 과정에서는
다음과 같은 정보를 AI 협업 개발의
근거로 활용했다.

| Context | Purpose |
|---|---|
| Legacy Source | 기존 업무 동작 및 처리 규칙 |
| Functional Analysis | 전환 대상 기능과 업무 범위 |
| Database DDL | 실제 테이블, 컬럼 및 자료형 |
| Existing Implementation | 신규 시스템의 정상 구현 패턴 |
| Common Components | 반복 사용되는 공통 기능 |
| Development Rules | 프로젝트별 개발 제약과 표준 |
| Known Issues | 기존 오류 및 검증 필요사항 |

```mermaid
flowchart TD
    A[Development Request] --> G[AI-assisted Development]
    B[Legacy Behavior] --> G
    C[Database Specification] --> G
    D[Existing Implementation] --> G
    E[Development Rules] --> G
    F[Known Issues] --> G
    G --> H[Implementation Proposal]
    H --> I[Developer Review]
    I --> J[Verification]
```

AI에게 제공하는 정보의 양을
무조건 증가시키는 것이 목적은 아니다.

현재 작업의 판단에 필요한 정보를
선별하고, 확인 가능한 근거에 따라
결과를 생성하도록 하는 것이 중요하다.

### 3.3. Context Quality

잘못된 정보나 오래된 개발 기준을
컨텍스트로 제공하면 AI는 해당 정보를
근거로 부적합한 결과를 생성할 수 있다.

따라서 컨텍스트를 관리할 때는
다음 사항을 고려해야 한다.

- 정보의 출처가 명확한가?
- 현재 프로젝트 버전과 일치하는가?
- 실제 구현된 기능과 설계안을 구분했는가?
- 서로 충돌하는 개발 규칙은 없는가?
- 확인되지 않은 가정이 포함되어 있는가?

컨텍스트는 단순히 축적하는 것이 아니라
지속적으로 검토하고 현행화해야 하는
개발 자산에 가깝다.

## 4. Project-specific Development Rules

### 4.1. 기존 정상 구현을 우선 확인한다.

레거시 전환 개발에서는 새로운 기능을
구현할 때마다 독립적인 구조를 생성하기보다
기존 프로젝트의 정상 구현 패턴을
우선 확인하도록 개발 기준을 정리했다.

확인 대상은 다음과 같다.

- Controller 및 URL 매핑 방식
- Service와 Mapper의 책임 구분
- 공통 검색 및 페이징 처리
- 사용자 권한 판정 구조
- 파일 처리 및 트랜잭션 방식
- JSP와 서버 간 데이터 전달 구조

기존에 정상적으로 동작하는 구현은
현재 프로젝트에 적합한 개발 패턴을
이해하는 데 중요한 참고 자료가 된다.

다만 기존 구현 역시 결함을 포함할 수 있으므로
무조건 복제하기보다 적용 적합성을 검토해야 한다.

### 4.2. 실제 데이터 구조를 근거로 구현한다.

SQL과 데이터 모델을 생성하기 전에
실제 DDL 및 데이터 구조를 확인하도록 했다.

개발 과정에서 다음과 같은 기술적 문제가
검토 대상이 되었다.

- 실제 컬럼명과 생성된 SQL의 불일치
- SQL 별칭과 Java 결과 매핑의 차이
- 문자형과 숫자형 데이터의 처리 차이
- 업무 식별자와 로그인 식별자의 의미 차이
- DBMS에 따른 자료형 및 함수의 차이

예를 들어 사용자와 관련된 식별자가
여러 종류 존재하는 경우,
이름이 유사하다는 이유만으로
동일한 의미의 값이라고 판단해서는 안 된다.

실제 스키마와 업무 로직을 근거로
각 식별자의 역할을 확인해야 한다.

### 4.3. 무근거 구현을 제한한다.

기존 소스나 업무 명세에서
확인할 수 없는 요소를 임의로 생성하면
이후 개발 과정에서 추가적인 오류와
재작업이 발생할 수 있다.

따라서 다음과 같은 상황에서는
구현을 확정하기보다 확인이 필요한
사항으로 분리하도록 했다.

- 존재 여부가 불명확한 테이블 및 컬럼
- 정의되지 않은 업무 규칙
- 확인되지 않은 외부 시스템 인터페이스
- 실제 환경에서만 확인 가능한 연계 설정
- 접근권한 및 데이터 변경 조건

모든 질문에 즉시 구현 결과를
제공하는 것보다, 확인되지 않은 사실을
명확하게 표시하는 것이 중요하다.

### 4.4. Generalized Development Contract

다음은 기존 AI 공동개발 지침의
핵심 관점을 일반화한 예시다.

실제 업무 프로젝트의 지침 원문은 아니다.

```yaml
development_contract:
  evidence:
    - inspect_existing_implementation
    - verify_database_schema
    - identify_business_rules

  implementation:
    - preserve_confirmed_business_behavior
    - reuse_appropriate_common_components
    - follow_project_architecture
    - avoid_unsupported_assumptions

  verification:
    - separate_static_and_runtime_checks
    - validate_data_mapping
    - verify_business_results
    - report_unverified_items

  change_management:
    - identify_affected_components
    - review_proposed_changes
    - require_approval_for_automated_application
```

이 예시는 개발 지침을 구조화하는
방식을 설명하기 위한 것이다.

실제 프로젝트에서 YAML 기반의
규칙 실행 엔진을 사용했다는 의미는 아니다.

## 5. Separating Analysis, Implementation and Verification

### 5.1. 하나의 작업으로 모든 결과를 확정하는 문제

AI를 활용한 개발에서는 분석,
설계, 코드 생성 및 검증이
하나의 응답으로 처리될 수 있다.

그러나 이러한 과정이 명확하게
구분되지 않으면 어떤 근거를 바탕으로
코드가 생성되었는지 확인하기 어렵다.

또한 구현 결과가 생성되었다는 사실과
검증이 완료되었다는 사실이
혼동될 수 있다.

기존 공동개발 지침에서는
구현과 리뷰 및 VERIFY를 구분하여
관리하는 방식을 적용했다.

### 5.2. Structured Development Workflow

이러한 개발 방식을 일반화하면
다음과 같은 작업 흐름으로 정리할 수 있다.

```mermaid
flowchart TD
    A[ANALYZE] --> B[PLAN]
    B --> C[IMPLEMENT]
    C --> D[REVIEW]
    D --> E[VERIFY]
    E --> F{Requirements satisfied?}
    F -->|No| G[Identify cause]
    G --> A
    F -->|Yes| H[Accept changes]
    H --> I[Update engineering knowledge]
```

| Stage | Responsibility |
|---|---|
| ANALYZE | 기존 기능, 데이터 및 의존성 파악 |
| PLAN | 구현 방향과 변경 범위 정의 |
| IMPLEMENT | 확인된 기준에 따른 구현 |
| REVIEW | 변경 내용과 기존 규칙의 일치 여부 검토 |
| VERIFY | 실행 결과 및 업무 동작 검증 |

위 단계는 기존 개발 기준을
설명하기 위해 재구성한 개념적 모델이다.

모든 업무에서 위 단계가 자동으로
강제되거나 동일한 순서로 실행되었다는
의미는 아니다.

### 5.3. Independent Verification

코드를 생성한 AI가 해당 코드를
다시 검토하는 것은 도움이 될 수 있다.

그러나 AI의 검토 결과만으로
독립적인 검증이 완료되었다고
판단할 수는 없다.

검증에는 실제 프로젝트의 소스,
데이터베이스 구조, 실행환경 및
업무 결과와 같은 외부 근거가 필요하다.

구현 과정에서 사용한 가정이
리뷰 과정에서도 그대로 유지된다면,
동일한 오류를 발견하지 못할 가능성이 있다.

따라서 AI의 자체 평가와 실제 실행에
근거한 검증을 구분해야 한다.

## 6. Learning from AI-assisted Analysis Errors

### 6.1. 분석 기준의 문제

레거시 시스템의 개발 범위를 분석하는 과정에서
소스에 존재하는 특정 코드 패턴을 기준으로
업무 기능을 분류하는 방법을 검토했다.

그러나 해당 패턴이 모든 업무 기능에
일관되게 사용되지 않았기 때문에
일부 기능의 분석 범위가 실제보다
작게 산정되는 문제가 있었다.

문제는 분석 도구가 잘못된 연산을
수행했다는 것이 아니라,
분석에 사용한 기준 자체가
시스템 전체를 대표하지 못했다는 점이었다.

### 6.2. Changing the Evidence Model

이후 분석 기준을 실제 메뉴 구조와
소스 간의 참조 관계를 중심으로 변경했다.

```mermaid
flowchart TD
    A[Initial Analysis Criteria]
    A --> B[Automated Classification]
    B --> C[Compare with System Structure]
    C --> D{Coverage sufficient?}
    D -->|No| E[Revise Analysis Criteria]
    E --> F[Use Alternative Evidence]
    F --> B
    D -->|Yes| G[Review Analysis Result]
```

이 경험에서 중요한 것은
AI가 더 많은 파일을 처리하도록
요청하는 것이 아니었다.

분석 대상과 판단 기준이
올바르게 연결되어 있는지
검토하는 일이 더 중요했다.

### 6.3. Measurement is Not Understanding

AI나 자동화 스크립트가 생성한
정량적인 분석 결과는
유용한 참고 자료가 될 수 있다.

그러나 정량적인 결과가
시스템에 대한 충분한 이해를
의미하는 것은 아니다.

코드 개수나 분석 범위를 보고할 때에는
해당 수치가 어떤 기준으로 산출되었으며,
무엇을 의미하는지 설명할 수 있어야 한다.

자동 분석의 결과를 활용하더라도
분석 기준과 판단의 적합성은
개발자가 검토해야 한다.

## 7. Turning Repeated Errors into Engineering Knowledge

### 7.1. 반복 오류의 문제

여러 업무 기능을 순차적으로 개발하는 과정에서
유사한 유형의 오류가 반복될 수 있었다.

개별 오류를 해결하는 것만으로는
다음 개발 작업에서 동일한 문제가
발생하지 않는다고 보장할 수 없다.

따라서 확인된 오류 유형을
후속 작업의 개발 규칙이나
검증 항목으로 반영하는 방식을 적용했다.

### 7.2. Error-to-Rule Conversion

다음은 이러한 관리 방식을 설명하기 위해
일반화한 예시다.

| Error Pattern | Development Rule | Verification |
|---|---|---|
| SQL 컬럼 불일치 | DDL 확인 후 SQL 작성 | 실제 스키마 대조 |
| 식별자 혼용 | 식별자의 업무적 의미 확인 | 입력 및 저장값 비교 |
| URL 매핑 불일치 | 기존 매핑 구조 참조 | 요청 경로 확인 |
| 공통 기능 중복 | 기존 컴포넌트 우선 검토 | 중복 및 의존성 확인 |
| 권한 처리 불일치 | 공통 권한 정책 참조 | 권한별 결과 검증 |
| 실행환경 차이 | 프로젝트 실행환경 명시 | 실제 빌드 및 실행 확인 |

위 표는 기존 개발 과정에서 다룬 문제 유형을
규칙과 검증 기준으로 재구성한 것이다.

각 항목이 자동화된 검사 코드로
모두 구현되어 있다는 의미는 아니다.

### 7.3. Continuous Knowledge Loop

```mermaid
flowchart LR
    A[Development Error]
    A --> B[Root Cause Analysis]
    B --> C[Generalize Pattern]
    C --> D[Update Development Rules]
    D --> E[Next Development Task]
    E --> F[Verification]
    F --> G[Refine Knowledge]
    G --> D
```

오류를 해결한 뒤 해당 내용을
개발 기준에 반영하면,
이후 작업에서 동일한 문제를
확인해야 하는 근거로 활용할 수 있다.

이러한 기록은 단순한 오류 해결 이력이 아니라
프로젝트의 기술적 지식으로 축적될 수 있다.

다만 개발 지침을 추가했다고 해서
AI가 해당 지침을 반드시 준수하거나
동일한 오류가 완전히 제거되는 것은 아니다.

규칙의 적용 여부는 별도의 검증이 필요하다.

## 8. Verification Engineering

### 8.1. Different Levels of Verification

AI를 활용한 개발 과정에서는
검증 수준을 명확하게 구분해야 한다.

예를 들어 XML 문법 검사에 성공했다고 해서
MyBatis의 실제 SQL이 정상적으로
실행된다는 보장은 없다.

애플리케이션이 정상적으로 빌드되었다고 해서
모든 업무 기능이 정상적으로
동작한다는 보장도 없다.

| Verification Level | Purpose |
|---|---|
| Static Analysis | 구조, 참조 관계 및 정적 위험 확인 |
| Build Verification | 컴파일 및 의존성 확인 |
| Unit Test | 개별 로직의 동작 확인 |
| Integration Test | 컴포넌트 및 데이터 접근 연계 확인 |
| Database Validation | 실제 저장값 및 데이터 관계 확인 |
| UI Regression Test | 사용자 관점의 기능 동작 확인 |
| Environment Validation | 실제 환경에서의 호환성 확인 |

```mermaid
flowchart TD
    A[Generated Code]
    A --> B[Static Analysis]
    B --> C[Build]
    C --> D[Unit and Integration Tests]
    D --> E[Data Validation]
    E --> F[Business Regression Tests]
    F --> G[Target Environment Validation]
```

이 다이어그램은 검증의 종류와
확장 범위를 설명하기 위한 개념도다.

실제 검증 순서는 프로젝트의 특성과
실행환경에 따라 달라질 수 있다.

### 8.2. HTTP Success Is Not Business Success

HTTP 200 응답은 요청에 대한
HTTP 수준의 성공을 의미하지만,
모든 업무 규칙이 충족되었다는
사실을 보장하지는 않는다.

예를 들어 목록 화면이 정상적으로
표시되더라도 다음과 같은 문제가
존재할 수 있다.

- 올바르지 않은 데이터가 조회됨
- 필요한 검색조건이 누락됨
- 사용자의 권한에 맞지 않는 결과가 표시됨
- 데이터의 상태가 업무 규칙과 일치하지 않음

따라서 기능 테스트는 응답코드뿐 아니라
업무적으로 기대하는 결과를
확인할 수 있어야 한다.

### 8.3. Verification Status

검증을 자동화할 때에는 성공과 실패만으로
모든 상태를 표현하기 어렵다.

기존 QA 자동화 과정에서 활용하거나
검토한 상태를 일반화하면 다음과 같다.

| Status | Meaning |
|---|---|
| PASS | 실행된 검사에서 기대 결과 충족 |
| FAIL | 실행된 검사에서 기대 결과 불충족 |
| BLOCKED | 환경 또는 의존성 문제로 실행 불가 |
| PENDING | 필요한 검증 기준 또는 데이터 준비 대기 |
| NEEDS_CONFIRMATION | 업무 기준 및 추가 확인 필요 |
| SKIP | 정의된 조건에 따라 검사 제외 |

PASS는 해당 검사에 정의된
검증 범위에서만 유효하다.

실행되지 않은 테스트를
성공한 테스트와 동일하게 취급하지 않아야 한다.

## 9. Human-in-the-Loop Development

### 9.1. AI Proposals and Developer Decisions

AI를 통해 오류의 원인을 분석하고
수정 방향을 제안받을 수 있다.

그러나 제안된 수정안이 실제로
프로젝트에 반영되어야 하는지는
별도의 판단이 필요하다.

특히 여러 기능이 연결된 업무시스템에서는
작은 변경도 다른 업무 영역에
영향을 미칠 수 있다.

따라서 오류 분석 및 수정안 제안과
실제 변경 반영을 구분하는 구조를
QA 자동화 도구에 포함했다.

### 9.2. Controlled Change Management

기존 QA Toolkit의 변경 관리 구조에는
다음과 같은 요소가 포함되어 있다.

- 수정안 생성
- 변경 전후 비교
- 사용자 승인
- 원본 파일 해시 검증
- 변경 전 백업
- 승인된 수정안 반영
- 변경 후 재검증

```mermaid
flowchart TD
    A[Test Failure]
    A --> B[Diagnosis]
    B --> C[AI or Rule-based Proposal]
    C --> D[Review Changes]
    D --> E{Human Approval}
    E -->|Rejected| F[Discard or Revise]
    E -->|Approved| G[Check File Hash]
    G --> H{Original unchanged?}
    H -->|No| I[Stop and Review]
    H -->|Yes| J[Create Backup]
    J --> K[Apply Changes]
    K --> L[Run Verification]
    L --> M[Generate Report]
```

이 구조의 목적은 AI의 결과를
자동으로 신뢰하는 것이 아니라
변경 과정을 검토할 수 있도록 하는 것이다.

원본 파일의 SHA-256 해시를 확인하면
수정안이 생성된 이후 원본 파일이
변경되었는지 검사할 수 있다.

다만 파일의 해시가 일치한다는 사실은
수정안 자체가 올바르거나 안전하다는
의미가 아니다.

해시 검증, 변경 내용 검토 및
기능 검증은 서로 다른 목적을 가진다.

### 9.3. Human Approval Is Not Final Verification

개발자가 수정안을 승인했다는 사실 역시
기능 검증 완료를 의미하지 않는다.

승인은 변경을 적용해도 된다는
의사결정이며, 실제 결과는
변경 이후의 검증을 통해 확인해야 한다.

Human-in-the-Loop 구조에서
개발자는 단순히 승인 버튼을 누르는
역할에 머물러서는 안 된다.

변경의 근거와 영향 범위,
검증 결과 및 남아 있는 위험을
이해할 필요가 있다.

## 10. Environment-aware Automation

### 10.1. Development Environment Constraints

업무환경의 제약으로 인해
모든 개발 및 검증 작업을
하나의 환경에서 수행하기 어려웠다.

일부 검증은 로컬 개발환경에서
수행할 수 있었지만,
실제 데이터 및 외부 시스템과 관련된
검증은 별도의 환경이 필요했다.

이를 고려하여 QA Toolkit에서는
검증의 성격에 따라 실행환경을
구분하는 구조를 구성했다.

```mermaid
flowchart TD
    A[Verification Plan]
    A --> B[Local Development Environment]
    A --> C[Restricted Test Environment]

    B --> D[Static Analysis]
    B --> E[Build and Browser Test]
    B --> F[Mock Validation]

    C --> G[Read-only Data Checks]
    C --> H[Offline Reporting]

    D --> I[Review Results]
    E --> I
    F --> I
    G --> I
    H --> I
```

위 다이어그램은 환경별 검증 책임을
일반화한 개념도다.

실제 네트워크 구조나 데이터 이동 경로를
표현한 것이 아니다.

### 10.2. Mock Validation vs Real Integration

외부 시스템의 실제 연결을 사용할 수 없는 경우
Mock을 통해 요청과 응답의 일부 동작을
검증할 수 있다.

다만 Mock 검증에 성공했다는 사실은
실제 외부 시스템과의 연계에
성공했다는 의미가 아니다.

다음과 같은 결과를 구분해야 한다.

- 가상의 요청 및 응답이 정상적으로 처리됨
- 실제 애플리케이션이 Mock과 정상적으로 연동됨
- 실제 외부 시스템과 정상적으로 연동됨
- 실제 업무 결과까지 정상적으로 확인됨

이러한 검증 범위의 차이를
보고서에서 명확하게 관리할 필요가 있다.

### 10.3. Security and Confidentiality

AI 개발 도구를 활용할 때에는
사용하는 데이터의 성격과
공개 가능 범위를 고려해야 한다.

특히 회사 소스코드, 운영 데이터,
개인정보 및 내부 설정은
승인되지 않은 환경으로 전달해서는 안 된다.

AI 활용 여부보다 먼저
해당 자료를 어떤 환경에서 처리할 수 있는지
확인해야 한다.

로컬 AI 모델을 사용하더라도
회사 보안정책 및 데이터 처리 규정을
준수해야 한다.

## 11. From Development Rules to Automation

기존 개발 과정에서는 프로젝트별
공동개발 지침을 통해 AI의 구현 기준과
검증 방향을 관리했다.

이후 반복적으로 수행되는 분석,
검증 및 변경 관리 작업을
지원하는 QA Toolkit을 구성했다.

기존 도구의 문제의식과 설계 경험은
독립적인 프로젝트인 MigrationGuard의
기초가 되었다.

```mermaid
flowchart LR
    A[AI-assisted Development]
    A --> B[Development Rules]
    B --> C[Verification Standards]
    C --> D[QA Toolkit]
    D --> E[Generalized Migration QA Workbench]
```

MigrationGuard는 마이그레이션 과정에서의
반복적인 검증, 데이터 정합성,
변경 관리 및 개발자의 통제권이라는
문제를 일반화하려는 프로젝트다.

기존 업무용 도구와 독립적인 MVP의
구현 범위는 서로 구분한다.

MigrationGuard의 상세 아키텍처와
검증 범위는 별도의 프로젝트 문서에서
다룰 예정이다.

## 12. Results & Verification Scope

기존 개발 과정 및 QA 도구에서
확인되는 작업과 검증 범위는 다음과 같다.

| Area | Scope |
|---|---|
| Development Guidelines | 프로젝트별 공동개발 기준 정리 |
| Static Analysis | 소스 구조 및 검증 후보 추출 |
| Test Planning | 기능 및 권한별 검증 기준 구성 |
| AI-assisted Diagnosis | 오류 분석 및 수정안 제안 기능 |
| Change Management | 승인, 해시 확인 및 백업 구조 |
| Mock Validation | 일부 합성 응답 계약 검증 |
| Offline Validation | 검사 정의 파싱 및 보고서 생성 검토 |
| Real Environment Tests | 환경에 따른 추가 검증 필요 |

도구에 특정 기능이 존재한다는 사실과
해당 기능이 실제 업무환경에서
충분히 검증되었다는 사실을 구분한다.

실제 업무 DB 정합성 검증,
전체 업무 빌드 및 브라우저 회귀 테스트,
실제 외부 시스템 연계 검증은
별도의 실행 및 확인이 필요한 영역이다.

또한 개발시간 절감률과 생산성 개선율은
별도로 측정하지 않았으므로
정량적인 성과로 제시하지 않는다.

## 13. Lessons Learned

### 13.1. Better Context Before More Code

AI를 활용할 때에는 더 많은 코드를
생성하도록 요청하기 전에
현재 작업의 근거와 제약조건이
충분히 정의되었는지 확인해야 한다.

올바른 컨텍스트의 구성은
구현 결과를 검토하는 기준이 된다.

### 13.2. A Rule Is Not a Guarantee

개발 지침에 규칙을 추가했다고 해서
생성된 코드가 해당 규칙을
반드시 준수하는 것은 아니다.

개발 규칙과 실제 검증 절차를
함께 관리해야 한다.

### 13.3. Automation Should Be Observable

자동화된 과정에서 무엇을 검사했고,
어떤 변경이 발생했으며,
무엇이 확인되지 않았는지
추적할 수 있어야 한다.

결과만 제공하는 자동화보다
판단의 근거와 검증 범위를 확인할 수 있는
구조가 유지보수에 유리하다.

### 13.4. Repeated Errors Are Opportunities
for Process Improvement

동일한 오류가 반복된다면
개별 코드를 수정하는 것뿐 아니라
개발 프로세스와 컨텍스트의 구성 방식도
검토할 필요가 있다.

확인된 오류를 후속 개발의 검증 기준으로
전환하는 것은 개발 지식을 축적하는
하나의 방법이다.

### 13.5. Automate Tasks, Not Accountability

AI는 분석, 구현 및 검증 과정의
일부 작업을 지원할 수 있다.

그러나 어떤 요구사항을 구현할 것인지,
변경을 허용할 것인지,
어떤 결과를 정상으로 판단할 것인지에 대한
책임까지 자동화할 수는 없다.

개발자는 시스템에 대한 이해와
최종적인 기술적 판단을 유지해야 한다.

## 14. Limitations & Next Steps

현재의 경험은 AI를 활용한 업무시스템 개발,
프로젝트별 개발 지침 관리 및
QA 자동화 도구 구성에 해당한다.

완전히 자율적으로 동작하는
AI 개발 에이전트 시스템을 구축하거나,
AI 모델을 학습한 경험을 의미하지 않는다.

향후에는 다음과 같은 영역을
추가적으로 검토할 수 있다.

- 개발 컨텍스트의 버전 관리
- 업무 도메인별 컨텍스트 분리
- 규칙과 자동화 검사 간의 연결
- 검증 가능한 테스트 결과의 구조화
- 변경 관리 및 승인 이력의 추적
- AI 활용 전후의 생산성 및 재작업 측정
- 독립적인 테스트 환경과 합성 데이터 구성

AI를 활용한 개발 방식의 효과를
평가하려면 단순히 생성된 코드의 양이 아니라
구현 정확성, 재작업 및 검증 비용 등을
함께 고려할 필요가 있다.

## Conclusion

AI를 활용한 개발은 단순히
코드를 빠르게 생성하는 과정이 아니다.

기존 시스템을 이해하고,
필요한 컨텍스트를 구성하며,
생성된 결과를 검토하고,
실제 업무 동작을 검증하는 과정이다.

AI를 더 효과적으로 활용하기 위해서는
AI가 수행할 작업의 범위뿐 아니라
개발자가 유지해야 하는 판단과 책임을
명확하게 정의해야 한다.

궁극적으로 AI 협업 개발의 방향은
개발자의 판단을 제거하는 것이 아니라,
반복적인 작업의 부담을 줄이고
더 중요한 기술적 판단에 집중할 수 있는
구조를 만드는 것이라고 생각한다.

## Related Articles

- [요구사항정의서가 없는 레거시 시스템을 어떻게 분석할 것인가?](../01-system-modernization/legacy-analysis.md)
- [DBMS 전환은 왜 단순한 SQL 변환이 아닌가?](../02-database/cross-dbms-migration.md)
- [권한 검증은 왜 단순한 문자열 비교의 문제가 아닌가?](../03-backend/authorization-design.md)
- [SQL은 정상적으로 실행되는데 왜 업무 데이터가 정상적으로 저장되지 않을까?](../04-troubleshooting/data-integrity-troubleshooting.md)


## Related Project

[MigrationGuard — Offline Migration QA Workbench](https://github.com/ja2y25n/migrationguard)

기존 AI 협업 개발 경험과 검증 자동화의
문제의식을 독립적인 합성 데이터 기반
마이그레이션 QA 프로젝트로 발전시킨 사례다.

---

AI Disclosure

AI-assisted analysis and implementation were part
of the development experience described in this
article. AI was also used to help organize and
draft this technical retrospective.

The examples and diagrams are generalized.
Implementation proposals, verified results,
and unverified areas are distinguished.

No proprietary source code, production data,
or confidential system information is included.
