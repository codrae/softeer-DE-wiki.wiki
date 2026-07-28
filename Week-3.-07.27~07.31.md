## 7/27 (월)

## Self-Review
### 4주차 직무 교육 - Spark RDD
- 기존 Map/Shuffle/Reduce 단계간 I/O 병목이나, 데이터 재활용, 반복작업에 대한 mapreduce의 한계를 해결해줌.
- RDD : Resilient Distributed Datasets. 불변성을 가지며, 병렬로 처리할 수 있는 파티셔닝된 레코드의 모음
- job(action)당 dag1개, dag당 여러 stage가 존재. stage수가 적어지도록 최적화하자.

### KPT 회고
**Keep**
- 회의간 주요 안건을 정하고, 타임박싱을 잘 지키자.

**Problem**
- 회의를 위해, 각자 준비/생각해올 부분에 대해 명시하자. 

**Try**
- 영어 원문을 그대로 읽으며 온전히 이해할 수 있도록 연습해보자.

## 7/28 (화)

## Self-Review
### RDD 활용 
- map()하는 순간 tuple이 되어 컬럼명이 아닌 [0]과 같이 접근
- RDD를 가지고 있는 것은 데이터가 아닌 레시피를 가지고 있는 것
- 자주 사용하는 값은 Cache() -> 이후 stage skip
- 필요한 값들을 묶어서 연산 -> job/stage 최적화

### KPT 회고
**Keep**
- 아이디어를 도출하는 과정에서 구글에서 영어로 검색하여 관련 기사/글들을 참고하자.

**Problem**
- 

**Try**
- 다른 사람들의 코드를 비교해보며 그렇게 작성한 이유를 생각해보자!