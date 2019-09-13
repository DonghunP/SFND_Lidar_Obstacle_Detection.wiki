Image sensor상에는 빛의 양을 측정하는 민감한 물질이 있어, 상응하는 전자수(Corresponding number of electrons)로 변환해 준다.  
빛이 더 많을 수록 더 많은 전자들이 생성된다. 빛에 노출되는 시간이 종료되면 생성된 전자들은 (CCD 혹은 CMOS를 거쳐)전압으로 변환이 되는데 전압은 A/D Converter를 거쳐서 이산수(discrete number)로 변환이 된다.  

두 센서는 전자를 전압으로 변환해 주는 역할만 할뿐 하며 파장(wavelength)를 구분할 수 없다. 즉 색맹이다(파장 길이에 따른 색의 차이를 알지 못한다는 뜻).  
  
### 그렇다면 색을 어떻게 알 수 있을까?  
색깔을 표현하기 위해서 CCD 혹은 CMOS 센서위에 특정 파장구간만 통과시키는(주로 주색-빨강, 파랑, 초록을 통과시키는) RGB필터를 장착시킨다. 예를들어 하나의 색이 8bits(i.e. 256values)로 양자화 된다고 하면, 인접한 3개의 RGB Filter Layer는 2^24 즉, 16.7million(1600만)가지의 색을 표현할 수 있게 되는 것이다.  
필터는 주로 인간의 시신경과 유사한 **Bayer Pattern** 으로 놓여져 있다.  
  
처리 능력(Processing power)이 제한되면, 여러 채널이 회색조(grayscale)이미지로 결합된다.

---

※ 자율주행에 사용된 카메라 선정에 있어 해상도는 크게 중요한 요소가 아니다. 중요한 것은 빛에 대한 민감도(Sensitivity)이다. 따라서 몇몇 픽셀에는 RGB bio pattern(Bayer Pattern)대신 빛에 더 민감하게 반응할 수 있게 색 필터 없는 픽셀을 두기도 한다. 
또한, 픽셀 크기를 크게두어 더 많은 광자(Photons)를 받아 Low-light visibility를 높이기도 한다.  
(빛을 더 많이 받아 양자화 구간을 더 세밀하게 하여 작은 빛의 변화에도 더 잘 구분할 수 있게 한다는 뜻인가 보다)

---
### CCD vs. CMOS
In a CCD sensor, the electrons collected in each picture element are transferred from the chip through a single or only a few output nodes. The charges are then converted to voltage levels, buffered, and sent out as an analog signal. This signal is then amplified and converted to discrete numbers using an A/D-converter outside the sensor. Originally, CCD technology has had several advantages compared to CMOS, such as higher light sensitivity and less noise. In recent years, however, these differences have all but disappeared. The major disadvantages of CCD are a higher production price and a higher power consumption (up to 100x more than CMOS) , which usually leads to heat issues in the camera.

CMOS sensors were originally used for machine vision applications, but the image quality was poor due to their inferior light sensitivity. With modern CMOS sensors however, both quality and light sensitivity have significantly increased. The CMOS technology has several advantages: Unlike CCD, CMOS chips incorporate amplifiers and A/D-converters, which brings a huge cost advantage. With CCD, those components are located outside of the chip. CMOS sensors also have a faster data readout, lower power consumption, higher noise immunity, and a smaller system size. In automotive applications, almost all cameras use CMOS sensors because of these advantages. The camera setup used for recording most of the image sequences in this course can be found [here](http://www.cvlibs.net/datasets/kitti/setup.php )

---
[Reference]  
https://www.youtube.com/watch?v=D4ffxdVewCg
https://docs.opencv.org/3.1.0/de/d25/imgproc_color_conversions.html  
https://m.blog.naver.com/PostView.nhn?blogId=laonple&logNo=220720653751&proxyReferer=https%3A%2F%2Fwww.google.com%2F