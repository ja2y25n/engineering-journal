# SQL은 정상적으로 실행되는데 왜 업무 데이터가 정상적으로 저장되지 않을까?

Tracing Data Integrity Issues Across Application Layers

> 개별 SQL의 정상 실행은 업무 처리의 성공을
> 보장하지 않는다.
> 데이터가 생성되고 전달되며 변경되는 전체
> 과정을 이해해야 장애의 원인을 파악할 수 있다.

| Metadata | Description |
|---|---|
| Category | Troubleshooting |
| Type | Engineering Case Study |
| Published | 2026-12-16 |
| Status | Resolved Cases & Technical Retrospective |
| Keywords | MyBatis, Transaction, Data Integrity, Debugging |

## 1. Context

Java/Spring/MyBatis/PostgreSQL 기반의
업무시스템에서 오픈 이후 안정화 및
운영 개발 업무를 수행했다.

운영 과정에서 발생하는 장애 중에는
SQL 실행 자체에는 문제가 없지만
업무 데이터가 정상적으로 저장되지 않거나
화면에 반영되지 않는 사례가 존재했다.

또한 개별 데이터의 저장에는 성공했지만,
함께 변경되어야 하는 연관 데이터가
처리되지 않는 문제도 발생했다.

이러한 장애를 분석하면서 데이터베이스,
애플리케이션 및 실제 업무 규칙을
서로 연결하여 이해할 필요성을 느꼈다.

이번 글은 여러 운영 장애 대응 경험을
데이터 흐름과 정합성이라는 관점에서
재구성한 기술적 회고다.

## 2. Problem Definition

업무 데이터가 정상적으로 처리되었는지
판단하기 위해서는 다음 항목을 구분해야 한다.

- SQL 실행이 정상적으로 이루어졌는가?
- SQL에 올바른 파라미터가 전달되었는가?
- 트랜잭션이 정상적으로 완료되었는가?
- 데이터 간 참조 관계가 유지되는가?
- 업무 규칙에 필요한 데이터가 모두 변경되었는가?
- 최종 화면에 올바른 결과가 표시되는가?

SQL 실행 로그는 문제를 분석하는 데
유용한 근거지만, 전체 업무 처리 결과를
보장하는 충분한 증거는 아니다.

```mermaid
flowchart TD
    A[User Request]
    A --> B[Parameter Binding]
    B --> C[Service Logic]
    C --> D[Mapper Execution]
    D --> E[Database Operation]
    E --> F[Transaction Completion]
    F --> G[Business Result]
    G --> H[UI Presentation]
```

각 단계의 입력과 출력, 데이터 전달 관계를
확인하는 것이 장애 분석의 출발점이다.

## 3. Case Study 01 — PK Generation and Propagation

### 3.1. Symptoms

운영 로그에는 INSERT가 실행된 것으로
기록되어 있었지만, 실제 데이터가
정상적으로 반영되지 않는 문제가 발생했다.

단순히 SQL 문법이나 데이터베이스 연결만
확인하는 것으로는 문제를 설명하기 어려웠다.

### 3.2. Investigation

저장 과정에서 사용되는 PK의 생성 방식과
Service 및 Mapper 사이의 파라미터 전달
흐름을 확인했다.

분석 결과, PK를 채번하는 과정과
생성된 값을 실제 저장 로직에서 사용하는
과정이 정상적으로 연결되지 않은 문제를
확인했다.

PK가 생성되었다는 사실과 해당 PK가
필요한 위치에 전달되었다는 사실은
서로 구분해야 한다.

### 3.3. Resolution

채번한 PK를 Service 계층에서 확보하고,
저장에 사용되는 파라미터에 연결하도록
데이터 전달 흐름을 수정했다.

조치 이후 업무 데이터의 정상 반영을
확인했다.

다만 기존 장애 기록에는 당시의 상세한
트랜잭션 로그가 포함되어 있지 않으므로,
미반영 과정에서 발생한 정확한 롤백 원인까지
확정할 수는 없다.

## 4. Understanding MyBatis selectKey

### 4.1. Key Generation and Key Binding

MyBatis의 selectKey는 INSERT 전후에
식별자를 조회하고, 조회된 값을 지정한
keyProperty에 저장할 수 있도록 지원한다.

다음은 PostgreSQL Sequence를 사용하는
독립적인 예제다.

```xml
<insert id="insertDocument"
        parameterType="map">

    <selectKey keyProperty="id"
               resultType="java.lang.Long"
               order="BEFORE">

        SELECT nextval('demo_document_seq')

    </selectKey>

    INSERT INTO demo_document (
        id,
        title
    )
    VALUES (
        #{id},
        #{title}
    )

</insert>
```

위 예제에서는 INSERT 실행 전에
Sequence 값을 조회하고, 그 값을
파라미터 객체의 id 속성에 저장한다.

이후 INSERT에서 동일한 id 값을 사용한다.

selectKey의 주요 설정은 다음과 같다.

| Attribute | Description |
|---|---|
| keyProperty | 생성된 값을 저장할 객체의 속성 |
| resultType | 조회한 키의 Java 자료형 |
| order | 키 조회를 INSERT 전후 중 언제 수행할지 지정 |

order가 BEFORE이면 키를 먼저 조회하고
해당 값을 반영한 후 INSERT를 실행한다.

AFTER이면 INSERT 이후에 키 조회를
수행한다.

### 4.2. Application-Level Responsibility

selectKey가 생성된 값을 파라미터 객체에
저장하더라도, 그 값이 다른 객체나
후속 저장 파라미터에 자동으로 전달되는
것은 아니다.

```mermaid
flowchart LR
    A[Key Generation]
    A --> B[Parameter Object]
    B --> C[Main Insert]
    B --> D[Service Logic]
    D --> E[Related Insert Parameter]
    E --> F[Related Insert]
```

Service 계층에서 새로운 파라미터 객체를
생성하거나 별도의 저장 기능을 호출한다면
식별자의 전달 관계를 확인해야 한다.

이러한 문제는 MyBatis 설정만의 문제가 아니라
애플리케이션의 데이터 흐름에 관한 문제다.

### 4.3. Related Concepts

DBMS에서 생성한 키를 JDBC를 통해
가져오는 useGeneratedKeys 방식도 있다.

적합한 방식은 DBMS의 자동 채번 기능,
JDBC 드라이버 지원 여부 및
애플리케이션의 저장 구조에 따라 달라진다.

중요한 것은 어떤 키 생성 기능을
사용했는지보다 생성된 식별자가
업무 처리 과정에서 일관되게 사용되는지다.

## 5. Case Study 02 — Multiple Table Persistence

### 5.1. Problem

하나의 업무를 처리하기 위해
두 개 이상의 테이블에 데이터를
연속으로 저장해야 하는 경우가 있었다.

각각의 INSERT가 독립적으로 실행되더라도
동일한 업무에 속하는 데이터라면
서로 올바른 식별자로 연결되어야 한다.

### 5.2. Resolution

PK 채번 결과를 Service 계층에서
공유하고 재사용하는 구조로 정리하여
연관된 데이터 처리의 정상화를 확인했다.

아래는 해당 개념을 설명하기 위한
가상의 문서 저장 서비스 예제다.

실제 업무시스템의 소스코드는 아니다.

```java
@Transactional
public void createDocument(String title,
                           String content) {

    Map<String, Object> document = new HashMap<>();
    document.put("title", title);

    documentMapper.insertDocument(document);

    Long documentId = (Long) document.get("id");

    if (documentId == null) {
        throw new IllegalStateException(
            "Generated ID is missing"
        );
    }

    Map<String, Object> detail = new HashMap<>();
    detail.put("documentId", documentId);
    detail.put("content", content);

    detailMapper.insertDetail(detail);
}
```

위 예제에서 중요한 것은
다음 두 가지 설계 요소다.

- 생성된 식별자를 후속 저장에 명시적으로 전달
- 서로 연관된 저장 작업을 하나의 트랜잭션으로 관리

PK 공유와 트랜잭션 처리는 서로 관련되지만
동일한 문제는 아니다.

올바른 PK를 전달하더라도 트랜잭션 경계가
잘못 설정되어 있으면 일부 데이터만
저장될 가능성이 있다.

반대로 트랜잭션이 올바르게 설정되어 있어도
잘못된 식별자를 전달하면 업무 데이터의
참조 관계가 정상적으로 구성되지 않을 수 있다.

## 6. Transaction Boundary

### 6.1. Atomicity

여러 데이터 변경 작업이 하나의 업무 단위를
구성한다면, 해당 작업의 원자성을
고려해야 한다.

다음은 같은 트랜잭션에 참여하는
두 저장 작업의 개념적인 처리 흐름이다.

```mermaid
flowchart TD
    A[Begin Transaction]
    A --> B[Insert Main Record]
    B --> C[Share Generated ID]
    C --> D[Insert Related Record]
    D --> E{All Operations Successful?}
    E -->|Yes| F[Commit]
    E -->|No| G[Rollback]
```

두 번째 저장에서 오류가 발생했다면
첫 번째 저장도 함께 롤백되어야 하는지는
해당 업무의 일관성 요구사항에 따라 결정된다.

위 예시는 두 저장이 반드시 함께
완료되어야 하는 업무를 가정한다.

### 6.2. Transactional Annotation

Spring의 @Transactional을 사용하면
트랜잭션 경계를 선언적으로 정의할 수 있다.

그러나 어노테이션을 추가하는 것만으로
모든 상황에서 원하는 트랜잭션 동작이
보장되는 것은 아니다.

다음 사항을 함께 확인할 필요가 있다.

- 해당 객체가 Spring의 관리 대상인가?
- 트랜잭션 프록시를 통해 호출되는가?
- 내부 메서드 호출로 프록시를 우회하지 않는가?
- 각 데이터 접근 작업이 동일한 트랜잭션에 참여하는가?
- 예외가 적절한 방식으로 전달되는가?
- 설정한 롤백 규칙이 업무 요구사항과 일치하는가?

일반적인 Spring 기본 설정에서는
RuntimeException 및 Error가 발생하면
롤백 대상으로 판단한다.

Checked Exception은 별도의 롤백 규칙이
없다면 기본적으로 롤백되지 않는다.

프레임워크 버전 및 프로젝트의 설정에 따라
이 동작은 달라질 수 있다.

또한 예외를 내부에서 처리해 버리는 경우
트랜잭션이 정상 종료되는 상황도 고려해야 한다.

### 6.3. What an INSERT Log Actually Means

INSERT 실행 로그와 실제 커밋은
서로 다른 시점의 정보를 나타낼 수 있다.

장애 분석 시에는 다음과 같은
가능성을 구분해야 한다.

| Observation | Further Investigation |
|---|---|
| SQL이 로그에 출력됨 | 실제 SQL 실행 및 결과 확인 |
| INSERT 결과 반환 | 영향받은 행 수 및 저장값 확인 |
| 후속 작업에서 예외 발생 | 롤백 여부 및 예외 처리 확인 |
| 정상 처리 응답 반환 | 실제 커밋 및 DB 상태 확인 |
| DB에 데이터가 존재함 | 조회조건과 화면 매핑 확인 |

이 표는 기존 경험을 토대로 작성한
일반적인 장애 분석 기준이다.

모든 항목이 당시 장애의 직접적인
발생 원인이었다는 의미는 아니다.

## 7. Case Study 03 — Data Binding and Query Conditions

### 7.1. Data Binding Mismatch

화면 자체는 정상적으로 표시되지만
특정 데이터가 화면에 반영되지 않는
문제를 경험했다.

화면 데이터셋과 Mapper에서 사용하는
파라미터 키 및 액션 바인딩 관계를 확인하고
불일치하는 요소를 조정했다.

조치 이후 정상적인 데이터 표시를 확인했다.

이 경험은 데이터가 DB에 존재하는 문제와
해당 데이터가 화면에 전달되는 문제를
구분해야 한다는 점을 보여준다.

```mermaid
flowchart LR
    A[(Database)]
    A --> B[Mapper Result]
    B --> C[Service Data]
    C --> D[Response Mapping]
    D --> E[UI Dataset]
    E --> F[Screen Rendering]
```

각 계층에서 동일한 데이터를 다루더라도
필드 이름, 자료형 및 객체 구조가
일치하는지는 별도로 확인해야 한다.

### 7.2. Logical Deletion

삭제 처리가 완료되었지만 해당 데이터가
목록에 계속 표시되는 장애도 있었다.

해당 업무는 데이터를 물리적으로 삭제하는
방식이 아니라 사용 여부를 변경하여
관리하는 논리삭제 방식을 사용하고 있었다.

따라서 DB에 데이터가 남아 있다는 사실
자체가 장애의 원인은 아니었다.

문제는 목록 조회 과정에서
논리삭제 정책이 반영되지 않았다는 점이었다.

사용 여부에 대한 조회조건을 보완하여
삭제된 데이터가 일반 목록에 나타나지
않도록 조치했다.

다음은 개념을 설명하기 위한 SQL 예제다.

```sql
UPDATE demo_document
SET deleted = TRUE
WHERE id = 100;
```

일반 목록 조회에서는 다음과 같이
논리삭제 상태를 고려할 수 있다.

```sql
SELECT id, title
FROM demo_document
WHERE deleted = FALSE;
```

위 예제는 deleted 컬럼이 NOT NULL인
boolean 자료형이라고 가정한다.

### 7.3. Policy Consistency

논리삭제 정책은 단순히
DELETE를 UPDATE로 변경하는 것이 아니다.

목록, 상세조회, 통계 및 연관 데이터 처리에서
논리삭제의 의미를 일관되게 적용해야 한다.

다만 감사 또는 이력 확인 기능처럼
삭제된 데이터를 포함해야 하는 기능도 있다.

따라서 모든 조회에 무조건 동일한 조건을
추가하는 것보다는 각 조회 목적에 맞는
정책을 명확하게 정의해야 한다.

## 8. Case Study 04 — Business-level Data Integrity

### 8.1. Related Record Updates

사용자 정보를 수정하는 과정에서
함께 갱신되어야 하는 연관 데이터가
변경되지 않는 문제를 경험했다.

개별 UPDATE문의 실행 여부만으로는
해당 업무가 정상적으로 완료되었는지
판단하기 어려웠다.

실제 업무 규칙에 따라 함께 변경되어야 하는
데이터의 범위를 검토하고,
개별 처리 결과를 확인하여 누락을 조치했다.

이 사례에서는 SQL 작성 능력뿐 아니라
데이터가 어떤 업무적 관계를 가지고 있는지
이해하는 것이 중요했다.

### 8.2. Business State Transition

상위 업무가 특정 상태로 전환되었을 때
연관된 하위 업무도 함께 변경되어야 하지만
정상적으로 반영되지 않는 사례가 있었다.

Service 계층에서 연관 업무의 존재 여부와
업무상 함께 변경되어야 하는 대상을 확인하고,
해당 데이터의 상태를 갱신하도록 조치했다.

조치 이후 연관 업무의 상태가
정상적으로 처리되는 것을 확인했다.

```mermaid
stateDiagram-v2
    [*] --> Registered
    Registered --> InProgress
    InProgress --> Completed
    InProgress --> Cancelled
    Completed --> [*]
    Cancelled --> [*]
```

위 그림은 업무 상태 전이를 설명하기 위한
일반적인 예시이며 실제 운영시스템의
업무 절차를 재현한 것이 아니다.

중요한 것은 상위 데이터의 상태 변화가
연관된 데이터에 어떤 영향을 미치는지다.

### 8.3. Business Cascade vs Database Cascade

DB의 FK 제약조건과 업무상의 상태 전이는
서로 다른 개념이다.

| Concept | Purpose |
|---|---|
| Foreign Key | 참조 관계의 유효성 유지 |
| ON DELETE CASCADE | 참조 대상 삭제 시 연관 행 삭제 |
| ON UPDATE CASCADE | 참조 대상 키 변경 시 연관 키 갱신 |
| Business State Transition | 업무 규칙에 따라 상태 및 연관 데이터 변경 |

FK가 설정되어 있다고 해서
업무 상태의 변경이 자동으로
하위 데이터에 전달되는 것은 아니다.

업무상 어떤 대상이 함께 처리되어야 하는지,
어떤 예외 조건이 존재하는지에 대한
판정 로직이 별도로 필요하다.

### 8.4. Database Integrity and Business Integrity

데이터베이스 제약조건은
데이터의 구조적인 정합성을 유지하는 데
중요한 역할을 한다.

그러나 모든 업무 규칙을
PK, FK 및 NOT NULL 등의 제약조건만으로
표현할 수 있는 것은 아니다.

구조적으로 유효한 데이터라고 하더라도
업무적으로는 잘못된 상태일 수 있다.

따라서 데이터 정합성을 검증할 때는
데이터베이스의 제약조건과
애플리케이션의 업무 규칙을
함께 고려해야 한다.

## 9. Case Study 05 — Identifier Generation and Concurrency

### 9.1. Problem

연속적인 식별값이 필요한 업무에서
애플리케이션 측의 증가 연산에 의존하여
식별자를 관리하는 문제를 경험했다.

여러 요청이 동시에 처리되는 환경에서는
단순한 증가 방식만으로 식별자의
고유성을 보장하기 어렵다.

### 9.2. Resolution

애플리케이션에서 증가값을 결정하는 방식 대신
DB Sequence를 사용하는 방식으로 조정했다.

다음은 동시성 문제를 설명하기 위한
가상의 상황이다.

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant D as Database

    A->>D: Read current maximum
    D-->>A: 100
    B->>D: Read current maximum
    D-->>B: 100
    Note over A,B: Both requests calculate 101
    A->>D: Insert ID 101
    B->>D: Insert ID 101
    Note over D: Duplicate identifier risk
```

현재 최대값을 조회한 뒤 1을 더하는 방식은
위와 같은 경쟁 조건을 발생시킬 수 있다.

위 다이어그램은 일반적인 경쟁 조건의
예시이며 당시 장애의 정확한 실행 순서를
재현한 것은 아니다.

### 9.3. Database-managed Sequence

PostgreSQL의 Sequence는
동시 접근 상황에서도 서로 다른 nextval
호출에 값을 할당하는 기능을 제공한다.

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant S as Database Sequence

    A->>S: nextval()
    S-->>A: 101
    B->>S: nextval()
    S-->>B: 102
```

Sequence를 사용하면 애플리케이션에서
각 요청의 식별값 증가를 직접 조정할
필요가 줄어든다.

다만 식별자의 고유성을 최종적으로
보장하기 위해서는 적절한 PK 또는
UNIQUE 제약조건도 필요하다.

Sequence 초기화, 값 재설정,
수동 식별자 입력 등의 상황도
별도로 관리해야 한다.

### 9.4. Unique Does Not Mean Gapless

Sequence에서 생성된 값은
트랜잭션 롤백에 의해 일반적으로
재사용되지 않는다.

따라서 중간 번호가 비어 있을 수 있다.

식별자의 고유성이 필요한 요구사항과
누락 없는 연속 번호가 필요한 요구사항은
서로 구분해야 한다.

업무에서 표시되는 순번과
데이터의 고유 식별자를 반드시
같은 값으로 관리할 필요도 없다.

## 10. Technical Retrospective — Business Reversal

### 10.1. Unresolved Case

업무가 특정 진행단계까지 완료된 이후
이전 상태로 되돌아가야 하는 상황에서,
이를 처리할 업무 로직이 마련되어 있지 않은
문제를 경험했다.

당시에는 업무 상태를 원복하는 로직에 대한
추가적인 설계 검토가 필요하다고 진단했으나,
해당 문제를 최종적으로 해결하지는 못했다.

이 사례는 해결하지 못한 문제이지만
업무시스템을 설계할 때 고려해야 할
중요한 기술적 관점을 제공한다.

### 10.2. Database Rollback vs Business Reversal

데이터베이스 트랜잭션의 롤백과
이미 완료된 업무를 되돌리는 것은
서로 다른 문제다.

| Concept | Meaning |
|---|---|
| Transaction Rollback | 커밋되지 않은 트랜잭션의 변경 취소 |
| Business Reversal | 이미 완료된 업무의 효과를 새로운 업무 처리로 되돌림 |

이미 커밋된 업무는 일반적인
ROLLBACK 명령만으로 되돌릴 수 없다.

이전 업무의 상태 및 변경 내용을 확인하고,
필요한 데이터에 대해 새로운 트랜잭션으로
원복 처리를 수행해야 할 수 있다.

### 10.3. Design Considerations

업무 원복 기능을 설계할 때는
다음과 같은 사항을 고려할 수 있다.

- 어떤 상태에서 원복을 허용하는가?
- 함께 변경되었던 데이터의 범위는 무엇인가?
- 이미 후속 업무가 수행된 경우에도 가능한가?
- 변경 이전의 상태를 어떻게 확보하는가?
- 원복 처리에 대한 이력을 남겨야 하는가?
- 원복 과정에서 오류가 발생하면 어떻게 처리하는가?

이러한 설계 방향은 기존 미해결 사례를
바탕으로 정리한 추가적인 기술적 회고다.

실제 업무시스템에 보상 트랜잭션이나
상태 복원 기능을 구현했다는 의미는 아니다.

## 11. Troubleshooting Methodology

여러 장애 대응 경험을 통해
반복적으로 활용할 수 있는 분석 흐름을
다음과 같이 정리했다.

```mermaid
flowchart TD
    A[Observe Symptoms]
    A --> B[Define Expected Behavior]
    B --> C[Trace Data Flow]
    C --> D[Classify Failure Layer]
    D --> E[Validate Hypothesis]
    E --> F[Identify Root Cause]
    F --> G[Apply Targeted Fix]
    G --> H[Verify Business Result]
    H --> I{Resolved?}
    I -->|Yes| J[Document Findings]
    I -->|No| C
```

### 11.1. Failure Classification

| Failure Category | Investigation Focus |
|---|---|
| Presentation | 화면 바인딩 및 표시 조건 |
| Application | 파라미터 전달 및 업무 로직 |
| Database | SQL, 저장값, 참조 관계 |
| Transaction | Commit, Rollback 및 예외 |
| Environment | 배포환경 및 설정 차이 |
| Integration | 요청과 응답의 데이터 매핑 |
| Business Domain | 업무 상태와 처리 규칙 |

장애가 발생한 화면이나 SQL만 분석하는
방식보다는 문제가 속한 계층을 먼저
구분하는 것이 원인 추적에 도움이 된다.

### 11.2. Evidence-based Investigation

로그에서 예상한 데이터가 확인되지 않거나
처리 결과가 예상과 다를 경우,
확인 가능한 근거를 기준으로
가설을 좁혀 나갈 필요가 있다.

예를 들어 SQL 실행이 정상이라면
SQL 외부의 파라미터 전달, 트랜잭션 상태,
조회조건 또는 업무 규칙을 확인할 수 있다.

코드가 정상적으로 보이더라도
실제 DB에 저장된 데이터 자체에
문제가 있을 가능성을 고려해야 한다.

## 12. Verification Strategy

다음은 여러 장애 사례를 바탕으로
구성한 권장 검증 기준이다.

| Test Area | Expected Result |
|---|---|
| PK Propagation | 생성된 식별자가 필요한 저장 작업에 전달됨 |
| Related Persistence | 연관 데이터가 올바른 참조 관계로 저장됨 |
| Transaction Failure | 실패 시 정의된 롤백 정책이 적용됨 |
| Data Binding | 조회 결과가 화면 데이터와 일치함 |
| Logical Deletion | 일반 조회에서 삭제 상태의 데이터 제외 |
| State Transition | 업무 규칙에 따른 연관 상태 변경 |
| Concurrent Requests | 중복 식별자에 대한 안전한 처리 |
| Business Reversal | 허용된 조건에서 일관된 원복 처리 |

위 표는 향후 유사한 장애를 예방하기 위한
검증 매트릭스다.

실제 시스템에서 위 테스트를 모두
자동화하거나 실행했다는 의미는 아니다.

정상 입력을 통한 성공 테스트뿐 아니라
실패 조건, 예외 상황 및 경계 조건을
함께 검증할 필요가 있다.

## 13. Lessons Learned

### 13.1. Follow the Data, Not Just the Error

장애가 발생한 위치와
실제 장애 원인이 존재하는 위치는
반드시 동일하지 않다.

데이터가 생성되고 전달되며 변경되는
과정을 추적하는 것이 중요하다.

### 13.2. SQL Success Is Not Business Success

SQL이 정상적으로 실행되더라도
업무적으로 필요한 데이터가 모두
처리되었다는 보장은 없다.

업무 단위의 최종 결과를 확인해야 한다.

### 13.3. Domain Knowledge Is Part of Engineering

업무 상태와 데이터의 관계를 이해하지 못하면
기술적으로 정상적인 코드를 작성하더라도
업무적으로 잘못된 결과를 생성할 수 있다.

도메인 이해는 코드 작성과 별개의
부가적인 역량이 아니라 설계와
문제해결에 필요한 기술적 전제다.

### 13.4. Database Constraints and Business Rules
Serve Different Purposes

데이터베이스 제약조건은
구조적인 데이터 정합성을 유지한다.

애플리케이션은 실제 업무에서 요구하는
상태와 처리 규칙을 추가로 보장해야 한다.

### 13.5. An Unresolved Problem Can Still
Provide Engineering Insight

모든 장애를 즉시 해결할 수 있는 것은 아니다.

하지만 확인된 사실과 미확인 영역,
추가적으로 필요한 설계를 구분하여
기록할 수는 있다.

미해결 문제를 해결된 성과로 표현하기보다
그 과정에서 발견한 기술적 한계를
정확하게 이해하는 것이 중요하다.

## 14. Limitations

이 글은 과거 운영 장애 대응 기록을
기술적 관점에서 재구성한 사례집이다.

상세한 운영 로그와 기존 소스코드는
포함하지 않았으며, 예제 코드와 그림은
기술적 개념을 설명하기 위해
독립적으로 작성했다.

따라서 당시 시스템의 상세한
트랜잭션 설정과 모든 실행 조건을
재현하는 문서는 아니다.

정상화가 확인된 사례와
당시 해결하지 못했던 사례를 구분하였다.

## Conclusion

업무시스템에서 발생하는 데이터 장애를
해결하기 위해서는 SQL, Java 및
프레임워크에 대한 지식뿐 아니라
업무의 전체적인 흐름을 이해해야 한다.

데이터가 어떤 목적으로 생성되고,
어떤 경로로 전달되며,
다른 데이터와 어떤 관계를 가지는지
파악하는 과정이 필요하다.

장애 대응의 목적은 단순히
오류 메시지를 제거하는 것이 아니라
업무가 의도한 상태로 정상적으로
완료될 수 있도록 만드는 것이다.

## Related Articles

- [요구사항정의서가 없는 레거시 시스템을 어떻게 분석할 것인가?](../01-system-modernization/legacy-analysis.md)
- [DBMS 전환은 왜 단순한 SQL 변환이 아닌가?](../02-database/cross-dbms-migration.md)
- [권한 검증은 왜 단순한 문자열 비교의 문제가 아닌가?](../03-backend/authorization-design.md)

## References

- [MyBatis — Mapper XML Files](https://mybatis.org/mybatis-3/sqlmap-xml.html)
- [Spring Framework — Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring Framework — Rolling Back a Declarative Transaction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)
- [PostgreSQL — Sequence Manipulation Functions](https://www.postgresql.org/docs/16/functions-sequence.html)

---

This article contains generalized troubleshooting
experiences and independently constructed examples.

No proprietary source code, production data,
internal business procedures, or confidential
system information is included.
