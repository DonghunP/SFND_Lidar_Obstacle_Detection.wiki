---
### 실험환경
하드웨어: 필자 개인 노트북  
파일 위치 : `~/.virtualenvs/cv`(pip 가상환경), opencv4.0.0
  
---
  
필자는 Ubuntu18.04에 Opencv4x를 설치하려고 한다. 설치는 아래 링크를 참고하였다.  
### Python3 가상환경 설정  
`pip`를 활용해서 가상 환경을 설정하면, 파이썬 패키지 관리를 독립적으로 할 수 있다.  
가상 환경을 이용하면 `opencv2`, `opencv3`, `opencv4`등을 독립적으로 관리할 수 있다.    

아래의 두 명령을 이용해 `cv`라는 이름의 가상환경을 만들고, 활성화 시켜준다.  
패키지가 설치되는 가상환경의 경로는 `~/.virtualenvs/cv/bin/python3`이다.
```sh
$ mkvirtualenv cv -p python3 
$ workon cv
```
  
### 파이썬 가상환경과 opencv4간의 심볼릭 링크 생성   
(아래의 두 단계가 정확히 어떤 역할을 하는지는 모르겠다.)  
```sh
$ cd /usr/local/python/cv2/python-3.5                # binding이 설치된 위치?
$ sudo mv cv2.cpython-35m-x86_64-linux-gnu.co cv2.so # 파일 이름 변경,  opencv3, opencv4를 각각 깔았다면
                                                     # cv2.opencv3.x.so, cv2.opencv4.x.so 로 이름 겹치지 않게 한다.
$ cd ~/.virtualenvs/cv/lib/python3.5/site-packages/
$ ln -s /usr/local/python/cv2/python-3.5/cv2.so cv2.so # 이동한 폴더에 좀 전에 생성했던 .so 파일을 링킹하나 보다.
```
  

---
#### Error  
`Error: launchpadlib 1.10.6 requires testresources, which is not installed`  
```sh
sudo apt install python3-widgetsnbextension
sudo apt install python3-testresources
```
https://github.com/pypa/pip/issues/5372
  
  
[Reference]  
https://www.pyimagesearch.com/2018/08/15/how-to-install-opencv-4-on-ubuntu/
https://realpython.com/python-virtual-environments-a-primer # pip 가상환경 관련 글.