## 7/06 (월)

### Self-Review — 1주차 피드백
- 실질적으로 바뀔 수 있는 action에 대해 회고를 작성하자.
- 실무적 관점, Context와 함께 상황에 맞는 Solution을 찾아나가자.
- EDA에 대한 새로운 시각 : 데이터를 짧게 살펴보며, 필요한 / 쓸모없는 데이터를 수집 / 폐기하는 과정.
- 항상 Silent Failure을 경계하자. (Data는 내가 원하는 대로 돌아가지 않아!)

### 2주차 직무 교육
- Task Parallelism vs Data Parallelism
- Prototyping : "누구"의 "어떤" 문제를 해결할 수 있는지 검증

### Weekly Mission
- Python의 참조 카운팅을 통한 메모리 관리 → GIL → Multiprocessing Package 등장
- 주요 클래스 : Process, Pool / Queue, Pipe / Value, Manager / Lock, Semaphore

### KPT 회고
**Keep**
- 과제를 수행하기에 앞서 해당 내용에 대해 사전 조사 및 공식 라이브러리를 읽음.

**Problem**
- 일정관리 측면에서 Time Boxing을 잘하자. (라이브러리를 읽다가 본 과제를 못하면 안 되니…) → 과제에 대한 사전 이해 시간 Max를 1시간으로. (금일 약 3시간 소요)

**Try**
- 이론보다, Mistake에서 많은 것을 얻어가자.

---

## 7/07 (화)

### Self-Review
**W2 M1 ~ M4 : Multiprocessing**
- data class 사용에 대해 고민해보자. (확장성 고려)
- 공유자원 Queue에 대해서 동시에 task를 넣고 뺄려면 어떻게 해야 할까?
- `start()` 후 `join()` 전에 queue에서 task를 get 해야 하는 이유.

**W2 M5 : Sementic Analysis**
- Text 데이터의 특성 및 전처리 방식
- 감성 분석 3가지 기법
- Beautiful Soup vs Selenium vs Scrapy

### KPT 회고
**Keep**
- ETL 과정을 한 번에 코딩하는 것이 아니라, 각각의 단계별로 구현하며 검증을 반복했다.

**Problem**
- 주제를 구체화하는 것이 아닌, 주제를 선정하는 데 필요 이상의 시간을 소모했다. 후보군 → 필터링 → 평가 → 최종 선택. (중요하고 긴급한 일이 무엇인지 잘 판단해서 우선순위에 맞게 수행하자.)

**Try**
- 공유 colab에 작성하기보다, PR을 통해 협업하고 결과물을 jupyter notebook으로 변환하는 게 좋았을까?

---

## 7/08 (수)

### Self-Review
**Data Architecture**
- 자연키 vs 대리키. 우리는 언제 대리키를 사용해야 할까? UUID를 사용하는 이유는?
- 언제 보조 식별자를 사용하는가? 복합 PK 사용 시와의 차이점은?
- 비정규화와 반정규화의 차이점은?
- 키가 아닌 속성이 키를 결정하는 이행 종속이 있다면?
- 서브타입 : 테이블 구성 3가지 전략 (Roll-Up, Roll-Down, Hacksaw)
- `CREATE DATABASE` 실행 시 물리적으로 무슨 일이 발생할까?

**W2 M5**
- scrapy version 간 함수 차이점 `async start` vs `start_request`
- `.py` 환경과 달리 `.ipynb`에서 갖는 환경의 차이점 → `nest_asyncio.apply()`를 통한 루프 충돌 방지
- 로그에 대한 노출 설정 → INFO

**W2 M6**
- user data 활용 EC2 생성
- ECR (Elastic Container Registry) 활용해서 EC2에 이미지 배포하기
- MFA 통해 AWS CLI 연결하기 (Access Key) : AWS Configure, Credential, STS 임시 자격 증명, SCP (Service Control Policy)
- 로컬 / Docker / EC2 환경 확인 (AMD vs ARM)

### KPT 회고
**Keep**
- Claude에게 질의하며 에러를 해결하고 나서, 나만의 언어로 다시 정리하며 나의 것으로 만들기.

**Problem**
- jupyter notebook 2개 중 한 개만 확인하고, 이미지 빌드 → (실행 안 됨) → 로컬 실행 확인 후 EC2 배포 → (아키텍처 충돌).
- 위와 같은 문제를 마주하지 않기 위해, 중간중간 단계별로 검증을 꼼꼼히 하자. 전체 그림을 그리고 각 포인트 간 확인해야 할 부분들을 적어보자.

**Try**
- 도커 이미지 최적화 후, ECR에서 새로운 버전의 이미지를 풀 받아서 재배포하기.

---
## 7/09 (목)

### Self-Review
**W2 M4**
- Try문 안에 많은 코드가 있으면 안된다. 어디서 발생할 어떤 에러를 처리하고 싶은지를 명확히 하자.
**W2 M5**
- ETL Pipeline을 위한 데이터 샘플링도 중요하지만, 수집 단계에서 어떤 데이터를 수집할지 샘플링하는것도 중요하다! (배송 잘 받았습니다. 와 같이 영양가 없는 리뷰는 제외)
- Data를 믿지 말자! 앞으로 계속 이렇게 수집될 수 있는지, 신뢰할 수 있는 품질인지 항상 의심하자.
- 왜 해당 기술을 사용했는지에 대한 선정 이유를 명확히 하자. (진행하는 프로젝트와 연관하여)
- 해당 기술이 왜 등장했는지, 그 배경을 알아야 잘 사용할 수 있다.
- 소셜 데이터 PR이슈란?

### KPT 회고
**Keep**
- 내가 속한 팀 외에 다른 팀의 피드백도 모두 경청하자!

**Problem**
- 연습장이라고 생각하지 말고, 항상 상용화 가능한 제품을 만든다는 생각으로. 실무적인 관점에서 접근하자. 

**Try**
- 노션에 학습 정리하는것 외에, 질문 형식으로 추가 정리해보자.

## 7/10 (금)

### Self-Review
**직무 밋업**
- DA : 정합성과 신뢰성이 확보된 기준정보로 데이터 기반의 의사결정이 가능하도록 하자! (모든것에 진심)
- DE : 왜 이 기술을 썼는지 잘 알고 사용하자! (k8s, 영어 공부하자!)
**스쿼드**
- 팀 스쿼드 전에 주간 내용을 남에게 설명할 수 있을 만큼. 정리하고 내것으로 만들자.

### KPT 회고
**Keep**
- 의사결정 진행 과정에 대해서 항상 문서화 하자.

**Problem**
- 주간으로 정리하려고 하기보다, 일간으로 정리하고 주간으론 별도로 하자!

**Try**