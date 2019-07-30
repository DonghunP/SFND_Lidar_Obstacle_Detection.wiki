**목표**:  
real PCD 상에서 객체 Clustering 및 Bounding Box 함으로써 이 정보를 path planner에 사용할 수 있다. 

---
**Downsampling**:  
실제로 라이더 데이터를 다루기에는 너무 크기 때문에 (현업에서는) point cloud를 stixels로 변환 하기도 한다.  

**1. Voxel Grid Filtering**:  
필터링 기법으로 Cubic grid의 한개 셀마다 point 하나만 남겨둔다. 큐브의 길이가 커질수록 point cloud의 해상도는 떨어지게 된다. 
  
**2. Region of Interest**:  

---
**파이프라인**:  
Filtered Cloud를 도로와 장애물 두가지로 나눈다(ransac/segmentation) --> EgoCar은 따로 Box를 쳐도 된다-->  
장애물을 Clustering 한다. -> Clustring 된 장애물을 Bounding Box 한다. -->  
(PlaneCloud, Clusters, Boxes)를 랜더링한다.  

---
**Trackine**:  
Tracking하는 방법은 연속된 프레임간 Detect된 물체를 Proximity 기반으로 Associate하는 것이다.

---
※ real PCD 데이터는 Intensity value를 색깔로 표현한다.  
※ 라이다는 기상 환경에 취약하다. 비가 오는날, 객체가 있지 않아도 반사될 수 있는 환경(ex. 땅에 고인 물 등)은 라이더의 퍼포먼스에 에러를 가져온다. 

---
[Reference]  
http://pointclouds.org/documentation/tutorials/voxel_grid.php  
http://docs.pointclouds.org/trunk/classpcl_1_1_crop_box.html  
