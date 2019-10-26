---
### 실험환경
하드웨어: 필자 개인 노트북  
파일 위치 : `~/.virtualenvs/cv`(pip 가상환경), opencv4.0.0
  
---
  

### TTC Camera  
- 키포인트를 추출하기 위해서 앞 차량(Proceeding car)를 제외한 다른 특징점은 제외하여야 한다.  
  
### Lidar  
- 땅을 제거한다. 

### Early Fusion vs Late Fusion  
Early Fusion의 경우 Camera, Lidar, Radar raw data에 접근하여 처리한 후 하나의 Output을 생성하고,  Late Fusion의 경우 모든 센서가 각자 역할을 담당(?)한 후 각자 tracking한 정보를 결합(Combine) 한다. 

### Locating Keypoints in an Image
Gaussian Smoothing --> Sobel Operator  
  
### Haris Corner Detection  
위에서 구한 기울기를 이용해 유일성(Uniquness)와 코너(corners)를 구한다. --> Harris Corner Detector: Cornerness measure  
    
코너를 찾는 것은 가장 기본적인 Keypoints를 찾는 것이며 이후 Tracking의 기본이 된다.   
  
### Popular Keypoint Detectors  
훌륭한 Keypoint Detector는 다음과 같은 조건에 강인(Robust)해야 한다. 
1. Rotation  
2. Scale Change  
3. Intensity Change  
4. Affine transformation  
  
Harris 와 Shi-Tomasi는 Gradient를 계산해야 하기 때문이 Computing 시간이 많이 든다.  
  
반면, Features from Accelerated Segment Test(FAST, 2006)알고리즘은 매우 빠르다.  
키 포인트를 Machine Learning 기반으로 찾는다. 기울기에 기반한 전통 알고리즘 보다 훨씬 빠르다.  
  
### Detectors and Descriptors  
'Descriptor'란 키포인트 주변의 이미지 패치 를 묘사하는 벡터이다. 
좋은 묘사자는 mismatch를 최소화 할 수 있어야 한다.  
가장 잘 알려진 HOG묘사자의 종류 중 하나는 SIFT이다. --> SIFT의 5가지 Step  

Scale, Rotation, Intensity, Affine Transform 에 강인하다.  

다른 HOG 계열인 SURF, GLOH는 속도에 최적화 되어 있다.  하지만 여전에 계산량이 많다.  
  
더욱 빠르고 무료인 묘사자는 `Binary 묘사자 계열`이다.  빠르며 약간의 성능은 떨어진다.  

### Binary Descriptors and BRISK  
HOG-based 묘사자들의 단점은 intensity 그래디언트를 계산한다는 것이다.  
Binary 묘사자의 장점은 이미지 기울기가 아닌 이미지 intensity 정보에 의존한다는 것이다.  
(BRIEF, BRISK, ORB, FREAK ...)  
  
세가지 단계로 이루어져 있다.  
1. 패턴 샘플링  
2. Orientation 보상  
3. Sample-pair 선택  

다른 Binary 묘사자(ORB, BRIEF)와는 반대로 BRISK의 샘플링 패턴은 고정되어 있다.  
![img](https://video.udacity-data.com/topher/2019/April/5cbfc3b9_brisk-1/brisk-1.png)  
(이거 마치 딥러닝에서 필터 모양과 닮았다.)  
long-distance pairs는 Intensity gradients에서 방향을 측정하는데 사용된다. 반면, 
short-distance pairs는 묘사자 string 이 합쳐진 Intensity 비교에 사용된다.  
  



