**Euclidian Clustering**:
Point Cloud 데이터에서 다수의 객체를 탐지하고, Tracking 하는데 사용된다. 다수의 포인트들을 거리를 바탕으로 연관짓는(Associate) 방식이며 속도를 향상 시키기 위해 Point Cloud 데이터를 KD-Tree 데이터 구조에 저장하여 검색 시간을 O(n)-->O(log(n))으로 단축 시킨다. 참고로 Euclidian Clustering 함수는 PCL라이브러리에 내장되어 있다.  
  
**하이퍼 파라미터**:  
distanceTolerance - 해당 거리 이내의 포인트 들은 하나의 그룹으로 간주된다.  
minsize : 클러스터에 속한 데이터가 너무 적다면 객체라고 보기 어렵다(lower bound).  
maxsize : 클러스터에 속한 데이터가 너무 많다면 객체 여러 개가 겹쳐 있을 수도 있다(Upper bound).
 
**사용법**:  
`Clustering` 매소드를 이용한다. 벡터 자료형 `cloudClusters`를 리턴 받게 되는데, 해당 벡터에 클러스터링 된 객체의 정보를 각각 담고 있다. 이후 for문을 통해 각각의 클러스터를 랜더링 한다. 이때 각각의 클러스터링 Points의 이름을 `clusterId`을 붙여주어 달리하고, 색깔도 다르게 인덱싱 한다.  

---
**KD-Tree**:  
서로 다른 축의 점들을 분리시키는 이진 트리.  점들을 영역을 분할해 분리시킴으로써 nearest neighbor search가 euclidian clustering 알고리즘을 이용해 더 빨리 검색할 수 있게 해준다. 
  
  



[Reference]  
http://pointclouds.org/documentation/tutorials/cluster_extraction.php