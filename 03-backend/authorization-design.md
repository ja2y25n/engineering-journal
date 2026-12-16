# 권한 검증은 왜 단순한 문자열 비교의 문제가 아닌가?

Designing a Reliable Authorization Architecture

> 권한 검증은 특정 문자열의 존재 여부를 확인하는
> 작업이 아니라, 사용자가 특정 업무를 수행할 수
> 있는지를 일관된 기준으로 판단하는 과정이다.

| Metadata | Description |
|---|---|
| Category | Backend Architecture |
| Type | Engineering Case Study |
| Published | 2026-12-16 |
| Status | Authorization Refactoring / Access Control Design |
| Keywords | Authorization, Set, N+1, Policy, MVC |

## 1. Context

Classic ASP 기반의 레거시 시스템을
Java/Spring MVC 환경으로 전환하는 과정에서
기존 권한 관리 구조를 분석했다.

기존 시스템에서는 사용자에게 부여된 권한을
문자열 기반으로 관리하고, 각 업무 기능에서
해당 권한의 존재 여부를 판단하는 방식이
사용되고 있었다.

그러나 권한을 표현하는 방식과 검사하는 방식이
명확하게 분리되어 있지 않았으며,
권한 판정 조건이 여러 업무 영역에 분산되어
있었다.

신규 시스템에서는 기존 권한 체계의 의미를
유지하면서도 판단 결과의 일관성과
유지보수성을 높일 필요가 있었다.

## 2. Problem Definition

권한 관리 구조를 분석하면서 다음과 같은
설계 과제를 식별했다.

- 권한 데이터의 표현 방식과 판정 방식의 결합
- 문자열 비교에 의존하는 권한 검사
- 업무 영역별로 반복되는 권한 판정 로직
- 사용자 권한 조회 과정의 반복적인 DB 접근
- 화면 표시 조건과 실제 접근통제 책임의 혼재
- 정책 변경 시 발생할 수 있는 구현 불일치

이러한 문제는 개별 조건문을 수정하는 것만으로
근본적으로 해결하기 어렵다.

권한 데이터, 판정 정책, 접근통제 및 화면 제어의
책임을 구분하여 구조적으로 접근할 필요가 있었다.

## 3. Authentication vs Authorization

권한 관리 구조를 설계하기 위해서는
인증과 인가의 역할을 구분해야 한다.

| Concept | Responsibility |
|---|---|
| Authentication | 사용자가 누구인지 확인 |
| Authorization | 해당 사용자가 요청한 작업을 수행할 수 있는지 판단 |

인증에 성공했다는 사실은
모든 업무 기능에 접근할 수 있음을 의미하지 않는다.

인가 과정에서는 사용자의 권한뿐 아니라
요청한 행위와 대상 리소스의 특성도 고려해야 한다.

```mermaid
flowchart TD
    A[User Request] --> B{Authenticated?}
    B -->|No| C[Reject Request]
    B -->|Yes| D{Authorized?}
    D -->|No| E[Access Denied]
    D -->|Yes| F[Execute Business Logic]
```

인증은 사용자 신원을 확인하는 과정이며,
인가는 확인된 사용자가 무엇을 할 수 있는지
결정하는 과정이다.

## 4. Permission Representation

### 4.1. 문자열과 권한 집합의 차이

기존 권한 구조를 분석하는 과정에서
문자열 표현 방식에 따라 판정 결과가
달라질 수 있는 문제를 확인했다.

문자열은 문자들의 순서 있는 집합이지만,
사용자에게 부여된 독립적인 권한들은
일반적으로 순서에 의존하지 않는다.

권한을 확인한다는 것은 문자열 일부가
존재하는지 검색하는 문제가 아니라,
특정 권한이 사용자의 권한 집합에
포함되어 있는지 판단하는 문제에 가깝다.

따라서 권한 데이터의 의미에 적합한
자료구조를 선택할 필요가 있었다.

### 4.2. Selecting a Data Structure

권한 목록의 표현에 사용할 수 있는
자료구조를 비교하면 다음과 같다.

| Structure | Characteristics |
|---|---|
| String | 문자열로 표현되며 별도의 파싱 및 비교 규칙 필요 |
| List | 순서와 중복을 유지하며 요소 단위 검사 가능 |
| Set | 중복 없는 요소 집합으로 포함 여부 검사에 적합 |
| EnumSet | 고정된 Enum 타입의 권한 집합에 적합 |

위 비교는 자료구조 선택의 의미를 설명하기 위한
사후 기술적 비교다.

실제 프로젝트에서는 기존 권한 코드 체계와의
호환성을 고려하여 Set&lt;String&gt; 기반의
정확일치 판정 구조를 적용했다.

Set을 선택한 주요 의미는
조회 성능뿐 아니라 권한 데이터의 특성을
자료구조에 직접 반영할 수 있다는 점이다.

### 4.3. Conceptual Java Example

다음 코드는 실제 업무 권한 체계와 무관한
독립적인 설명용 예제다.

```java
import java.util.Set;

public class PermissionExample {

    public static void main(String[] args) {

        Set<String> permissions = Set.of(
            "DOCUMENT_READ",
            "DOCUMENT_EDIT"
        );

        System.out.println(
            permissions.contains("DOCUMENT_READ")
        );
        // true

        System.out.println(
            permissions.contains("DOCUMENT_DELETE")
        );
        // false
    }
}
```

각 권한은 독립적인 요소로 관리되며,
권한의 포함 여부는 요소 단위로 판단된다.

권한이 저장된 순서는 판정 결과에
영향을 주지 않는다.

다만 권한 코드의 대소문자 처리,
NULL 허용 여부, 공백 및 잘못된 값의 처리 기준은
별도의 정책으로 정의할 필요가 있다.

Set 자체가 권한 데이터의 유효성을
보장하는 것은 아니기 때문이다.

## 5. Permission Loading & Query Optimization

### 5.1. 권한 조회 구조 분석

사용자가 여러 권한 그룹에 소속되어 있다면
각 그룹에서 부여되는 권한을 종합하여
사용자의 유효 권한을 구성해야 한다.

기존 구조에서는 그룹별 권한 정보를
반복적으로 조회하는 방식이 사용되었다.

이러한 구조에서는 소속 그룹이 증가할수록
데이터베이스 조회 횟수도 증가할 수 있다.

이는 N+1 Query Problem과 유사한
데이터 접근 패턴이다.

```mermaid
flowchart TD
    A[Load User Groups] --> B[Group A]
    A --> C[Group B]
    A --> D[Group C]
    B --> E[Permission Query]
    C --> F[Permission Query]
    D --> G[Permission Query]
```

문제의 본질은 단순히 SQL이 느리다는 데
있지 않다.

하나의 업무 목적을 수행하기 위해
동일한 종류의 데이터 접근이 반복된다는
구조적인 문제다.

### 5.2. Batch-oriented Permission Loading

권한 그룹 목록을 먼저 확보한 후,
해당 그룹에 대응하는 권한 정보를
IN 조건을 이용하여 일괄 조회하도록 개선했다.

```mermaid
flowchart TD
    A[Load User Groups] --> B[Group ID Collection]
    B --> C[Batch Permission Query]
    C --> D[Permission Result]
    D --> E[Unique Permission Set]
```

다음은 실제 스키마와 무관한
개념적인 SQL 예제다.

```sql
SELECT DISTINCT permission_code
FROM example_group_permissions
WHERE group_id IN (101, 102, 103);
```

조회된 결과는 권한 집합으로 구성하고,
이후 권한 판정에서 사용할 수 있도록 한다.

실제 MyBatis 구현에서는 사용자 입력을
직접 SQL 문자열에 결합하지 않고,
파라미터 바인딩을 사용해야 한다.

또한 그룹 목록이 비어 있을 때의 처리,
중복 제거, 비활성 그룹의 권한 포함 여부 및
권한 정책의 의미 보존을 고려해야 한다.

### 5.3. Performance and Correctness

가령 사용자가 N개의 그룹에 속해 있다면,
그룹 목록 조회 이후 그룹별 권한 조회를
반복하는 방식은 다음과 같이 표현할 수 있다.

- 기존 방식: 1 + N회 조회
- 개선 방식: 그룹 조회 1회 + 권한 일괄 조회 1회

이는 단순화된 조회 구조에 대한 설명이며,
실제 시스템의 전체 SQL 실행 횟수나
성능 측정 결과를 의미하지 않는다.

쿼리 수를 줄이는 것과 응답시간을 개선하는 것은
서로 관련되지만 동일한 결과는 아니다.

실제 성능은 인덱스, 데이터 분포, 실행계획,
네트워크 지연 등에 따라 달라질 수 있다.

따라서 구조 개선 이후에는 성능뿐 아니라
기존과 동일한 권한 결과가 반환되는지도
확인할 필요가 있다.

## 6. Common Authorization Policy

### 6.1. 공통화가 필요한 이유

각 업무 영역에서 권한 조건을 개별적으로
작성하면 동일한 의미의 권한 검사도
서로 다른 방식으로 구현될 수 있다.

하나의 권한 정책이 변경되었을 때
모든 업무 영역을 찾아 수정해야 하며,
일부 구현에만 변경사항이 반영될 가능성도 있다.

이를 개선하기 위해 권한의 포함 여부를
판단하는 공통 기능과 업무별 권한 규칙을
구분하는 구조를 적용했다.

```mermaid
flowchart TD
    A[Permission Context] --> D[Common Policy Evaluator]
    B[Requested Action] --> D
    C[Business Policy] --> D
    D --> E{Decision}
    E -->|Allow| F[Authorized]
    E -->|Deny| G[Access Denied]
```

공통화의 목적은 모든 업무에 동일한 권한을
부여하는 것이 아니다.

서로 다른 업무 규칙을 일관된 방식으로
표현하고 판단할 수 있도록 하는 것이다.

### 6.2. Permission Composition

업무에 따라 하나의 권한만 요구할 수도 있고,
여러 권한의 조합을 요구할 수도 있다.

대표적인 판정 유형은 다음과 같다.

| Policy | Meaning |
|---|---|
| Single | 특정 권한 보유 여부 |
| Any | 요구 권한 중 하나 이상 보유 |
| All | 요구하는 모든 권한 보유 |

다음은 이러한 규칙을 설명하기 위해
독립적으로 작성한 Java 예제다.

```java
import java.util.Collections;
import java.util.Set;

public final class PermissionPolicy {

    private final Set<String> granted;

    public PermissionPolicy(Set<String> granted) {
        this.granted = granted == null
            ? Set.of()
            : Set.copyOf(granted);
    }

    public boolean has(String permission) {
        return permission != null
            && granted.contains(permission);
    }

    public boolean hasAny(Set<String> required) {
        return required != null
            && !required.isEmpty()
            && !Collections.disjoint(granted, required);
    }

    public boolean hasAll(Set<String> required) {
        return required != null
            && !required.isEmpty()
            && granted.containsAll(required);
    }
}
```

이 예제는 권한 조건이 정의되지 않았거나
요구 권한 집합이 비어 있을 때 허용하지 않는
보수적인 판정 기준을 사용한다.

공개 접근이 필요한 기능은
명시적인 공개 정책으로 별도 정의하는 것이
적절하다.

이 클래스는 권한 집합의 비교 원리를 설명하는
예제이며, 완전한 보안 프레임워크는 아니다.

사용자 신원, 리소스 소유권 및 요청의 유효성은
신뢰할 수 있는 별도의 서버 측 처리 과정에서
확인해야 한다.

### 6.3. Avoiding Over-Generalization

공통화의 범위를 지나치게 확대하면
오히려 업무 규칙이 불명확해질 수 있다.

예를 들어 수정 권한의 보유 여부와
특정 문서를 수정할 수 있는지의 판단은
반드시 동일한 문제가 아니다.

사용자가 수정 권한을 가지고 있더라도
문서의 소유권, 업무 상태 또는 관리 범위에 따라
실제 수정 가능 여부는 달라질 수 있다.

따라서 다음 두 영역을 구분해야 한다.

- 공통 판정 방식: 권한 집합 및 조합 검사
- 업무별 정책: 대상 리소스, 업무 상태 및 처리 조건

공통화는 업무 규칙을 제거하는 과정이 아니라,
반복되는 판단 방식을 일관되게 만드는 과정이다.

## 7. Separation of Concerns

### 7.1. Controller, Service and View

권한 관리 구조에서 중요하게 고려한 부분은
각 계층의 책임을 명확하게 구분하는 것이었다.

기존 전환 과정에서는 서버의 업무 처리 계층에서
권한을 검사하고, Controller는 화면에 필요한
판정 결과를 전달하며, JSP는 화면 표시 여부를
결정하도록 구조를 분리했다.

```mermaid
flowchart TD
    A[Client Request] --> B[Controller]
    B --> C[Service]
    C --> D[Authorization Policy]
    D --> E{Authorized?}
    E -->|No| F[Reject Operation]
    E -->|Yes| G[Business Logic]
    G --> H[Repository]
    G --> I[Response Model]
    I --> J[View Rendering]
```

각 계층의 역할은 다음과 같다.

| Layer | Responsibility |
|---|---|
| Controller | 요청 처리 및 화면 모델 구성 |
| Service | 업무 규칙 및 실행 권한 검증 |
| Authorization Policy | 권한 판정 기준 제공 |
| Repository | 필요한 데이터의 조회 및 저장 |
| View | 서버가 전달한 결과에 따른 화면 표시 |

이 표는 실제 프로젝트의 계층 분리 경험을
일반화한 개념적 설계 기준이다.

### 7.2. UI Control is not Access Control

화면에 수정 또는 삭제 버튼을 표시하지 않는 것은
사용자 인터페이스에 대한 제어다.

이는 사용자의 혼란을 줄이고
허용되지 않는 기능을 안내하는 데 도움이 된다.

그러나 화면 제어는 서버 측 접근통제를
대체할 수 없다.

```mermaid
flowchart TD
    A[Authorization Decision] --> B[UI Presentation]
    A --> C[Server Enforcement]
    B --> D[Show or Hide UI]
    C --> E[Allow or Reject Operation]
```

서버는 실제 업무 요청을 처리할 때
해당 사용자가 요청된 작업을 수행할 수 있는지
확인해야 한다.

화면에서 전달된 권한 플래그나
클라이언트 측 판단 결과를 서버의 권한 근거로
사용해서는 안 된다.

이러한 책임 분리는 보안뿐 아니라
View에서 복잡한 업무 조건을 제거하고,
정책의 유지보수성을 높이는 데에도 의미가 있다.

## 8. Cross-cutting Access Control

### 8.1. 반복되는 접근통제 조건

일부 업무에는 일반적인 사용자 권한 검사 외에
추가적인 접근통제 조건이 필요할 수 있다.

예를 들어 리소스의 민감도에 따른 접근 정책이나
별도 승인 절차 등이 존재할 수 있다.

이러한 조건이 여러 화면에 반복적으로
구현되어 있다면 정책 변경 시
구현 간 불일치가 발생할 가능성이 높아진다.

기존 시스템 분석 과정에서도
반복된 접근통제 로직을 공통화할 필요성을
확인했다.

### 8.2. Interceptor-based Common Processing

Spring MVC의 Interceptor를 활용하면
여러 요청에 공통적으로 적용되는
전처리 및 후처리 로직을 분리할 수 있다.

기존 프로젝트에서는 반복되는 접근통제
조건을 공통 구조로 분리하는 설계를 진행했다.

다만 해당 접근통제 인터셉터는
설계 확정 단계에 해당하며,
전체 업무 영역에 대한 적용 완료를 의미하지 않는다.

### 8.3. Architectural Reflection

Spring MVC Interceptor는 편리한 공통 처리
수단이지만, 이것만으로 모든 보안 요구사항을
충족한다고 볼 수는 없다.

Spring Framework 공식 문서에서도
Controller 경로 매핑과의 불일치 가능성 때문에
Interceptor를 유일한 보안 계층으로 사용하는
방식에 주의를 권고한다.

보안 체계를 설계할 때에는 Spring Security
또는 Servlet Filter 기반의 요청 보안과
업무 계층의 인가 검증을 함께 고려할 수 있다.

```mermaid
flowchart TD
    A[Incoming Request]
    A --> B[Request Security Layer]
    B --> C[Controller]
    C --> D[Service-level Authorization]
    D --> E[Business Operation]
```

위 구조는 기존 설계를 회고하며 정리한
일반적인 보안 아키텍처의 방향이다.

실제 프로젝트에 Spring Security 기반의
보안 체계까지 도입했다는 의미는 아니다.

## 9. Permission Lifecycle

권한 정보를 로그인 시점에 조회하고
집합 형태로 유지하는 구조에서는
권한의 생명주기도 고려할 필요가 있다.

로그인 이후 관리자가 권한을 변경하면
기존에 구성된 권한 정보와 현재의 권한 정책이
서로 달라질 수 있기 때문이다.

이를 고려한 일반적인 설계 검토 항목은 다음과 같다.

- 권한 정보의 생성 시점
- 권한 변경 사항의 반영 시점
- 세션 및 캐시의 갱신 정책
- 비활성화된 계정의 처리
- 권한 회수 이후의 접근통제
- 권한 조회 실패 시의 안전한 처리

권한 정보를 재사용하면 반복적인 DB 접근을
줄일 수 있지만, 오래된 권한 정보가 유지되는
문제를 함께 고려해야 한다.

따라서 권한 관리에서는 조회 효율성과
정책의 최신성 사이의 균형이 필요하다.

이 영역은 기존 권한 구조 개선 경험을 바탕으로
추가적으로 검토할 수 있는 설계 과제다.

## 10. Verification Strategy

### 10.1. Permission Decision Tests

권한 판정 구조의 정확성을 확인하기 위해
다음과 같은 테스트 기준을 적용할 수 있다.

| Test Case | Expected Behavior |
|---|---|
| Required permission exists | Allow |
| Required permission is absent | Deny |
| Permission order changes | Same decision |
| No permissions assigned | Deny |
| Duplicate permission entries | Same decision |
| Any required permission exists | Allow under Any policy |
| Only some required permissions exist | Deny under All policy |
| Required policy is undefined | Deny by default |

이 표는 합성 데이터를 기반으로 작성한
권장 테스트 매트릭스이며,
실제 업무시스템의 전체 테스트 결과는 아니다.

### 10.2. Layer-level Verification

권한 판정 함수가 정상적으로 동작하더라도
전체 접근통제가 정상적으로 동작한다고
단정할 수는 없다.

다음 영역의 검증이 별도로 필요하다.

| Area | Verification |
|---|---|
| Unit Test | 권한 조합 및 판정 결과 |
| Integration Test | 권한 조회와 업무 로직의 연결 |
| Resource-level Test | 대상 리소스별 접근 가능 여부 |
| Controller Test | 권한 부족 요청에 대한 응답 |
| UI Test | 권한별 기능 표시 여부 |
| Lifecycle Test | 권한 변경 및 회수의 반영 여부 |

권한 검증은 허용된 작업이 정상적으로 수행되는
경우뿐 아니라, 허용되지 않은 작업이 실제로
거부되는 경우도 확인해야 한다.

## 11. Migration and Behavioral Compatibility

레거시 시스템을 현대화하는 과정에서는
기존 업무 동작을 유지하는 것과
구조적 결함을 개선하는 것 사이에
충돌이 발생할 수 있다.

특히 권한 처리 방식의 변경은
사용자의 실제 접근 가능 범위를
변경할 수 있는 중요한 기술적 결정이다.

기존 구조를 개선하더라도
업무적으로 유지해야 할 권한 규칙과
수정해야 할 결함을 구분해야 한다.

권한의 표현 방식만 바뀌는 구조 개선과
접근 가능 범위 자체가 달라지는 정책 변경을
동일한 변경사항으로 취급해서는 안 된다.

정책 변경이 필요한 경우에는
영향 범위를 검토하고 승인 및 검증 과정을
별도로 관리해야 한다.

기존 시스템의 결함까지 그대로 유지하는 것이
기능적 동등성을 확보하는 올바른 방법은 아니다.

## 12. Lessons Learned

### 12.1. Data Structures Express Business Meaning

자료구조는 단순한 구현 수단이 아니다.

데이터가 어떤 의미를 가지며
어떤 연산을 필요로 하는지에 따라
적합한 자료구조를 선택해야 한다.

권한처럼 순서에 의존하지 않는 독립적인 값은
집합이라는 표현 방식과 자연스럽게 연결된다.

### 12.2. Centralize the Decision, Not Every Business Rule

공통화는 모든 업무를 동일한 방식으로
강제하는 것이 아니다.

판정 방식은 공통화하되
업무별 정책의 차이는 명시적으로 유지해야 한다.

### 12.3. Presentation and Enforcement Are Different

사용자 인터페이스에서 기능을 숨기는 것과
서버에서 업무 실행을 통제하는 것은
서로 다른 책임이다.

각 계층의 역할을 분리해야
일관된 접근통제 구조를 구성할 수 있다.

### 12.4. Optimization Must Preserve Correctness

데이터베이스 조회 횟수를 줄이는 작업도
기존 권한 정책의 의미를 보존해야 한다.

성능 개선이 업무 결과의 변경으로
이어지지 않도록 검증할 필요가 있다.

### 12.5. Refactoring and Policy Changes Must Be Separated

코드의 구조를 변경하는 작업과
사용자의 접근 범위를 변경하는 작업은
서로 다른 영향과 위험을 가진다.

두 변경사항을 구분하여 관리하는 것이 중요하다.

## 13. Limitations & Next Steps

기존 프로젝트에서는 권한 표현 및 판정 구조,
반복적인 권한 조회, 업무별 판정 방식의
공통화를 진행했다.

반복되는 추가 접근통제 로직의 공통화는
설계 단계로 구분된다.

향후에는 다음 영역에 대한 추가 검증과
설계 개선을 고려할 수 있다.

- 권한 변경 및 회수 정책
- 리소스 단위 인가 검증
- 권한 정책별 자동화 테스트
- 공통 보안 계층의 적용 범위 검증
- 권한 조회 및 판정 성능 측정

전체 운영환경에 대한 보안 검증 및
성능 개선 결과는 별도로 확인해야 한다.

## Conclusion

권한 관리 구조를 개선하는 과정에서
중요한 것은 새로운 자료구조를 사용하거나
조건문의 수를 줄이는 것만이 아니었다.

권한의 표현, 조회, 정책 판단 및
실제 접근통제의 책임을 이해하고,
이를 일관된 구조로 연결하는 것이 핵심이다.

결국 유지보수 가능한 권한 관리 구조는
정확한 판정 방식과 명확한 책임 분리에서
출발한다고 생각한다.

## Related Articles

- [요구사항정의서가 없는 레거시 시스템을 어떻게 분석할 것인가?](../01-system-modernization/legacy-analysis.md)
- [DBMS 전환은 왜 단순한 SQL 변환이 아닌가?](../02-database/cross-dbms-migration.md)

## References

- [Java SE 21 — Set Interface](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html)
- [Java SE 21 — HashSet](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashSet.html)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Spring Framework — MVC Interceptors](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/interceptors.html)

---

This article contains generalized engineering
experiences and independently constructed examples.

No proprietary source code, internal permission
definitions, or confidential system details are included.
