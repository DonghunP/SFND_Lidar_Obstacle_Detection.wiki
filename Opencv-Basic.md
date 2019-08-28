### The OpenCV Matrix Datatype  
이미지를 저장하고 조작하는 기본 데이터 타입은 `cv::Mat datatype`이다. `cv::Mat`에 저장된 이미지 배열은 `raster scan order`로 나열되어 있다.  
2차원 이미지의 경우(eg. grayscale) 데이터가 행으로 구성되어 각 행이 차례대로 나타난다.   
3차원 이미지(eg. color image)는 평면에 놓여지고, 각 평면은 한 행씩 채워지고 그 평면은 차례로 포장된다.  
(자세한건 `cv::Mat` 데이터 타입을 확인하도록 하자)  
  
### Load Image using vector  
불러올 이미지들을 `vector<cv::Mat> imgList`벡터에 미리 담아서 `vector<cv::Mat>>::iterator it`이터레이터로
읽어들이면 편하다.  
```c++
void loadImage3()
{
    // load images
    vector<cv::Mat> imgList;
    for (int i = 5; i <= 9; i++)
    {
        // create file name
        ostringstream imgNumber;                   // #include <sstream>
        imgNumber << setfill('0') << setw(4) << i; // #include <iomanip>
        string filename = "../images/img" + imgNumber.str() + ".jpg";

        // load image and store it into a vector
        cv::Mat img;
        img = cv::imread(filename);
        imgList.push_back(img); // store pointer to current image in list
    }

    // display images from the vector
    string windowName = "First steps in OpenCV";
    cv::namedWindow(windowName, 1); // create window
    for (auto it = imgList.begin(); it != imgList.end(); ++it)
    {

        // STUDENT TASK : Prevent image 7 from being displayed
        if (it == imgList.begin() + 2)
        {
            continue;
        }

        // display image
        cv::imshow(windowName, *it);
        cv::waitKey(0); // wait for keyboard input before continuing
    }
}
```
  

---
예제코드에서 `create_matraix`는 변수 m18u는 480행/640열로 생성되고 8bit unsigned(RGB 1600만 해상도) color이다.  

