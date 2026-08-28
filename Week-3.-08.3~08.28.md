## 8/3 (월)
## Self-Review
### 4주차 직무 교육 - Optimizing Spark Jobs
-  Salting : 절대값 가지고 짜르기 위해서는 작은것의 대략적 size를 알아야 가능.
- Checkpoint : 해당 RDD를 다른 곳에서 많이 사용하거나 할때, data lineage를 의도적으로 끊을 수 있음.
### KPT 회고
**Keep**
- 이전 주에서 Spark 미션 수행간, 최적화까지 고려하여 잘 작성했다. 항상 deep하게 파고 들자.
**Problem**
- 
**Try**
- 
---
## 8/4 (화)
## Self-Review
### KPT 회고
**Keep**
- 파이프라인 작성간 Data Set을 명확히 표시하고, 데이터 흐름을 시각화했다.
**Problem**
- 데이터 파이프라인 / 아키텍쳐에 대해서 작성을 할 때에도, 누구의 어떤 문제를 해결하는지 명확히 보여야 한다.
**Try**
- 
---
## 8/5 (수)
## Self-Review
### Airflow
- Dag Processor 및 api-server등 바뀐 component 구조에 대해 이해.
- Data Asset 개념 및 Task Flow에 대해 이해.
### KPT 회고
**Keep**
- Airflow 2.x와 비교하며 3.x에서의 변화점에 대해 인지할 수 있었다. 라이브러리의 새로운 버전 사용관 이전 버전과 비교하며 공부하자.
**Problem**
- 기술에 대한 사용에서 끝내지 않고, 운영단계까지 직접 경험해볼 수 있도록 하자. 
**Try**
- 
---
## 8/6 (목)
## Self-Review
### 
- 프로젝트 전체 Architecture에 대한 이해, 각 기술의 사용이 타당한지, ELT라면 DBT를 도입하는건 어떤지, 고민해보자.
### KPT 회고
**Keep**
- 
**Problem**
- AWS EC2, RDS외에 VPC와 같은 네트워크 측면의 infra에 대해서도 고민해보자.
**Try**
- 
---
## 8/7 (금)
## Self-Review
### 프로젝트 기획
- 팀 프로젝트 주제 확정 : 내비게이션에 경로별 승차감 점수를 제공하는 API. NYC TLC 메인 + 도로망/날씨 데이터 조합.
- 파이프라인 핵심 가치를 최신성과 가용성으로 정의.
### KPT 회고
**Keep**
- 기술이 아니라 "누구의 어떤 문제를 푸는지"에서 출발해서 주제를 잡았다.
**Problem**
- 
**Try**
- 
---
## 8/10 (월)
## Self-Review
### Architecture 설계
- Medallion(Bronze/Silver/Gold) 기반 전체 아키텍처 설계. Kafka + Spark Structured Streaming + EMR Serverless + Airflow 3.x + PostgreSQL + FastAPI 스택 확정.
### KPT 회고
**Keep**
- 주요 기술 선택을 ADR로 남기기 시작했다. 대안과 탈락 이유까지 같이 기록하자.
**Problem**
- 
**Try**
- 
---
## 8/11 (화)
## Self-Review
### 수집 - Producer
- TLC trip record 기반 10Hz 차량 센서 이벤트 시뮬레이션 producer 구현, Kafka 적재.
### KPT 회고
**Keep**
- 스키마(데이터 계약)를 먼저 문서로 고정하고 구현에 들어갔다.
**Problem**
- 
**Try**
- 
---
## 8/12 (수)
## Self-Review
### 수집 - Structured Streaming
- Kafka → S3 Bronze 적재 구현. 시간 기반 trigger로 인해 small files 문제 발생(시간당 3,545개).
### KPT 회고
**Keep**
- 
**Problem**
- 처리량 실측 없이 trigger 주기를 감으로 정했다가 small files가 터졌다. 수치부터 재고 결정하자.
**Try**
- 
---
## 8/13 (목)
## Self-Review
### Small Files 해결
- trigger를 offset 기반으로 변경. 시간당 파일 수 3,545 → 20 이하.
- checkpoint / offset 관리 동작 이해.
### KPT 회고
**Keep**
- 문제를 "파일 수"라는 지표로 정의하고 개선 전/후를 측정해서 남겼다.
**Problem**
- 
**Try**
- 
---
## 8/14 (금)
## Self-Review
### EMR Serverless 셋업
- EMR Serverless 환경 구성. driver/executor Python 3.9 vs 3.12 듀얼 인터프리터 문제(#360, #368) → conf 4개로 해결.
### KPT 회고
**Keep**
- 환경 이슈도 재현 조건까지 issue로 기록해뒀다.
**Problem**
- 로컬과 배포 환경 차이 검증이 늦었다. 배포 환경 확인을 앞당기자.
**Try**
- 
---
## 8/17 (월)
## Self-Review
### Spatial Join 설계
- map matching은 equi-join이 아니라 기본 join 전략이 안 먹힘. H3로 equi-join으로 환원 + STRtree 정밀 매칭 구조로 설계.
- 도심 밀집으로 인한 구조적 skew는 hot cell salting으로 대응.
### KPT 회고
**Keep**
- 교육 때 배운 salting을 실제 데이터 특성(도심 skew)에 연결해서 적용했다.
**Problem**
- 
**Try**
- 
---
## 8/18 (화)
## Self-Review
### Spatial Join 구현
- broadcast + STRtree + mapInPandas로 shuffle 없는 매칭 구현.
- broadcast 가능 여부는 threshold 감이 아니라 payload 크기(pickle.dumps) 실측 로깅으로 판단.
### KPT 회고
**Keep**
- "될 것 같다"가 아니라 측정값으로 결정했다.
**Problem**
- 
**Try**
- 
---
## 8/19 (수)
## Self-Review
### Gold / Serving 설계
- 168h Standard Gold + 날씨 반영 Current Gold 2계층 모델, snapshot 기반 swap.
- Serving은 3단계 fallback(날씨 보정 → 기본 점수 → 모집단 평균)으로 어떤 상황에도 응답하도록 설계.
### KPT 회고
**Keep**
- 가용성이라는 핵심 가치가 갱신/서빙 계층 분리와 fallback 설계로 그대로 이어졌다.
**Problem**
- 
**Try**
- 
---
## 8/20 (목)
## Self-Review
### Airflow DAG 설계
- current 테이블 stale-overwrite race 발견 → DAG 3개 분리로 구조적으로 제거.
- Asset/outlet 동작 및 ShortCircuit + EmptyOperator 함정 확인.
### KPT 회고
**Keep**
- race를 "운 좋게 안 터지는 상태"로 두지 않고 구조로 없앴다.
**Problem**
- max_active_runs / pool 같은 운영 설정에 대한 이해가 아직 얕다. 운영단계까지 직접 경험하자.
**Try**
- 
---
## 8/21 (금)
## Self-Review
### Data Quality
- GX on Spark 적용. layer별로 검증 depth를 다르게 가져감. rule 37 → 13으로 정리.
- quarantine + current 테이블 circuit breaker(격리율 25%) 적용.
### KPT 회고
**Keep**
- 품질 체크를 "많이"가 아니라 layer 목적에 맞게 덜어냈다.
**Problem**
- 
**Try**
- 
---
## 8/24 (월)
## Self-Review
### 운영 안정화
- EMR 실패 4건 분석 → resource profile 3종(default/heavy/audit) 분리.
- Spark UI에서 executor starvation 확인(driver 06:01 / executor 06:11) → pool 설계 근거 확보.
### KPT 회고
**Keep**
- 장애를 로그/스크린샷 증거로 남겨서 설계 결정의 근거로 썼다.
**Problem**
- 
**Try**
- 
---
## 8/25 (화)
## Self-Review
### Baseline 측정 & 장애 분석
- E2E baseline 45m 33s 측정.
- 실패 배치 원인 분리 : 09시는 입력 0건, 12시는 외부 종료(timeout 추정). empty result guard 정상 동작 확인.
- audit DAG 리뷰 : trigger_rule, credential 노출(#292), execution_timeout 미설정.
### KPT 회고
**Keep**
- 실패를 "로직 오류 vs 외부 종료"로 나눠서 분석했다.
**Problem**
- 알면서 미뤄둔 설정(execution_timeout 등)이 쌓이고 있다.
**Try**
- 
---
## 8/26 (수)
## Self-Review
### Spark Job 최적화
- 중복 Action 제거(24.3s), mapInPandas passthrough로 불필요 join/shuffle 제거.
- persist()가 AQE coalescing을 깨서 task 188 → 807 되는 것 확인 → broadcast crossJoin으로 lineage 유지.
- E2E 45:33 → 14:21. 단, freshness의 지배 항은 파이프라인이 아니라 시간 경계 대기 60분.
### KPT 회고
**Keep**
- 개선을 시간뿐 아니라 physical plan(ReusedExchange 유무)으로 검증했다.
**Problem**
- 
**Try**
- 
---
## 8/27 (목)
## Self-Review
### 발표 준비
- "데이터 특성에 따른 의사결정"을 축으로 발표 스크립트/슬라이드 정리. 예상 질문 100선, ERD 정리.
- 숫자 근거 재검증 : 50GB 라벨 vs 실측 62GB, baseline에 실패 run 포함 여부 등.
### KPT 회고
**Keep**
- 알려진 한계를 숨기지 않고 선제적으로 공개하는 방향으로 잡았다.
**Problem**
- 리허설에서 핵심 숫자가 흔들렸다 → 발표 전 숫자 치트시트로 보완.
**Try**
- 
---
## 8/28 (금)
## Self-Review
### 최종 발표 & 기술 면접
- 핵심 숫자 치트시트로 최종 리허설 후 발표 및 기술 면접 진행.
### KPT 회고
**Keep**
- 모든 결정을 ADR/issue로 남겨온 것이 면접 방어의 자산이 됐다.
**Problem**
- 검증 전 숫자를 자료에 먼저 박아두면 나중에 실측과 어긋난다. 처음부터 측정값 기준으로 쓰자.
**Try**
- 다음 프로젝트에서는 freshness 같은 핵심 지표의 계측(metric)을 설계 단계부터 넣자.
---