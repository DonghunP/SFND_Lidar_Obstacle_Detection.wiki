USB를 통해 CAN 모니터링 혹은 송,수신을 할때 인터페이스 드라이버를 설치해야 한다.  
몇몇 회사의 CAN 인터페이스가 이미 Kernel 상에 등록된 모습이다.  
최소화된 Linux나, 이전 버전 커널의 경우는 드라이버를 다운하여 직접 컴파일 해야 한다.   

```shell
Many Linux distributions, or rather the used Linux Kernels, already contain the drivers for PEAK-System's CAN interfaces.  
The CAN interfaces are then accessed via the common SocketCAN framework as network devices (aka netdev).  
  
If you are using Linux environments missing a driver (e.g. minimized Linux environments, older Kernels) or you want to use our character-based driver (chardev) e.g. in connection with the PCAN-Basic API, you need our PCAN Driver for Linux package and compile the driver yourself.

Open a terminal and type:  
$ grep PEAK_ /boot/config-`uname -r`  
All PEAK drivers are listed (y = included in kernel, m = separate module) but this may not work in every Linux environment.
```
  
