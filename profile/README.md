# Ziper

### “이 요청, 원래 계약에 포함돼 있었나요?”

**Ziper는 SI 프로젝트의 변경 요청을 계약 근거로 검토하고, 추가 공수·비용 산정부터 고객 합의와 정산까지 연결하는 AI 기반 변경 관리 서비스입니다.**

메일·회의로 들어온 요청을 항목으로 정리하고, 계약서·명세서에서 판단 근거를 찾습니다. PM은 AI 제안을 검토한 뒤 변경의 범위와 영향을 결정합니다. 결정된 내용은 제안·합의·실행·청구 이력으로 이어집니다.

> **흩어진 요청을 모으고 → AI가 근거와 영향을 정리하고 → 사람이 검토·합의하고 → 실행과 금액을 추적합니다.**

[서비스 바로가기](https://zipercent.cloud) · [Frontend](https://github.com/Weave-B2B/weave-frontend) · [Backend MSA](https://github.com/Weave-B2B/weave-msa) · [AI Agent](https://github.com/Weave-B2B/weave-ai-agent) · [Infra](https://github.com/Weave-B2B/weave-infra)

<br>

## 프로젝트 배경

프로젝트가 진행되면 최초 계약 이후에도 요청이 계속 들어옵니다. 하지만 요청, 계약 문서, 견적과 협의 내용은 서로 다른 곳에 남기 쉽습니다.

| 현장에서 겪는 문제 | Ziper에서 연결하는 정보 |
| --- | --- |
| 메일·회의에 요청이 흩어짐 | 원문·첨부·담당자·질문·답변을 요청별로 관리 |
| 계약 범위인지 판단하기 어려움 | 기준선 문서와 인용 근거를 바탕으로 범위 검토 |
| 문서가 바뀌어 과거 판단 기준이 불명확함 | 문서 버전·기준선·검토 버전·분석 이력 분리 |
| 추가 작업의 공수와 비용을 설명하기 어려움 | 직무·단가·산정 정책을 적용한 영향 검토 |
| 합의와 실제 실행·청구가 따로 관리됨 | 제안·합의 항목을 실행·검수·청구·정산에 연결 |

**하나의 변경 요청에서 “왜 이런 결정을 했는지”와 “그 결과 무엇이 달라졌는지”를 함께 확인하는 것이 목표입니다.**

<br>

## 서비스는 이렇게 사용합니다

```mermaid
flowchart LR
    A[계약 문서·기준선] --> B[변경 요청 수신]
    B --> C[AI 분석]
    C --> D[PM 검토]
    D --> E[영향 산정]
    E --> F[고객 제안·합의]
    F --> G[실행·검수·정산]
    D -->|질문·답변 반영| C
```

## 주요 기능

| 화면·영역 | 기능 |
| --- | --- |
| **프로젝트 홈·개요** | 프로젝트 검색·필터·정렬·즐겨찾기, 현재 기준선·요청 현황·확인할 일 |
| **문서·기준선** | 문서 버전·청크·검토, 기준선 구성·변경, 보관·복원 |
| **변경 요청** | 원문·첨부·메모·담당자, 요청 항목·질문·답변, 검토 버전 |
| **AI 작업** | 분석 진행·결과·근거, PM 범위 판단, 재분석·재개 |
| **산정·제안·합의** | 직무·단가 기반 산정, 검토·승인, 협의안·PDF·전달·응답 |
| **작업 일정** | 프로젝트 일정과 Jira 연동 업무 |
| **예산·정산** | 재무 기준, 실행·검수·청구서, 정산 계획·입금 확인 |
| **계정·워크스페이스** | 초대·수락·회사 선택, 프로젝트 배정·권한, 계정 연결·소유권 이전·탈퇴 |

Gmail은 요청 수집·회신에, Jira는 업무 조회에, GitHub는 개발 근거 연동에 사용합니다. 외부 연결은 프로젝트 매핑과 권한에 따라 관리합니다.

<br>

## 시스템 아키텍처

사용자 요청부터 MSA·AI 작업·데이터 저장까지의 연결 구조입니다.

```mermaid
flowchart TB
    USER[사용자] --> CF[CloudFront]
    CF --> WEB[S3 / 웹 화면]
    CF --> ALB[ALB / API 라우팅]
    subgraph EKS[EKS]
      ID[identity-service]
      PR[project-service]
      CH[change-service]
      BI[billing-service]
      API[AI API]
      WORKER[AI worker]
    end
    ALB --> ID
    ALB --> PR
    ALB --> CH
    ALB --> BI
    ID --> DB[(RDS / 서비스별 스키마)]
    PR --> DB
    CH --> DB
    BI --> DB
    PR --> S3[S3 / 문서 원본]
    PR --> Q[SQS / 요청·결과 큐]
    CH --> Q
    CH --> API
    Q --> WORKER
    WORKER --> VECTOR[(pgvector)]
    WORKER --> S3
    WORKER --> LLM[외부 AI]
```

| 서비스 | 담당 영역 |
| --- | --- |
| **identity-service** | 계정·인증·회사 구성원·프로젝트 멤버십·권한 |
| **project-service** | 프로젝트·문서·기준선·단가·일정·재무 기준 |
| **change-service** | 요청·AI 실행 조정·범위 검토·산정·제안·합의·외부 연동 |
| **billing-service** | 실행·검수·청구·정산 계획·입금 확인 |
| **AI API·worker** | 분석·문서 색인·검색·장시간 작업 처리 |

<br>

## AI: 요청을 이해하고, 근거를 검증하고, 영향을 정리합니다

AI는 **요청 구조화·계약 범위 판단·영향 산정 지원**으로 역할을 나눕니다. 오케스트레이션이 각 단계의 입력·상태·질문·재개를 조정합니다.

### 역할을 나눈 분석 파이프라인

| 구성 | 처리하는 내용 | 검토·제어 방식 |
| --- | --- | --- |
| **Agent 1 · 요청 구조화** | 원문을 요청 항목과 확인 질문으로 정리 | 구조화된 스키마로 후속 단계에 전달 |
| **Agent 2 · 계약 범위 판단** | 기준선 문서를 검색하고 범위·인용 근거 제안 | 기준선 밖 근거 제외, 인용문 검증, 근거 부족 시 판단 보류 |
| **Agent 3 · 영향 산정 지원** | 공수·일정·가격 검토와 협의 초안 지원 | 백엔드 계산 도구·검토·승인과 연결 |
| **오케스트레이션** | 분석 단계 진행, 추가 질문, 중단·재시도·재개 | 백엔드 상태·개정 번호·실행 lease로 진행 관리 |

**AI 제안과 PM 판단은 별도 데이터입니다.** 분석 완료가 최종 승인이나 고객 합의를 의미하지는 않습니다. 금액 계산도 LLM의 답변을 그대로 사용하지 않고 백엔드 정책과 계산 로직을 적용합니다.

### 문서를 근거로 사용하는 RAG

```text
PDF 원본
  ↓
Docling 구조 추출 · 필요한 페이지 전사 보완
  ↓
구조 기반 청킹 → 임베딩·pgvector 저장
  ↓
기준선 내 어휘 검색 + 벡터 검색 → RRF 순위 결합
  ↓
근거 문맥 조회 → 범위 제안 → 원문 인용 검증
```

- **문서 구조 활용:** 본문을 검색 가능한 청크로 나누고 문서·섹션 맥락을 연결합니다.
- **Hybrid 검색:** 어휘 검색으로 명시적 용어를, 벡터 검색으로 의미적 연관성을 찾습니다.
- **RRF 결합:** 두 검색의 순위를 결합해 근거 후보를 구성합니다.
- **기준선 제한:** 해당 검토에 허용된 문서·청크 범위에서 검색합니다.
- **인용 검증:** 원문과 맞지 않는 근거를 제외합니다. 근거가 남지 않으면 `unclear`로 처리합니다.

### 변경과 재실행을 고려한 상태 관리

문서 버전, 프로젝트 기준선, CR 검토 버전은 구분합니다. 기준선이 바뀌면 이전 기준을 사용한 대상 요청에 재분석 필요 상태를 연결합니다.

질문이나 사람의 검토가 필요한 지점에서는 대기하고 답변 이후 재개합니다. 일반 분석·색인 결과는 큐로 전달하고, 총괄 오케스트레이션은 단계별 상태를 백엔드에 저장합니다.

LLM과 임베딩 공급자는 별도로 구성합니다. 임베딩은 모델·차원·입력 형식별 프로필을 검사해 서로 다른 색인을 잘못 비교하지 않도록 합니다. 에이전트 평가·회귀 테스트와 임베딩 비교 도구도 관리합니다.

<br>

## Cloud: AI 서비스의 실행·배포·데이터 보호를 연결합니다

**장시간 AI 작업의 처리, 서비스 배포, 장애 확인, 고객 데이터 보호를 하나의 운영 흐름으로 연결했습니다.**

### 오래 걸리는 AI 작업과 사용자 요청을 분리합니다

- **비동기 처리:** SQS로 분석·색인 요청을 전달하고 worker가 실행합니다.
- **자원 구분:** 업무 API와 AI 작업의 배치를 나눠 자원 경합을 완화합니다.
- **실패 대응:** 재처리와 DLQ로 반복 실패 작업을 분리합니다.
- **교체 전략:** API는 준비 상태를 확인하며 교체하고, worker는 진행 중 작업의 종료 시간을 확보합니다.

### 배포부터 장애 확인까지 연결합니다

```text
CI·테스트 → ECR 이미지 → Git 배포 설정 갱신 → Argo CD → 준비 상태 확인
```

| 영역 | 기술 | 운영 목적 |
| --- | --- | --- |
| **GitOps** | ECR·Image Updater·Argo CD | 서비스별 이미지·배포 설정과 변경 이력 관리 |
| **메트릭** | Prometheus·Grafana | API·JVM·Pod·노드·AI 작업 상태 확인 |
| **로그** | Alloy·Loki | 기동·외부 호출·worker 오류 확인 |
| **트레이스** | OpenTelemetry·Tempo | 요청과 AI 처리 구간의 지연·실패 분석 |
| **복구** | DB·문서·벡터 백업 | 데이터 보존과 복구 리허설 |

### 회사·프로젝트별 접근 경계를 지킵니다

| 보호 대상 | 적용 방식 |
| --- | --- |
| **사용자 접근** | 계정 → 회사 참여 → 프로젝트 배정 → 행동 권한을 서버에서 검사 |
| **인증·세션** | 비밀번호 해시, JWT, HttpOnly 갱신 쿠키·토큰 회전 |
| **계정 연결·초대** | 기존 계정·Google 토큰·수신 이메일 검증 |
| **외부 연동 토큰** | 암호화 저장과 프로젝트별 매핑 |
| **클라우드 자격증명** | Secrets Manager·External Secrets·Pod Identity |
| **업무 데이터** | 서비스별 DB 계정·스키마, 내부 API 접근 경계 |

회사 이메일 인증과 프로젝트 권한은 별도입니다. 읽기 전용 구성원의 변경 작업은 서버에서도 제한합니다. 나가기·탈퇴 시 접근과 세션을 정리하고 기존 업무·감사 이력은 보존합니다.

### 외부 AI에 보내기 전 민감정보를 검사합니다

**정규식·프로젝트 사전·한국어 NER**를 조합해 전화번호·이메일·이름·조직 등을 탐지합니다.

```text
보호 대상 입력 → 민감정보 탐지 → 마스킹 사본 검증 → 외부 AI
                                     └→ 인증·검사 실패 시 전송 보류
```

- **내부 NER 보호:** mTLS와 네트워크 정책으로 연결·통신 범위를 관리합니다.
- **오류 기록 보호:** 관련 오류 처리에는 고객 원문 대신 코드·상태를 남깁니다.
- **노출 검사:** 로그·트레이스에 합성 원문 표식이 남지 않는지 테스트합니다.

> 현재 보호 적용 범위는 메일 분류와 승인된 일부 분석 경로입니다. 모든 AI 입력에 일괄 적용된 것은 아닙니다.

### 사용한 AWS 서비스

| AWS 서비스 | 적용 영역 | 역할 |
| --- | --- | --- |
| **CloudFront · S3** | 웹 화면 제공 | 프론트 정적 파일을 저장하고 사용자에게 전달 |
| **ALB · EKS** | API·애플리케이션 실행 | 요청을 담당 MSA로 연결하고 서비스·AI worker 실행 |
| **RDS for PostgreSQL** | 업무 데이터 | 서비스별 계정·스키마로 데이터 접근 경계 관리 |
| **S3** | 문서·관측 데이터 | 계약 문서 원본과 로그·트레이스 저장소 |
| **SQS** | AI 비동기 작업 | 색인·분석 요청과 결과 전달, 재처리·DLQ |
| **ECR** | 배포 이미지 | 서비스별 컨테이너 이미지를 저장하고 GitOps 배포에 연결 |
| **Secrets Manager · EKS Pod Identity** | 자격증명·권한 | 비밀값을 분리하고 워크로드별 AWS 접근 권한 연결 |
| **SES** | 서비스 메일 | 초대·인증번호·비밀번호 재설정 안내 발송 |
| **CloudWatch** | AWS 리소스 관측 | RDS·Bedrock 등 관리형 리소스 메트릭을 Grafana에 연결 |

웹 제공·업무 처리·AI 작업을 분리하고, 저장소·메시징·권한·관측에 AWS 관리형 서비스를 조합했습니다.


<br>

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React 19, TypeScript, Vite |
| Backend | Java 25, Spring Boot 3.5.6, Spring Security, JPA, Flyway |
| AI | Python, FastAPI, Pydantic, Docling, LLM·임베딩 공급자 연동 |
| 데이터·메시징 | PostgreSQL, pgvector, S3, SQS |
| 배포 | Docker, EKS, ECR, RDS, CloudFront, Argo CD |
| 메일 | AWS SES |
| 관측 | OpenTelemetry, Prometheus, Grafana, Loki, Tempo, Alloy |

<br>

## 저장소

| 저장소 | 내용 |
| --- | --- |
| [weave-frontend](https://github.com/Weave-B2B/weave-frontend) | 화면과 사용자 흐름 |
| [weave-msa](https://github.com/Weave-B2B/weave-msa) | 백엔드 서비스와 API 계약 |
| [weave-ai-agent](https://github.com/Weave-B2B/weave-ai-agent) | AI 분석·오케스트레이션·색인·검색 |
| [weave-infra](https://github.com/Weave-B2B/weave-infra) | AWS·Kubernetes·배포·관측·데이터 보호 |

<details>
<summary>AI·백엔드 구현 더 보기</summary>

- [Hybrid 검색·RRF](https://github.com/Weave-B2B/weave-ai-agent/blob/dev/app/tools/doc_tools.py)
- [인용 검증 가드](https://github.com/Weave-B2B/weave-ai-agent/blob/dev/app/agents/agent2/guards.py)
- [임베딩 프로필·벡터 저장소](https://github.com/Weave-B2B/weave-ai-agent/blob/dev/app/kb/vector_store.py)
- [서비스 간 호출 계약](https://github.com/Weave-B2B/weave-msa/blob/dev/docs/contracts/service-calls.md)

</details>

<br>

## 팀 · Weave

| 이름 | GitHub | 담당 |
| --- | --- | --- |
| 임종석 | [@JS-designer00](https://github.com/JS-designer00) | Product Design |
| 신수민 | [@tlstnals5213-dotcom](https://github.com/tlstnals5213-dotcom) | Product Design |
| 선승규 | [@AD-SKS](https://github.com/AD-SKS) | Generative AI |
| 고수연 | [@KoSuyeon](https://github.com/KoSuyeon) | Generative AI |
| 임기민 | [@kiminlim](https://github.com/kiminlim) | Generative AI |
| 이석현 | [@seokhyeon2356](https://github.com/seokhyeon2356) | Cloud Native |
| 김태민 | [@ki33i](https://github.com/ki33i) | Cloud Native  |
| 남서현 | [@DOOYEE0709](https://github.com/DOOYEE0709) | Cloud Native |
| 박윤희 | [@oxlhee-yunhee](https://github.com/oxlhee-yunhee) | Cloud Native |
| 최은기 | [@ssale1](https://github.com/ssale1) | Cloud Native |

---

코드·구성 기준: **2026-12-21 각 저장소의 dev**. 코드·저장소에는 기존 프로젝트명 Weave를 사용합니다.
