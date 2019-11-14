Q. Why use template?  
A. 포인터 클라우드 타입이 여러가지가 있기 때문에 `template`를 사용한다.


참고로 **Templates and Pointers**
템플릿에 의존하는 `포인터`를 사용할 때면 `typename`이 사용되는 것을 볼 수 있다. 
```cpp
typename pcl::PointCloud<PointT>::Ptr ProcessPointClouds<PointT>::FilterCloud(typename pcl::PointCloud<PointT>::Ptr cloud, float filterRes, Eigen::Vector4f minPoint, Eigen::Vector4f maxPoint)
```
컴파일러 입장에서는 `pcl::PointCloud<PointT>::Ptr`가 value인지 type인지 알 수가 없다. 실제로 컴파일러는 value라고 가정한다. 따라서 type이라고 명시해주기 위해 `typename`을 앞에 붙인다.   

아래의 예를 보자

```cpp
    template <typename T>
    class MyTypeClass
    {
      public:
      typedef T A;
      static int B;
      class C{};
      static void D( void ){}
    };

    void foo()
    {
      ...
      typename MyTypeClass<int>::A *E;  //1번, 컴파일러에서 A는 타입이라고 알려주기 위해 typename을 사용한다. 
      MyTypeClass<int>::B *F;  //2번
      MyTypeClass<int>::C *G;  //3번
      MyTypeClass<int>::D *H;  //4번
    }
```