Random Sample Consensus  
  
**동작 방식** : 랜덤하게 data의 subsample들을 선택하고, line와 distance tolerance를 두어 해당 라인 주변부에 얼마나 많은 sample들이 모여 있는지 확인한다. Iteration을 하여 가장 많은 Inliers를 가지고 있는 subsample 혹은 라인을 선택한다.  
  
**하이퍼 파라미터** : Distance tolerance, Number of iterataion.

<img src="https://github.com/DonghunP/SFND_Lidar_Obstacle_Detection/media/ransac-linie-animiert.gif" width="700" height="400" />