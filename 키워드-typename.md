기본적인 '함수 템플릿'
```cpp
template <typename T> // template <class T>로 써도 된다.
T Add(T num1, T num2){
    return num1 + num2;
}
```
  
**템플릿 타입의 매개변수를 선언할 때**는 class와 typename의 뜻 차이가 없다. 따라서 위의 코드는 차이가 없다.
```cpp
template <class T> class Widget;  
template <typename T> class Widget;
```
 
[Reference]  
https://wikidocs.net/433


