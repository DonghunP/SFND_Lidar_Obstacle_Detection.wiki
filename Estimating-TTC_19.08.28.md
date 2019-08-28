### Constant velocity model(CVM)  
![1](https://latex.codecogs.com/svg.latex?%5Clarge%20d%28t%20&plus;%20%5CDelta%20t%29%20%3D%20d%28t%29%20-%20v_0%5Ccdot%20%5CDelta%20t)  
  
선행 차량이 브레이크를 밟고 자차와의 상대 속도가 일정하게 변할 경우 위의 모델로 표현이 가능하다. 하지만, 브레이크를 세게 밟는 경우 `cvm`모델은 정확하지 않을 수 있다. 왜냐하면 선행차량과 자차의 상대속도가 계속 변하기 때문이다. 따라서 `cvm`모델을 확장한다.  
  
### Constant acceleration model(CAM)  
![2](https://latex.codecogs.com/svg.latex?%5Clarge%20d%28t%20&plus;%20%5CDelta%20t%29%20%3D%20d%28t%29%20-v%28t%29%5Ccdot%20%5CDelta%20t%20-%20%5Cfrac%7B1%7D%7B2%7Da_0%5Ccdot%20%28%5CDelta%20t%29%5E2)  
![3](https://latex.codecogs.com/svg.latex?%5Clarge%20v%28t%20&plus;%20%5CDelta%20t%29%20%3D%20v%28t%29%20-%20a_0%5Ccdot%20t)  

일반적인 TTC 모델이다. 실전에서는 cam 모델을 염두해두어야 한다.
  
하지만, 프로젝트에서는 프로그래밍 하기 쉬운 cvm 모델을 사용할 것이다. dt가 충분히 작을 때, cvm이 적절한 추정치 v0를 제공한다고 가정한다.  

따라서, 본 프로젝트에서 쓰일 TTC는 다음과 같다.  
  
![4](https://latex.codecogs.com/svg.latex?%5Clarge%20TTC%20%3D%20%5Cfrac%7Bd%28t%29%20-%20d%28t&plus;%5CDelta%20t%29%7D%7Bv_0%7D)

---
### Estimating TTC with lidar  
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
### Estimating TTC with camera 


---
※ 참고로, Radar는 Doppler 효과로 인해 되돌아오는 전자기파의 `frequency shift`를 이용하여 속도를 직접 측정할 수 있다.  