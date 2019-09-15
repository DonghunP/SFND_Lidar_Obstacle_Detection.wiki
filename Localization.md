로봇 입장에서 센서를 통해 관찰된 '문'의 위치를 바탕으로 **Posterior**(사후확률)를 정한다. 여기서 Posterior는 로봇의 위치를 뜻한다.   
(보아하니 '문'의 위치는 미리 알고 있다고 가정해야 생성되는 곡선이다)    
  
이제 로봇을 오른쪽으로 움직여보자. 로봇이 움직이면 Posterior 곡선 위치도 같이 움직이게 된다. 여전히 Posterior는 로봇의 위치 추정이다.     
강의에서는 이러한 믿음(belief)이 오른쪽으로 이동하는 것을 컨볼루션이라 표현한다고 한다.  

로봇이 다음 위치의 문을 관찰했다고 하자.   
t0에서의 Posterior와 t1에서의 Posterior를 곱한다.

결론적으로 **움직임에 의한 Posterior의 이동**(Prior: 사전확률)과 **이전 시간의 Posterior**의 **곱**을 한다.  
(Prior와 Posterior의 곱)  
 
(quiz: Sense Fuction) 부터 이어서 듣기  
  
---  
  
GPS(Global Positioning System)  

---
https://www.youtube.com/watch?v=n1EacrqyCs8