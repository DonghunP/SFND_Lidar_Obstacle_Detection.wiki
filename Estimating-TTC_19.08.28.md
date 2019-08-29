### Constant velocity model(CVM)  
![1](https://latex.codecogs.com/svg.latex?%5Clarge%20d%28t%20&plus;%20%5CDelta%20t%29%20%3D%20d%28t%29%20-%20v_0%5Ccdot%20%5CDelta%20t)  
  
선행 차량이 브레이크를 밟고 자차와의 상대 속도가 일정하게 변할 경우 위의 모델로 표현이 가능하다. 하지만, 브레이크를 세게 밟는 경우 `cvm`모델은 정확하지 않을 수 있다. 왜냐하면 선행차량과 자차의 상대속도가 계속 변하기 때문이다. 따라서 `cvm`모델을 확장한다.  
  
### Constant acceleration model(CAM)  
![2](https://latex.codecogs.com/svg.latex?%5Clarge%20d%28t%20&plus;%20%5CDelta%20t%29%20%3D%20d%28t%29%20-v%28t%29%5Ccdot%20%5CDelta%20t%20-%20%5Cfrac%7B1%7D%7B2%7Da_0%5Ccdot%20%28%5CDelta%20t%29%5E2)  
![3](https://latex.codecogs.com/svg.latex?%5Clarge%20v%28t%20&plus;%20%5CDelta%20t%29%20%3D%20v%28t%29%20-%20a_0%5Ccdot%20t)  

일반적인 TTC 모델이다. 실전에서는 cam 모델을 염두해두어야 한다.
  
하지만, 프로젝트에서는 프로그래밍 하기 쉬운 cvm 모델을 사용할 것이다. dt가 충분히 작을 때, cvm이 적절한 추정치 v0를 제공한다고 가정한다.  

따라서, 본 프로젝트에서 쓰일 TTC는 다음과 같다.  
  
![4](https://latex.codecogs.com/svg.latex?%5Clarge%20TTC%20%3D%20%5Cfrac%7Bd%28t&plus;%5CDelta%20t%29%7D%7Bv_0%7D%20%3D%20%5Cfrac%7Bd_1%7D%7Bv_0%7D)

---
### Estimating TTC with lidar  
![img](https://video.udacity-data.com/topher/2019/April/5cbf582d_draggedimage/draggedimage.png)
앞에서의 cvm모델에 의하면 v0는 다음과 같다.  
  
![3](https://latex.codecogs.com/svg.latex?%5Clarge%20v_0%20%3D%20%5Cfrac%7Bd_0%20-%20d_1%7D%7B%5CDelta%20t%7D)  
  
이를 이용하면 TTC는 다음과 같이 정리 된다.  
  
![4](https://latex.codecogs.com/svg.latex?%5Clarge%20%7B%5Ccolor%7BRed%7D%20TTC%20%3D%20%5Cfrac%7Bd1%5Ccdot%20%5CDelta%20t%7D%7Bd_0%20-%20d_1%7D%7D)  
  

차량 뒷면 사진에 Lidar Point를 매핑시켜 보면 반사율에 따른 색깔의 분포가 다른 것을 확인할 수 있다.   
Lidar로 부터 안정적인 TTC를 얻기 위해서는 2가지 스텝을 필요로 한다. 
1. 도로상에 매핑된 라이다 정보를 제거한다.  
2. 낮은 반사율을 보이는 라이다 매핑 정보를 제거한다.   
  
라이다 포인트 정보는 다음과 같다.
```c++
struct LidarPoint { // single lidar point in space
    double x, y, z; // point position in m
    double r; // point reflectivity in the range 0-1
};
```
  
TTC를 계산하는 함수는 다음과 같다.
```c++
void computeTTCLidar(std::vector<LidarPoint> &lidarPointsPrev, 
                     std::vector<LidarPoint> &lidarPointsCurr, double &TTC)
{
    // auxiliary variables
    double dT = 0.1; // time between two measurements in seconds

    // find closest distance to Lidar points 
    double minXPrev = 1e9, minXCurr = 1e9;
    for(auto it=lidarPointsPrev.begin(); it!=lidarPointsPrev.end(); ++it) {
        minXPrev = minXPrev>it->x ? it->x : minXPrev;
    }

    for(auto it=lidarPointsCurr.begin(); it!=lidarPointsCurr.end(); ++it) {
        minXCurr = minXCurr>it->x ? it->x : minXCurr;
    }

    // compute TTC from both measurements
    TTC = minXCurr * dT / (minXPrev-minXCurr);
}
```
#### 몇가지 예상 가능한 문제점
하지만, 위의 코드는 가장 하단의 Outlierpoint가 가장 하단의 점으로 잡힐 수도 있다. 
" It is thus a good idea to perform a more robust computation of minXCurr and minXPrev which is able to cope with a certain number of outliers."
  
또한 자차가 속한 라인을 기준으로 좌, 우 라인에 속한 포인터들은 고려되지 않아야 한다. 

---
### Estimating TTC with camera 1    
카메라는 수동센서이기 때문에 카메라로 부터 직접 물체와의 거리를 측정할 순 없다. 카메라로 물체와의 거리를 측정하려면 스테레오 카메라를 이용하는 방법이 있다. 카메라 두 이미지에서 공통 관심지점(common points of interest)를 찾은 다음, 카메라 형(camera geometry)와 투시 투영(perspective projection)을 사용하여 거리를 삼각측량(triangulate)해야 한다.  
  
하지만, 스테레오 카메라는 높은 가격과 패키지 사이즈로 도입하기 어려운 점이 있다. 모노 카메라로 거리를 측량하는 방법을 생각해보자.  
  
먼저 두가지 가정을 필요로 한다.  
```sh
1) 핀홀 카메라 모델로 가정  
2) CVM 모델로 가정
```  
![img](https://video.udacity-data.com/topher/2019/April/5cbf7ab2_draggedimage/draggedimage.png)
  
![eq](https://latex.codecogs.com/svg.latex?%5Clarge%20h_0%20%3D%20%5Cfrac%7Bf%5Ccdot%20H%7D%7Bd_0%7D)  
![eq](https://latex.codecogs.com/svg.latex?%5Clarge%20h_1%20%3D%20%5Cfrac%7Bf%5Ccdot%20H%7D%7Bd_1%7D)의 비가 성립하며,    

d0는 다음과 같이 나타낼 수 있다.  
![eq](https://latex.codecogs.com/svg.latex?%5Clarge%20d_0%20%3D%20d_1%5Ccdot%20%5Cfrac%7Bh_1%7D%7Bh_0%7D)  
  
d0를 d1식에 대립하면,  
![eq](https://latex.codecogs.com/svg.latex?%5Clarge%20%7B%5Ccolor%7BRed%7D%20d_1%7D%20%3D%20%7B%5Ccolor%7BRed%7D%20d_0%20-%20v_0%5Ccdot%20%5CDelta%20t%7D%20%3D%20%5Cfrac%7Bh_0%7D%7Bh_1%7D%5Ccdot%20d_1%20-%20v_0%5Ccdot%20%5CDelta%20t%20%3D%20%7B%5Ccolor%7BRed%7D%20%5Cfrac%7B-v_0%5Ccdot%20%5CDelta%20t%7D%7B1-%5Cfrac%7Bh_0%7D%7Bh_1%7D%7D%7D)  
따라서 모노 카메라에서의 TTC 공식은 다음과 같다.  
  
  
**라이다와는 달리 d0, d1을 직접 측정할 수 없으므로, 이미지상의 h0, h1 정보로 TTC를 구하는 것에 주목한다.**  
  
---
### Estimating in TTC with camera2    
물체의 높이를 측정하는 방법에는 딥러닝을 이용한 Bounding Box정보를 이용할 수 있다. 하지만, Bounding Box정보는 보는 방향에 따라 크기가 달라진다. **실제 차의 크기와 종횡비를 계속 반영하는 것은 아니다**  
  
두 번째 방법으로는 Unique한 키포인트를 프레임별로 추적하는 방법이 있다. 
  
![img](https://video.udacity-data.com/topher/2019/April/5cbf8c08_new-group-1/new-group-1.jpg)    
키포인트를 프레임이 달라도 추적할 수 있다면, 키포인트 사이 거리를 `ho/h1`을 대신하는데 사용할 수 있다.  
  
![eq](https://latex.codecogs.com/svg.latex?%5Clarge%20%5Cfrac%7Bh_1%7D%7Bh_0%7D%5Capprox%20%5Cfrac%7B1%7D%7Bk%7D%5Csum_%7Bk%7D%5E%7Bnum%20k%7D%5Cfrac%7Bd_k%7D%7Bd_%7Bk%7D%27%7D)  
  
정리하자면 Camera를 이용한 TTC 측정 4단계는 다음과 같다.
```
1) 자차(ego car) 앞의(proceeding)차를 딥러닝 기반으로 검출 후 Bounding Box한다.  
2) 앞차에서 Keypoint를 추출하고 
3) 연속(successive) 프레임간 동일(correspondence) 키포인트를 매칭한다(키포인트 정보는 TTC공식의 `h0/h1`을 대신할 수 있다).
4) 동일 키포인트간의 이동(relative distance)을 측정한다.
```
이때 `h0/h1`을 대신한 `dk/dk'`는 전체 합의 평균 보다 중간값(median)이 낫다고(robust) 한다.  
  
---
### Question  
Q. **Bounding Box 정보가 항상 차의 크기와 종횡비를 반영하는 것은 아니지만, TTC는 주로 앞차와의 관계를 나타내고 앞차의 모양은 비교적 균일하니 Bounding Box로 높이 변화는 구하는 것도 괜찮지 않을까?**
    
A. Collision은 옆에서 갑자기 끼어든 차량과도 일어날 수 있다. 그렇게 된다면 옆모습 Box와 뒷모습 Box는 균일하다고 할 수 없다.  
  
---
  
※ 참고로, Radar는 Doppler 효과로 인해 되돌아오는 전자기파의 `frequency shift`를 이용하여 속도를 직접 측정할 수 있다.  
  
  
