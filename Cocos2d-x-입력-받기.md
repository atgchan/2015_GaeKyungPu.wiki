* 전체적인 느낌은 HTMl과 javascript를 사용하는 듯한 기분이 들었다. 
* eventhandler를 선언하는 것도 그렇고, 함수에 event 객체를 받아서 event를 다루는 것도 그렇고... 
* 더욱이 cocos2d-x자체가 노드 기반이다보니 더 그런 느낌을 갖는 것일지도 모르겠다.

# Cocos2d-x의 이벤트 처리 절차
* cocos2d-x의 이벤트 처리는 크게 3가지로 구성된다
* **Event listeners** 
   - 이벤트의 종류에 따라 서로 다른 5가지의 event listener가 존재
   - (이벤트 종류는 각각 touch, keyboard, accleration, mouse, custom)
   - event listener는 각 **이벤트를 수신하는 역할**과 해당 이벤트를 **처리하는 일련의 코드를 캡슐화하는 역할**을 한다.
* **Event Dispatcher** 
   - 등록된 Event listener에게 이벤트의 발생을 알려주는 역할을 한다.
* **Event objects** 
   - 발생한 이벤트에 대한 정보를 담고 있다.
* 즉, EventListener를 선언 후, Dispatcher에 넣어서 이벤트 수신 및 처리가 가능토록 한다.

#Event 입력받기
## KeyBoard 입력
다음과 같은 함수를 이용하여 이벤트를 받는다.
javascript처럼 onKeyPressed는 키가 눌린 시점을 의미하고,
onKeyReleased는 키가 눌렸다가 떨어진 시점을 의미한다.

```c++
// 키보드 키가 눌린 시점
void onKeyPressed(cocos2d::EventKeyboard::KeyCode keyCode, cocos2d::Event* event);
// 키보드 키가 눌렸다 올라오는 시점
void onKeyReleased(cocos2d::EventKeyboard::KeyCode keyCode, cocos2d::Event* event);
```

사용할 때는 아래와 같이 사용한다
```c++
auto keyListener = EventListenerKeyboard::create();
keyListener->onKeyPressed = CC_CALLBACK_2(SampleClass::onKeyPressed, this);
keyListener->onKeyReleased = CC_CALLBACK_2(SampleClass::onKeyReleased, this);
```
## Mouse 입력
KeyBoard 입력과 마찬가지로, 함수 이름만으로 무엇을 하는 함수인지 바로 알 수 있다.

```c++
// 마우스 이동
 void onMouseMove(Event *event);
// 마우스 버튼이 눌린 시점
 void onMouseDown(Event *event);
// 마우스 버튼 클릭 후 올라올 때
 void onMouseUp(Event *event);
// 마우스 스크롤 시
 void onMouseScroll(Event *event);
```

사용법도 KeyBoard 사용법과 다를 바 없다.
```c++
auto mouseListener = EventListenerMouse::create();
mouseListener->onMouseMove = CC_CALLBACK_1(MouseTest::onMouseMove, this);
mouseListener->onMouseDown = CC_CALLBACK_1(MouseTest::onMouseDown, this);
_eventDispatcher->addEventListenerWithSceneGraphPriority(_mouseListener, this);
```

* **유의사항**
   * **mouse의 경우 CC_CALLBACK_2가 아니라 CC_CALL_BACK_1을 이용한다.**
   * ~~참고한 위키에도 나와있지만,~~ 유의해야할 점은 cocos2d-x의 좌표계가 아래->위로 가면 y좌표가 증가하는 반면 EventMouse에서 getCursorY()함수를 통해 얻은 y값은 위에서 아래로 가면 y좌표가 증가하는 반전된 좌표축을 이용한다는 사실이다.
   * 처음에 이 사실을 몰랐을 때에는 적잖이 당황했다... 좌측 하단을 (0,0)으로 설정할거라면 이것도 그렇게 해야하지 않나?
   * **위 사항을 해결하기 위해 Director의 VisibleSize의 height를 받아서 height - getCursorY()값을 실 좌표축의 y값으로 지정했다**

#Event 입력받기
##_eventDispatcher의 등장
eventDispatcher에 EventListener를 추가하여 실제로 이벤트를 받고 처리할 수 있다.
```c++
_eventDispatcher->addEventListenerWithSceneGraphPriority(keyListener, this);
_eventDispatcher->addEventListenerWithFixedPriority(keyListener, this);
```
위에 보이는 것처럼 _eventDispatcher에 EventListener를 추가하는 방법은 두 가지가 있다.
* **addEventListenerWithSceneGraphPriority**
   * 첫번째 함수는 해당 event를 처리하는 콜백 함수를 불러올 때 각 노드가 그려지는 순서와 동일한 순서대로 호출이 된다. 예를 들어 A,B 라는 클래스가 있고 이 둘이 모두 keyboardPressed 이벤트를 수신한다고 하자. 둘 모두 addEventListenerWithSceneGraphPriority 함수로 키보드 이벤트 처리 콜백 함수를 등록했다고 할 때, A가 B보다 먼저 그려진다면(Z-order가 더 높다면) 이벤트 처리 콜백 함수도 A의 콜백 함수가 B의 콜백보다 먼저 호출된다.
* **addEventListenerWithFixedPriority**
   * FixedPriority같은 경우 2번째 인자로 넘긴 숫자에 따른 고정된 우선 순위에 따라 콜백 함수를 호출하게 된다.

##참고
* 좋은 자료 감사합니다 [갓현욱님](https://github.com/jwvg0425)
* [EventDispatcher Mechanism](http://www.cocos2d-x.org/wiki/EventDispatcher_Mechanism)
* [cocos2d x 입력 처리 및 메모리 관리|by 남현욱](https://github.com/jwvg0425/ProjectArthas/wiki/cocos2d-x-%EC%9E%85%EB%A0%A5-%EC%B2%98%EB%A6%AC-%EB%B0%8F-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EA%B4%80%EB%A6%AC)
* [COCOS2D-X TUTORIAL SERIES: HANDLING THE KEYBOARD](http://www.gamefromscratch.com/post/2014/10/07/Cocos2d-x-Tutorial-Series-Handling-the-Keyboard.aspx)