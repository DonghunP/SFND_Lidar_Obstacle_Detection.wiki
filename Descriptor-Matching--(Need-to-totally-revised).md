### Similarity measure
1. Sum of absolute differences(L1)  
2. Sum of squared differences(L2)  
3. Hamming distance  
  
0/1로 구성되는 바이너리 묘사자의 경우 최고의 평가는 Hamming distance를 이용하는 것이다. XOR함수를 이용해 두 벡터의 차이를 계산.  
(두개의 비트가 동일하면 0을 반환, 두개의 비트가 다르면 1을 반환)  
  
### Finding Matches   
가장 단순한 방법은  F0프레임에 N개의 키포인트가 있고, F1프레임에 M개의 키포인트가 있으면 NxM비교를 하는 것이다. (for문 2번)  
  
가장 작은 거리를 가지는 것이 pair이다(Brute Force Matching or Nearest Neighbor Matching: OpenCV under the name BFMatcher).  
  
2014년 Lowe는 FLANN이라는 라이브러리 발표.  
FLANN은 잠재적인 일치 후보를 탐색할 수 있도록 인덱싱 구조를 학습한다. 머신러닝 개념을 사용.  
  
(본 프로젝트에서는 매칭 포인트가 100개로 제한되어 있다)  
매칭이 계산되면, 함수는 Nearest Neighbor로 설정할 수 있다.  

선결 과제 
1. 

### 매칭 성능의 비교  
TRR - (정확하게 일치한 키포인트) / (모든 잠재적 매치 수 + 누락한 것) : Recall로 불리며 
(완벽한 매쳐는 1.0을 기록해야 한다.)
Recall - how many of the possible correct matches were actually found(얼마나 많은 맞은 매치가 발견 되었는지)  
FPR - (잘못 매치된 키포인트 수) / (일치되지 않아야 하는 모든 피처 합): False Alarm rate
(완벽한 매쳐는 0.0을 기록해야 한다.)  
  
Precision - (올바르게 매치된 키포인트 수) / 모든 매치된 수

  
우리가 사용하는 이미지 시퀀스는 이 접근 방법을 우리 키포인트에는 사용할수 없다.
[To be continue]  

---
### 
