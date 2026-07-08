## 2026.07.01(수)
### Keep
- 노션에 꾸준히 기록하자.
### Problem
- 쉬는시간/붕 뜨는 시간에 더욱 생산적인 일을 하자.
### Try
- Mission을 클리어한것에서 멈추지 말고, 더 어려운 부분을 try하거나 추가적인 자료를 찾아보자.

---
## 2026.07.02(목)
### Keep
- ERD를 손으로 직접 그리며 더 많은 고민을 할 수 있었다. 
- 개념적 -> 논리적 -> 물리적 모델링을 잘 수행하자.
### Problem
- 서브 타입, 관계 속성, 교차 엔티디등 생소한 개념에 대해서 추가로 학습하자.
### Try
- Chen 표기법을 통해 그린 ERD를 더 나아가 Crow's foot 표기법으로 그려보자.

---
## 2026.07.03(금)
### Keep
- ETL 파이프라인 구현간 log를 단계별로 남긴것. -> 추후 장애시 어느 지점에서 발생했는지 예측 가능.
- run_pipe() 구현을 통해 전체 Extract -> Transform -> Load의 단계 (함수 호출)이 가시적으로 보이도록 설계.
- __main__ 진입점을 통해 단일 파일 실행간 편의성 제공.

### Problem
- Korea, South Korea와 같이 Scraping 과정중 한 국가를 다르게 표시하는 경우가 발생 -> 국가에 걸려있는 <a> link를 기반으로 정규식 처리 후 맵핑
- BeautifulSoup 처음 사용 -> 신규 학습하여 사용함. (기존에 사용하는 Scrapy와의 차이점에 대해 생각해보자.)
- 미션 1을 완수했지만, 요구사항을 해결하는데 급급해 데이터의 본질을 알지 못했다. <br/>
    -> 코드를 작성하기 전, 해당 데이터를 분석하는 목적이 무엇이고 기대하는 인사이트, 데이터에 대한 이해를 우선적으로 하자! <br/>
    -> mtcars : 1974년 Motor Trend에서 발행한 자동차 모델들의 연비 및 성능 관련 특성을 기록한 데이터셋. (자동차 도메인 관련 데이터 이해도 향상됨) <br/>

### Try
- etl_project_gdp.py에 대해 클래스 설계 및 파일 분리에 대해 고민해보자.
- log()가 아닌 logging library를 활용한 로그 작성을 시도해보자.
- 국가별 GDP를 어떻게 저장할것인지에 대해 ERD를 그려보자.

### Insight

```sql
SELECT CustomerID, CustomerName AS "Customer Name"
INTO CustomersBSP
FROM Customers
WHERE CustomerName LIKE '[bsp]%';
```

---

# 2026.07.06(월)
## Self - Review
### 1주차 피드백
- 실질적으로 바뀔 수 있는 action에 대해 회고를 작성하자.
- 실무적 관점, Context와 함께 상황에 맞는 Solution을 찾아나가자.
- EDA에 대한 새로운 시각 : 데이터를 짧게 살펴보며, 필요한/쓸모없는 데이터를 수집/폐기하는 과정
- 항상 Silent Failure을 경계하자. (Data는 내가 원하는대로 돌아가지 않아!)
### 2주차 직무 교육
- Task Parallelism vs Data Parallelism
- Prototyping : "누구"의 "어떤" 문제를 해결할 수 있는지 검증 
### Weekly Mission
- Python의 참조 카운팅을 통한 메모리 관리 -> GIL -> Multiprocessing Package 등장
- 주요 클래스 : Process, Pool / Queue, Pipe / Value, Manager / Lock, Semaphore

## KPT 회고
### Keep
- 과제를 수행하기에 앞서 해당 내용에 대해 사전 조사 및 공식 라이브러리를 읽음.
### Problem
- 일정관리 측면에서 Time Boxing을 잘하자. (라이브러리를 읽다가 본 과제를 못하면 안되니..)
   => 과제에 대한 사전 이해 시간 Max를 1시간으로. (금일 약 3시간 소요)
### Try
- 이론보다, Mistake에서 많은 것을 얻어가자.

# 2026.07.07(화)
## Self - Review
### W2 M1 ~ M4 : Multiprocessing
- data class 사용에 대해 고민해보자. (확장성 고려)
- 공유자원 Queue에 대해서 동시에 task를 넣고 뺄려면 어떻게 해야 할까?
- start()후 join()전에 queue에서 task를 get 해야하는 이유.

### W2 M5 : Sementic Analysis
- Text 데이터의 특성 및 전처리 방식 
- 감성 분석 3가지 기법
- Beautiful Soup vs Selenium vs Scrapy
## KPT 회고
### Keep
- ETL 과정을 한번에 코딩하는 것이 아니라, 각각의 단계별로 구현하며 검증을 반복했다.
### Problem
- 주제를 구체화하는 것이 아닌, 주제를 선정하는데 필요 이상의 시간을 소모했다. 후보군 -> 필터링 -> 평가 -> 최종 선택. (중요하고 긴급한 일이 무엇인지 잘 판단해서 우선순위에 맞게 수행하자.)
### Try
- 공유 colab에 작성하기보다, pr을 통해 협업하고 결과물을 jupyter notebook으로 변환하는게 좋았을까?
# 2026.07.08(수)
## Self - Review
### Data Architecture
- 자연키 vs 대리키. 우리는 언제 대리키를 사용해야 할까? UUID를 사용하는 이유는?
- 언제 보조 식별자를 사용하는가? 복합 pk 사용시와의 차이점은?
- 비정규화와 반정규화의 차이점은?
- 키가 아닌 속성이 키를 결정하는 이행 종속이 있다면?
- 서브타입 : 테이블 구성 3가지 전략 (Roll-Up, Roll-Down, Hacksaw)
- CREATE DATABASE 실행시 물리적으로 무슨 일이 발생할까?
### W2 M5
- scrapy version간 함수 차이점 async start vs start_request
- .py환경과 달리 .iypnb에서 같는 환경의 차이점 -> nest_asyncio.apply()를 통한 루프 충돌 방지
- 로그에 대한 노출 설정 -> INFO

### W2 M6
- user data 활용 EC2 생성
- ECR (Elastic Container Registry) 활용해서 EC2에 이미지 배포하기
- MFA 통해 AWS CLI 연결하기(Access Key) : AWS Configure, Credential, STS 임시 자격 증명, SCP(Service Control Policy)
- 로컬/Docker/EC2 환경 확인 (AMD vs ARM)
## KPT 회고
### Keep
- Claude에게 질의하며 에러를 해결하고 나서, 나만의 언어로 다시 정리하며 나의 것으로 만들기.
### Problem
- jupyter notebook 2개중 한개만 확인하고, 이미지 빌드 ->(실행 안됨) -> 로컬 실행 확인후 EC2 배포 ->(아키텍쳐 충돌)
- 위와 같은 문제를 마주하지 않기 위해, 중간중간 단계별로 검증을 꼼꼼히 하자. 전체 그림을 그리고 각 포인트간 확인해야할 부분들을 적어보자.
### Try
- 도커 이미지 최적화 후, ECR에서 새로운 버전의 이미지를 풀 받아서 재배포하기.