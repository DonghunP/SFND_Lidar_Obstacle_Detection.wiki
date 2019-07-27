Random Sample Consensus의 약어
  
**동작 방식** :   
One type) 랜덤하게 data의 subsample들을 선택하고(라인의 경우 2개, 평면의 경우 3개), line와 distance tolerance를 두어 해당 라인 주변부에 얼마나 많은 sample들이 모여 있는지 확인한다.   
  
Second type) data에서 n%의 점을 sample하고 line 혹은 평면에 fitting 시킨다. 에러를 계산한다. 이 방식은 첫번째 방식에 비해 장점이 있는데 각 iteration에서 모든 점을 계산 대상으로 포함시키 않고, n%의 점만 계산 대상에 포함 시키면 된다. 반면 첫번째 방식은 distance tolerance 안에 포함되는지 모든 점으로 부터 계산을 수행한다.
  
Iteration을 하여 가장 많은 Inliers를 가지고 있는 혹은 가장 낮은 에러를 가지는 subsamples 혹은 라인/평면을 선택한다.  
  
**하이퍼 파라미터** : Distance tolerance(d), Number of iterataion(iter), Number 'n' percent.

  
※ **Number of iteration**은 **전체 데이터 수 대비 (찾고자 하는)Inlier 내에 포함되는 데이터 수의 비**를 고려해서 정할 필요가 있다. 왜냐하면 찾고자하는 Inlier들의 집합이 지극히 눈에 띄는 것이라면 iteration이 적어도 금방 찾겠지만, 데이터수 대비하여 (찾고자 하는) Inlier들의 집합이 적다면 iteration 수를 늘려서 찾는 확률을 높이는 수 밖에 없다.  
 
---  
### ▶2D 평면상에서 RANSAC
**두 점을 잇는 선분 공식**:  
  
![eq](https://latex.codecogs.com/svg.latex?%28y1%20-%20y2%29x%20&plus;%20%28x2%20-%20x1%29y%20&plus;%20%28x1*y2%20-%20x2*y1%29%20%3D%200)  

**점과 직선 사이 공식**:  
  
Distance between point ![eq](https://latex.codecogs.com/svg.latex?%28x_%7B0%7D%2C%20y_%7B0%7D%29) and line ![eq](https://latex.codecogs.com/svg.latex?ax%20&plus;%20by%20&plus;%20c%20%3D%200) is below.  
  
 ![eq](https://latex.codecogs.com/svg.latex?d%20%3D%20%5Cfrac%7B%5Cleft%20%7C%20a%28x_%7B0%7D%29%20&plus;%20b%28y_%7B0%7D%29%20&plus;%20c%20%5Cright%20%7C%7D%7B%5Csqrt%7Ba%5E2%20&plus;%20b%5E2%7D%7D)
  
**2D RANSAC 다이어그램**  
  
---
### ▶3D 공간상에서 RANSAC
**공간상의 세점으로 만든 평면의 방정식**:  
  
![eq](https://latex.codecogs.com/svg.latex?point1%20%3D%20%28x1%2C%20y1%2C%20z1%29%20)  
![eq](https://latex.codecogs.com/svg.latex?point2%20%3D%20%28x2%2C%20y2%2C%20z2%29%20)  
![eq](https://latex.codecogs.com/svg.latex?point3%20%3D%20%28x3%2C%20y3%2C%20z3%29)  
  
세점으로 벡터 v1, v2를 만들 때 외적을 하여 평면에 수직인 벡터를 구할 수 있다.  
  
![eq](https://latex.codecogs.com/svg.latex?v1%20%5Ctimes%20v2%20%3D%20%5Cleft%20%5Clangle%20%28y2%20-%20y1%29%28z3%20-%20z1%29%20-%20%28z2%20-%20z1%29%28y3%20-%20y1%29%2C%20%28z2%20-%20z1%29%28x3%20-%20x1%29%20-%20%28x2%20-%20x1%29%28z3%20-%20z1%29%2C%20%28x2%20-%20x1%29%28y3%20-%20y1%29%20-%20%28y2%20-%20y1%29%28x3%20-%20x1%29%20%5Cright%20%5Crangle)  
  
  

간단하게 ![eq](https://latex.codecogs.com/svg.latex?v1%20%5Ctimes%20v2%20%3D%20%5Cleft%20%5Clangle%20i%2C%20j%2C%20k%20%5Cright%20%5Crangle) 이렇게 적자.  
  
세점으로 만든 평면의 식은 다음과 같다.  
  
![eq](https://latex.codecogs.com/svg.latex?i%28x%20-%20x1%29%20&plus;j%28y%20-%20y1%29%20&plus;%20k%28z%20-%20z1%29%20%3D%200)

혹은 이렇게 적을 수도 있다.  
![eq](https://latex.codecogs.com/svg.latex?ix%20&plus;jy%20&plus;%20kz%20-%20%28i*x1%20&plus;%20j*y1%20&plus;%20k*z1%29%20%3D%200)  

**점과 평면사이 공식**:  
Distance between a point (x, y, z) and a plane Ax + By + Cz = D is below.  
  
![eq](https://latex.codecogs.com/svg.latex?d%20%3D%20%5Cfrac%7B%5Cleft%20%7C%20A*x%20&plus;%20B*y%20&plus;%20C*z%20&plus;%20D%20%5Cright%20%7C%7D%7B%5Csqrt%28A%5E2%20&plus;%20B%5E2%20&plus;%20C%5E2%29%7D)
  
**3D RANSAC 다이어그램**  
  

---
**결론**:  
  
3D 포인터 클라우드로 부터 RANSAC을 이용하여 Ground를 Segmentation 해보았다.    
  
땅(Ground)을 찾는 것은 이를 기반으로 물체의 높이를 짐작하게 해주거나, 주행가능 영역(Free Space)를 찾는 등 여러 방면에서 활용이 가능하다는 점에서 선결적(먼저 해결해야 하는) 문제라고 할 수 있다. 

---
(갑자기 떠오른 아이디어)  
3D Ransac으로 땅을 찾고, 찾은 땅에서(point cloud) 2D Ransac을 한번 더하면 차선을 찾을 수 있을 것 같다.  