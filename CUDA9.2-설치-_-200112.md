CUDA driver를 홈페이지에서 다운 받고 나서 CUDA Path 등록을 .bashrc파일에 꼭 해줘야 한다.  
  
그렇지 않은 상황에서 `nvcc --version` 명령어가 먹히지 않는다고 연이어 추천되는  

`sudo apt-get install cuda-toolkit`를 설치해 버리면 CUDA version 은 7.5로 깔린다.  
   
---
  
[Try & Error]  
pip3가 설치되지 않았다고 하여 추천해 준
`sudo apt install python3-pip`를 하였건만...  
  
이번에는 pip가 설치되지 않았다고 하여(OpenCV 설치 페이지에서 나온)  
`wget https://bootstrap.pypa.io/get-pip.py` 와  
`sudo python3 get-pip.py`를 해주었다??  
  
pip3하고 pip 구분 안되나??  
 