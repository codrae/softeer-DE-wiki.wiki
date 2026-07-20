## 7/13 (월)

## Self-Review
### 3주차 직무 교육 - Introduction to Apache Hadoop
- 기술을 사용할때, 왜 태어났는지, 어떤 문제를 해결하기 위해 등장했는지 알아보자!
- 2000년경 구글/페이스북.. 으로 인해 웹 데이터가 폭발적으로 증가하며 이를 저장하고, 처리하기 위해서.
- Simple Coherency Model : 로그와 같은 데이터가 타깃이었기에, Write once Read many 구조가 선택 가능했다.
- Moving Computation is Cheaper than Moving Data. 데이터를 나누고, 그곳에 작은 코드를 보내 수행.
- Container는 N개 가능하며, AM은 1Job당 1개 배치된다.(Application Manager/Master 구분하자.)
- Resource Manager와 NameNode 모두 "Master Node" 역할이다. (다른 물리서버에 있을수도 있음)

### W3M1. Hadoop Single-Node Cluster on Docker
- entrypoint.sh 작성 : ssh시작 -> namenode 최초포맷 -> HDFS 데몬 시작 -> YARN 데몬 시작 -> 컨테이너 종료 막는 foreground process유지.
- Volume Mount : Named Volume vs Bind Mount
- Docker Multi-arch로 인해서 기본 OS Image ARM으로 설치되는 현상.. <->  AMD와 trade-off 존재.

### KPT 회고
**Keep**
- 기술의 사용 목적, 배경을 정확히 인지하자.

**Problem**
- Docker 내부 구조에 대한 이해가 부족하다. 관련 도서 다시 읽자!

**Try**
- 

---
## 7/14 (화)
## Self-Review
### W3M2. Hadoop Multi-Node Cluster on Docker
- Dockerfile.base를 사용하여 master/worker node를 분리
- 하나의 Job에 대해 2개의 Task가 발생. Map/Reduce. Map은 데이터 지역성을 고려하여 배정. Reduce는 리소스를 고려하여 배정.
- 하둡 생태계 주요 설정 파일 : core-site.xml, hdfs-site.xml, mapred-site.xml, yarn-site.xml

### KPT 회고
**Keep**
- 정석적인 방법으로 요구사항에 매몰되지 않고 공부하자.

**Problem**
- 과제 1,2 하나씩 풀이해가는것보다 1~6까지의 전체 흐름을 먼저 살펴보고 임하자.

**Try**
- 

---
## 7/15 (수)
## Self-Review
### Data Architect 
- 데이터 표준화가 없을 때의 문제점 : 중복 데이터, 불일치 발생, 학습 비용 폭발
- 데이터 표준화란? 회사에서 데이터를 부르는 공식 사전을 만드는 일
- 표준 단어/도메인/용어 결정. 금칙어 설정 및 코드 표준/네이밍 규칙 따르기.

### KPT 회고
**Keep**
- 프로젝트 수행 간 전체 계획을 우선 작성하고, 여러 iteration을 반복하도록 하자. 

**Problem**
- 집중이 안된다면, 장소를 옮겨서 해보는것도 방법.

**Try**
- 
---
## 7/16 (목)
## Self-Review
### 3주차 직무교육 리뷰
- 코드를 작성하는 습관은 쉽게 바뀌지 않는다. 항상 보안에 신경쓰자. ENV HDFS_NAMENODE_USER = root -> 위험!!
- configuration 수정 요청이 들어왔을때, 확인할것은?   mapreduce.jobhistory.address = namenode:1200 => 해당 포트를 사용하고 있는게 없는지, jobhistory를 켰는지/돌아가고 있는지

### KPT 회고
**Keep**
- 일정관리를 기반으로 iteration을 돌며 완성해갔다!

**Problem**
- 계속 문서화하는것은 좋지만, 과정속에서 중요도가 낮은 내용은 지워가며 정리해나가자!

**Try**
- 