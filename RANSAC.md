Random Sample Consensus  
  
**동작 방식** :   
One type) 랜덤하게 data의 subsample들을 선택하고(라인의 경우 2개, 평면의 경우 3개), line와 distance tolerance를 두어 해당 라인 주변부에 얼마나 많은 sample들이 모여 있는지 확인한다.   
  
Second type) data에서 n%의 점을 sample하고 line 혹은 평면에 fitting 시킨다. 에러를 계산한다. 이 방식은 첫번째 방식에 비해 장점이 있는데 각 iteration에서 모든 점을 계산 대상으로 포함시키 않고, n%의 점만 계산 대상에 포함 시키면 된다. 반면 첫번째 방식은 distance tolerance 안에 포함되는지 모든 점으로 부터 계산을 수행한다.
  
Iteration을 하여 가장 많은 Inliers를 가지고 있는 혹은 가장 낮은 에러를 가지는 subsamples 혹은 라인/평면을 선택한다.  
  
**하이퍼 파라미터** : Distance tolerance, Number of iterataion, Number 'n' percent.

    
**두 점을 잇는 선분 공식**:  
  
![eq](https://latex.codecogs.com/svg.latex?%28y1%20-%20y2%29x%20&plus;%20%28x2%20-%20x1%29y%20&plus;%20%28x1*y2%20-%20x2*y1%29%20%3D%200)  

**점과 직선 사이 공식**:  
  
line between point ![eq](https://latex.codecogs.com/svg.latex?%28x_%7B0%7D%2C%20y_%7B0%7D%29) and ![eq](https://latex.codecogs.com/svg.latex?ax%20&plus;%20by%20&plus;%20c%20%3D%200) is below.  
  
 ![eq](https://latex.codecogs.com/svg.latex?d%20%3D%20%5Cfrac%7B%5Cleft%20%7C%20a%28x_%7B0%7D%29%20&plus;%20b%28y_%7B0%7D%29%20&plus;%20c%20%5Cright%20%7C%7D%7B%5Csqrt%7Ba%5E2%20&plus;%20b%5E2%7D%7D)

