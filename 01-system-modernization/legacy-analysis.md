# 요구사항정의서가 없는 레거시 시스템을 어떻게 분석할 것인가?

Analyzing a Legacy System Without a Requirements Specification

| Category | Information |
|---|---|
| Area | System Modernization |
| Stack | Classic ASP, Java, Spring MVC, MyBatis |
| Role | 전환 개발 실무 단독 담당 |
| Status | Migration in Progress |

## Summary

요구사항정의서가 없는 레거시 업무시스템의
프레임워크 전환을 담당했다.

기존 화면과 소스, 데이터 구조를 역분석하여
전환 요구사항을 도출하고, 이를 신규 시스템의
화면설계 및 개발 기준으로 연결했다.

## 1. Problem

기존 시스템은 오랜 기간 기능이 추가되고
변경되면서 실제 업무 동작과 남아 있는
문서 사이에 차이가 있었다.

소스에는 유사한 이름의 파일과 중복 구현,
현재 사용 여부가 불명확한 기능이 존재했다.

기존 코드를 그대로 전환하기 전에
무엇을 이관해야 하는지부터 판단해야 했다.

## 2. Investigation & Decision

초기에는 소스에 나타나는 특정 코드 패턴을
기준으로 기능별 분석 범위를 산정했다.

그러나 해당 패턴이 모든 기능에서
일관되게 사용되지 않아 일부 업무의
분석 범위가 과소 산정되는 문제가 있었다.

자동 분석 결과를 그대로 받아들이지 않고,
실제 메뉴 구조와 소스의 참조 관계를 중심으로
분석 기준을 변경했다.

분석 과정은 다음과 같이 정리했다.

| Analysis | Purpose |
|---|---|
| AS-IS Inventory | 화면·기능·소스·데이터 관계 파악 |
| Gap Analysis | 기존 구조와 신규 표준 모델 비교 |
| Dependency Analysis | 외부 연계·배치·컴포넌트 확인 |
| Responsibility Mapping | 신규 아키텍처의 계층별 책임 정의 |

기능분해도에 나타나지 않는 외부 의존성은
별도 조사 대상으로 구분하고,
사용 여부가 불명확한 기능은
이관 및 폐기 검토 대상으로 분류했다.

## 3. Architecture Transition

전환 과정에서 기존 업무 동작은 유지하되
구현 구조를 개선하는 것을 기준으로 삼았다.

기존 ASP에 혼재되어 있던 책임을
다음과 같이 재배치했다.

```mermaid
flowchart LR
    A[Legacy ASP] --> B[Controller]
    A --> C[Service]
    A --> D[Mapper]
    A --> E[View]
    A --> F[Common Components]
```

요청 처리, 업무 규칙, 데이터 접근,
화면 표시 및 공통 기능을 분리하고
신규 기능에서도 동일한 구조를
사용할 수 있도록 개발 기준을 정리했다.

업무 결과 자체가 달라지는 변경은
단순한 구조 개선과 구분하여
별도 협의 대상으로 관리했다.

## 4. Result

- 기능 및 데이터 구조의 역분석을 통해
  전환 범위와 개발 기준 마련
- 화면설계 및 기획서 50장 작성
- PM·PL 대상 설계 발표 및 피드백 반영
- 분석 결과를 신규 패키지 구조와
  업무 기능 구현 기준으로 연결

화면설계 산출물과 개발 기준을 바탕으로
후속 기능 전환을 진행했다.

전체 시스템의 운영 전환이 완료되었다는
의미는 아니다.

## 5. Retrospective

자동 분석의 정확도는 분석 도구뿐 아니라
분석 기준의 적절성에도 영향을 받는다.

레거시 전환에서는 코드의 구조를 이해하는 것과
실제로 유지해야 하는 업무 동작을 파악하는 것이
함께 이루어져야 한다.

## Related Article

[DBMS 전환은 왜 단순한 SQL 변환이 아닌가?](../02-database/cross-dbms-migration.md)

---

Examples and diagrams are generalized.
