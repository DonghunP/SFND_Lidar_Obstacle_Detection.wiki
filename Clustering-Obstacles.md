**Euclidian Clustering**:  
Point Cloud 데이터에서 다수의 객체를 탐지하고, Tracking 하는데 사용된다. 다수의 포인트들을 거리를 바탕으로 연관짓는(Associate) 방식이며 속도를 향상 시키기 위해 Point Cloud 데이터를 KD-Tree 데이터 구조에 저장하여 검색 시간을 O(n)에서 O(log(n))으로 단축 시킨다. 참고로 Euclidian Clustering 함수는 PCL라이브러리에 내장되어 있다.  
  
**하이퍼 파라미터**:  
distanceTolerance - 해당 거리 이내의 포인트 들은 하나의 그룹으로 간주된다.  
minsize : 클러스터에 속한 데이터가 너무 적다면 객체라고 보기 어렵다(Lower bound).  
maxsize : 클러스터에 속한 데이터가 너무 많다면 객체 여러 개가 겹쳐 있을 수도 있다(Upper bound).
 
**사용법**:  
`Clustering` 매소드를 이용한다. 벡터 자료형 `cloudClusters`를 리턴 받게 되는데, 해당 벡터에 클러스터링 된 객체의 정보를 각각 담고 있다. 이후 for문을 통해 각각의 클러스터를 랜더링 한다. 이때 각각의 클러스터링 Points의 이름을 `clusterId`을 붙여주어 달리하고, 색깔도 다르게 인덱싱 한다.  

---
**KD-Tree**:  
서로 다른 축의 점들을 분리시키는 이진 트리.  점들을 영역을 분할해 분리시킴으로써 nearest neighbor search가 euclidian clustering 알고리즘을 이용해 더 빨리 검색할 수 있게 해준다.  
 
노드 삽입시에 (x값을 기준으로, y값을 기준으로) 번갈아 가면서 삽입을 한다. 이때 트리의 발란스를 맞추기 위해 포인트 삽입전에 (x값을 기준으로 정렬, y값을 기준으로 정렬)한 후에 삽입하도록 한다. 
  
노드 삽입 후에는 주어진 target 포인트에 가까운 트리 상에서의 nearby point를 찾는다. 이분 탐색으로 영역을 분할하면서 검색을 하기 때문에 빠르게 nearby points를 찾을 수 있는 장점이 있다.
  
---
**Euclidian Cluster 파이프 라인**:  
  
각 점을 순회하면서 어느 점이 처리되었는지(processed) 확인한다.  
Proximity 재귀 함수는 가까이에 있는 점들을 벡터(cluster)에 모으는 역할을 한다. 이때 tree의 `search`함수를 이용한다. 클러스터링을 위한 첫번째 `Proximity`함수가 종료되면, 새로운 클러스터링을 반복한다. 마지막으로 2차원 클러스터 벡터(clusters)를 반환한다.   
```python
Proximity(point,cluster):
    mark point as processed
    add point to cluster
    nearby points = tree(point)
    Iterate through each nearby point
        If point has not been processed
            Proximity(cluster)

EuclideanCluster():
    list of clusters 
    Iterate through each point
        If point has not been processed
            Create cluster
            Proximity(point, cluster)
            cluster add clusters
    return clusters
```
---
**노드의 삽입**:  
첫번째 방법) 루트에서 시작하여 노드 포인터를 전달할 수 있다. 노드 대체시에 이중 포인터를 dereference하고 새로 만든 노드에 할당할 수 있다.
(You could pass in a pointer to the node, starting at root, and then when you want to replace a node you can dereference the double pointer and assign it to the newly created node.)  
  
두번째 방법) 참조자를 사용할 수도 있다.  

---
**Bounding Box가 항상 최선일까**:  
PCA를 이용하면 박스를 회전 시켜 물체에 더욱 fitting 시킬 수 있다([link](http://codextechnicanum.blogspot.com/2015/04/find-minimum-oriented-bounding-box-of.html))
 



[Reference]  
http://pointclouds.org/documentation/tutorials/cluster_extraction.php