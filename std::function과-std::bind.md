#함수포인터부터 알아야 한다.
* 객체에 특정 이벤트가 발생할 때 이를 처리할 수 있도록 콜백 함수를 두곤 한다.
* 이 콜백 함수를 상속 관계에 놓인 클래스별로 다르게 하고 싶다거나, 이벤트가 발생한 상황에 맞게 콜백 함수를 동적으로ㅗ 다르게 가져가고 싶을 때 함수 포인터를 사용해 왔다.

#std::function
* 시그니처와 호환되는 시그니처를 갖는... 즉, 함수 반환값이 호환이 가능하다면, 암시적 형변환이 가능하다면 이용할 수 있다.
* 함수 포인터와는 달리, 반드시 함수일 필요 없이 적법한 함수호출성 개체라면 이용 가능하다.
    * 함수 포인터
    * 함수 객체
    * 멤버 함수 포인터
    * 람다 함수
    * bind 반환값

#std::bind
* 일련의 인자들을 함수에 바인딩시킨 함수 객체 자체를 반환하는 함수 템플릿
* bind1st/bind2nd의 단점을 보완한 확장된 범용 바인더
    * 인자의 수를 3개 이상 지정할 수 있다 (10개까지)
    * 상수/비상수 멤버 함수에 관계없이 동작한다.
    * 참조로 전달되는 매개변수에 대해서도 동작한다.
    * 외부 보조 없이도 함수 포인터를 직접 다룰 수 있기에, ptr_fun/mem_fun/mem_fun_ref 등을 짬뽕시킬 필요가 없다.
* std::bind(함수포인터, 인자1, ...);의 형태를 갖는다.
* placeholder를 이용하여 bind 사용시 특정 매개변수의 위치를 지정할 수 있다.(?)

``` c++
#include <functional>
#include <string>
#include <iostream>
 
using namespace std;
using namespace std::placeholders;
 
void show(const string& a, const string& b, const string& c)
{
    cout << a << "; " << b << "; " << c << endl;
}
 
int main()
{
    // x의 첫번째 인자는 show 함수의 첫번째 인자
    // x의 두번째 인자는 show 함수의 두번째 인자
    // x의 세번째 인자는 show 함수의 세번째 인자
    auto x = bind(show, _1, _2, _3);
 
    // y의 첫번째 인자는 show 함수의 세번째 인자
    // y의 두번째 인자는 show 함수의 첫번째 인자
    // y의 세번째 인자는 show 함수의 두번째 인자
    auto y = bind(show, _3, _1, _2);
 
    // function z의 경우 show 함수의 첫번째 인자는 "hello"로 고정된 상태
    // z의 첫번째 인자는 show 함수의 세번째 인자
    // z의 두번째 인자는 show 함수의 두번재 인자    
    auto z = bind(show, "hello", _2, _1);
     
    x("one", "two", "three");
    y("one", "two", "three");
    z("one", "two");
     
    return 0;
}
 
// 결과는 다음과 같다.
one; two; three
three; one; two
hello; two; one
```


### reference
* [std::function](http://egloos.zum.com/sweeper/v/3007577)
* [std::bind](http://sweeper.egloos.com/3007638)