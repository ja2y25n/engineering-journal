# AI와 함께 개발할 때 개발자는 무엇을 통제해야 하는가?

Beyond Code Generation: AI-assisted Software Engineering

| Category | Information |
|---|---|
| Area | AI Engineering |
| Context | Legacy System Modernization |
| Status | Applied Practices & QA Prototype |

## Summary

레거시 시스템 전환 과정에서 AI를
소스 분석, 구현 및 오류 진단에 활용했다.

개별적인 코드 생성 요청만으로는
기존 시스템의 업무 규칙과 개발 구조를
일관되게 유지하기 어려웠다.

이를 개선하기 위해 프로젝트별 공동개발 지침,
별도의 검증 기준 및 반복 작업을 지원하는
QA 자동화 구조를 구성했다.

## 1. Problem

AI 협업 개발 과정에서 다음과 같은
유형의 문제를 경험했다.

- 실제 DB 구조와 SQL의 불일치
- 업무 식별자의 의미 혼동
- 기존 공통 구현과 다른 개발 방식
- 화면 경로와 서버 매핑의 불일치
- 정적 검사와 실제 기능 검증의 혼동

개별 오류를 수정하는 것만으로는
다른 업무 기능을 개발할 때
유사한 문제가 반복될 수 있었다.

## 2. Context Management

프로젝트 단위의 개발 기준을 정리하고
AI가 구현 과정에서 참조해야 하는
정보와 제약조건을 명시했다.

| Context | Development Rule |
|---|---|
| Legacy Source | 기존 업무 동작 확인 |
| Database DDL | 실제 테이블 및 컬럼 확인 |
| Existing Code | 정상 구현 패턴 우선 참조 |
| Common Components | 적절한 기존 기능 재사용 |
| Business Rules | 근거 없는 업무 로직 생성 제한 |
| Known Issues | 기존 오류 및 금지 패턴 반영 |

특히 SQL을 작성하기 전에 실제 DDL을 확인하고,
기존 프로젝트의 구현 구조를 먼저 참조하도록
개발 지침을 구성했다.

확인되지 않은 사항은 임의로 구현하기보다
추가 검토 대상으로 분리했다.

개발 과정에서 확인된 오류 유형은
후속 작업의 금지 규칙 또는 검증 항목으로
다시 반영했다.

## 3. Implementation & Verification

구현 결과의 생성과 검증 완료를
서로 다른 상태로 관리했다.

```mermaid
flowchart LR
    A[Analyze] --> B[Implement]
    B --> C[Review]
    C --> D[Verify]
    D --> E[Refine Rules]
    E --> A
```

검증 과정에서는 다음 항목을 구분했다.

- 소스 구조 및 문법 확인
- 빌드와 실행환경 확인
- 실제 DB 구조 및 데이터 매핑 확인
- 업무 기능과 권한별 동작 확인
- 대상 환경에서의 통합 검증

정적 분석이나 AI의 자체 리뷰에
성공했다는 사실만으로 실제 업무 기능이
정상적으로 동작한다고 판단하지 않았다.

환경 제약으로 확인하지 못한 항목은
미검증 상태로 관리했다.

## 4. From Development Rules to QA Automation

업무별 검증과 오류 확인을 반복하면서
검증 범위의 추출, 수정안 검토,
변경 관리 및 결과 보고를 지원하는
QA Toolkit을 AI와 협업하여 구성했다.

기존 도구에는 다음 기능이 포함되었다.

- 소스 구조 및 테스트 후보 분석
- 테스트 실행 도구와의 연결
- 외부 연계 Mock 검증
- 규칙 및 AI 기반 오류 진단
- 수정안 검토와 승인 기반 변경
- 변경 파일 비교, 해시 확인 및 백업
- 검증 결과 보고

이 과정에서 AI가 수정안을 제안하는 단계와
실제 변경을 허용하는 단계를 분리했다.

기존 도구의 핵심 설계 경험은
독립적인 합성 데이터 기반 시제품인
MigrationGuard로 이어졌다.

MigrationGuard MVP는 기존 업무용 도구의
전체 기능을 구현한 완성 제품이 아니다.

## 5. Results & Limitations

공동개발 과정에서 개별 오류를 해결하는 방식에
프로젝트별 개발 지침과 검증 기준을 결합했다.

QA Toolkit의 기능과 별도로,
독립적인 검토 환경에서 일부 Mock 계약과
검사 정의 파싱 및 보고서 생성의
동작이 확인되었다.

실제 외부 시스템 연계와 전체 업무환경의
통합 검증은 추가 확인이 필요한 영역이다.

개발시간 절감률과 생산성 개선율은
별도로 측정하지 않았다.

AI는 분석과 구현 및 반복 작업을 지원하지만
업무 규칙의 확정, 변경 승인,
검증 결과에 대한 최종 판단은
개발자의 책임으로 유지했다.

> Automate repetitive work, not accountability.

## Related Project

MigrationGuard — Offline Migration QA Workbench

독립적인 합성 데이터 기반 마이그레이션
검증 및 변경 관리 시제품.

---

Implementation status and verification scope
are distinguished where relevant.
