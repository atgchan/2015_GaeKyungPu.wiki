## 좌표계
* 웹 등에서 좌측 상단이 0,0 으로 기준이 되는 것과 달리 cocos2d-x는 좌측 하단이 기준이 된다.
* **마우스 이벤트를 받은 경우, Y좌표는 상단을 0으로 잡고 하단 방향을 -값으로 잡는다** ~~왜 그런지는 모르겠다... 이유가 있나?~~ -> 독스에 적어놓음 by 석민

##Z-order
* Z-order 값은 부모가 같은 Brother 간의 높이만 조절
Z-order는 같은 부모를 가진 객체에만 적용
* Z-order는 enum으로 관리
코드가 길어지면 한 Layer에 추가되는 모든 Child 들의 Zorder 값을 조사하러 코드를 뒤져야 하는 문제가 발생한다. Z-Order값을 enum으로 관리해 주는 것이 편리
* Z-order 변경 이 필요할 때는 reorderChild()를 사용
* 같은 Layer 내의 sprite들을 앞뒤 구분해서 출력하려면 
```c++
setZOrder(-1 * sprite->getPositionY());
//위처럼 하면 된다!
```

##Scene Graph
* http://cocos2d-x.org/wiki/Scene_Graph
* Scene Stack을 이용해서 Scene을 관리
* Director라는 Singleton이 있어서, getInstance()하여 push, pop, replace등을 할 수 있음
* Since the Scene Graph is a tree; you can "walk the tree". Cocos2d-x uses the in-order walk algorithm. An in-order walk is the left side of the tree being walked, then the root node, then the right side of the tree. Since the right side of the tree is rendered last, it is displayed first on the scene graph.

##스프라이트 사용
*이미지로부터 스프라이트 생성
```c++
auto spr = Sprite::create(“Image_name.png”);
//잘라서 출력하고 싶으면
Sprite::create(“Image_name.png”, Rect(0,0,30,30));
spr->setAnchorPoint(Point(0.5, 0.5));
spr->setPosition(Point(100,100));//출력하고자 하는 화면(부모개체)상의 좌표
this->addChild(spr);//부모 개체
//부모의 변경사항(좌표 이동, 확대, 축소 등)은 자식도 동시에 적용된다.
```

##polygon sprite
*performance가 향상된다.
*AutoPolygon이라는 helper class를 이용하여 간편하게 만들 수 있다.

```c++
//기존 방식
auto mySprite = Sprite::create("filename.png");

//Polygon Sprite 방식
// Generate polygon info automatically.
auto pinfo = AutoPolygon::generatePolygon("filename.png");
// Create a sprite with polygon info.
auto spp = Sprite::create(pinfo);
```

## 또또또
```c++
addChild();
addChild(Node *child);
addChild(Node *child, int localZOrder);
addChild(Node *child, int localZOrder, int tag);
```
* child : 자식이 되는 객체
* localZOrder : z축의 값(높은 것이 화면 위에 보인다.)
* z축의 값만 따로 설정하고 싶으면 setZOrder()메소드를 사용
* tag까지 동시에 지정 가능
* 태그는 부모에 붙어있는 자식에 특정 번호를 매기는 것
* getChildByTag()를 사용하여 태그로 부모에서 해당되는 자식의 객체를 리턴받을 수 있다.


##Cocos2d-x의 기본 메소드
* setScale()
   + 객체를 확대, 축소
   + 1보다 크면 확대, 작으면 축소
* setScaleX(), setScaleY()
   + 너비, 높이만 축소(또는확대)
* setRotation()
   + 객체를 회전(anchor point의 Z축을 중심으로)
   + 360분법으로 회전
   + +는 시계, -는 반시계
* setRotationX(), setRotationY() : x,y축을 기준으로 회전

* setFlipped()
   + 객체 반전 용도
```c++
setFlipped();
setFlippedX(true);  //객체를 좌우 반전
setFlippedY(true);  //객체를 상하 반전
```
* setOpacity()
   + 객체의 투명도를 설정한다.
   + 0~255의 값을 가지며, **0은 완전투명, 255는 불투명**


##텍스트 출력
* 텍스트는 label 객체를 이용해서 출력한다.
```c++
//한글 출력 예
char stringtest[20];
WideCharToMultiByte(CP_UTF8, 0, L"안녕, 세상!", -1, stringtest, 20, 0, 0);
auto label = Label::createWithTTF(stringtest, "fonts/NanumPen.ttf", 34);
label->setTextColor(Color4B(0, 0, 0, 255));
label->setPosition(Point(0, 0));
label->setAnchorPoint(Point(0, 0));
this->addChild(label);
//\n을 지원한다.
```

##Menu
* 메뉴아이템을 여러 개 만들어서 하나의 메뉴로 덮는다.
```c++
메뉴 버튼 생성 예제
auto item_1 = MenuItemImage::create(“btn-play-normal.png”, “btn-play_selected.png”, CC_CALLBACK_!(HelloWorld::menuCallback_1, this));
auto item_1 = MenuItemImage::create(“btn-highscores-normal.png”, “btn-highscores_selected.png”, CC_CALLBACK_!(HelloWorld::menuCallback_2, this));
auto item_1 = MenuItemImage::create(“btn-about-normal.png”, “btn-about_selected.png”, CC_CALLBACK_!(HelloWorld::menuCallback_3, this));
auto menu_1 = Menu::create(item_1, item_2, item_3, NULL);
menu->alignItemsHorizontally();
this->addchild(menu)
 
void HelloWorld::menuCallback(Ref* sender)
{
CCLOG(“menuCallback!”);
}
```

위와 같이 콜백함수는 직접 선언, 정의해줘야 한다.
MenuItemImage 외에도 MenuItemFont, MenuItemLabel, MenuItemSprite가 있다.

##MenuItemToggle
* 토글 아이템이다.
* 아직 사용하지 않아 정확한 사용법은 아직...

##Action
* Action 기능을 사용하지 않고 구현하려면 타이머를 생성하여 프레임마다 쪼개서 어쩌고 저쩌고 ~~~ (할 수는 있지만 귀찮고 불편하다!)
```c++
//액션 사용 예제
auto action_1 = [ActionClass]::create(factor);
node->runAction(action);
```
*By와 To의 차이
   + By : 현재 좌표를 기준으로 Action을 취한다.
   + To : 절대 좌표를 기준으로 Action을 취한다.

##기본 액션
코코쓰투디엑쓰에서 제공하는 기본 액션은 다음과 같이 6가지로 구분할 수 있다.

* 위치
   + MoveBy, MoveTo, JumpBy, JumpTo, BezierBy, BezierTo, Place
* 크기
   + ScaleBy, ScaleTo
* 회전
   + RotateBy, RotateTo
* 화면 출력
   + Show, Hide, Blink, ToggleVisibility
* 투명도
   + FadeIn, FadeOut, FadeTo
* 색상
   + TintBy, TintTo

* 위치 position
```c++
//To와 By 둘 중 하나만 설명해 놓는다.
//MoveTo : 이미지 이동
MoveTo::create( 3.0, Point(450,50) );
//Point(450,50)의 위치로 3초동안 이동하는 액션
MoveBy::create( 3.0, Point(450,50) );
//현재의 anchor point로부터 450,50만큼 떨어져있는 지점으로 이동하는 액션

//JumpBy : 점프!
JumpBy::create(3.0, point(300,0), 150, 3);
//3초동안 300,0의 위치(상대위치)로 3번 점프한다.
//점프 높이는 150이다.
//한 번의 점프당 걸리는 시간은 1초 

//BezierTo : 시작점, 도착점, 2개의 제어점을 가지고 그려지는 3차 베지어 곡선대로 지정된 시간동안 움직인다.
ccBezierConfig bezierConfig_1;
bezierConfig.controlPoint_1 = Point(200,250);
bezierConfig.controlPoint_2 = Point(400,150);
bezierConfig.endPosition = Point(450,50);
auto action = BezierTo::create(3.0, bezierConfig);
```
**제어점을 찍고 이동하는 것이 아니다!**

Place : 객체의 위치를 지정된 위치로 변경한다.
setPosition() 메소드와 동일한 기능을 수행한다.
액션을 섞어서 쓸 때 setPosition() 대신 사용하면 된다.

* 크기 scale
   + ScaleTo : 지정한 시간동안 지정한 크기로 객체의 크기를 변경한다.
```c++
ScaleTo::create(2.0, 3.0);
//2초동안 크기를 3배 확대한다(서서히!) -> setScale()과 다른 점.
```

* 회전  rotate
   + RotateBy : 지정한 시간 동안 지정한 각도로 객체를 회전시킨다.
   + RotateTo - 입력 각도가 +이면 시계, -이면 반시계로 회전한다.
   + 180도가 넘으면 최단회전으로 회전한다. ex) 270이면 반시계로 90도 회전한다.
   + RotateBy - 입력된 값만큼 정확히 회전한다.


* 화면 출력 visible
   + Show : setVisible(true)를 해준다.
      + 역시나 조합할때나 쓰지 단독으로는 안쓴다.
   + Hide : Show의 반대이다.
   + Blink : 지정된 시간 동안 지정한 횟수만큼 객체를 깜빡이게 한다.
   + ToggleVisibility : setVisible()의 값을 반대로 바꿔준다.
```c++
Blink::create(3.0, 10); //3초동안 10번 깜빡깜빡
```

* 투명도 opacity
   + FadeIn : 지정된 시간 동안 객체의 투명도를 0에서 255로 변하게 한다.
   + 이미 255(보이는 상태)였다면 FadeIn 했을 때 0으로 한번에 변했다가 서서히 나타난다.
```c++
FadeIn::create(3.0);
//FadeOut : FadeIn의 반대이다.
//FadeTo : 지정한 투명도로 바꿔준다.
```

* 색상 color
   + TintTo : 지정 시간동안 지정 RGB값으로 색상을 변경한다.
   + 모든 색상을 해당 RGB값으로 변경하는 것이 아니라, 지정한 색상의 셀로판지를 위에 올려놓고 본다고 생각하면 된다.
```c++
TintTo::create(3.0, 255,0,255);
//3초동안 보라색 tint컬러로 변하게 한다.
```

##응용 액션
* 시퀀스 액션 sequence
   + 2개 이상의 액션을 순차적으로 실행한다. (액션 큐같은 느낌?)
```c++
auto action_sequence = Sequence::create(action_0,action_1,…,NULL);
object->runAction(action_1);
```

* 스폰 액션 spawn
   + 2개 이상의 액션을 동시에 실행한다.
   + 시퀀스 액션과 사용 방법이 같다.
   + (점프하면서 뒤집는 공중제비 같은 것을 만들 수 있다.)

* 리버스 액션 reverse
   + ->reverse 하면 된다.
   + 반대의 동작을 실행한다.

* 딜레이타임 액션 delaytime
```c++
DelayTime::create(3.0);
```

* 반복repeat, 무한반복repeateforever 액션
```c++
Repeat::create(action_1,5); //설명생략
```

* 이즈 액션 ease
   + 액션을 실행할 때 가속도를 주는 액션이다.
   + 기존 액션을 wrapping하여 사용한다.
   + EaseIn : 느렸다가 빠르게
   + EaseOut : 빨랐다가 느리게
   + EaseInOut : 느렷다가 빨랐다가 느리게
   + (======이하 In,Out,InOut 생략======)

* EaseSine~
   + 느려지는 부분과 빨라지는 부분의 차이가 적다.
   + Ease에서 가속비율이 1.5일때와 결과가 비슷

* EaseExponential~
   + 느려지는 부분과 빨라지는 부분의 차이가 크다.
   + 가속비율이 6.5일때와 비슷

* EaseElastict~
   + 고무줄 튕기는 효과

* EaseBack~
   + 뒤로 갔다가 목적지로 감 (로프반동같은느낌?)

* EaseBounce~
   + 공 튀기는 효과

## Cocos2d-x의 기본 자료형
* Point
   * x,y값을 가지며 위치의 값을 지정할 때 사용.
   * 위치를 설정할 때 Point()를 사용하여 넘겨준다.
   * ex) spr->setPosition(Point(100, 100));
   * point.x, point.y를 직접 참조할 수 있다.

* Size
   * width, height를 가지며, 크기를 지정할 때 사용한다.
   * .width, .height를 직접 참조할 수 있다.

* Rect
   * x,y좌표의 값을 가지는 origin과 너비,높이를 가지는 size로 구성되며, 영역을 지정할 때 사용한다.
   * **rect로 이미지를 자를때는 좌상측부터 시작하는 좌표계를 따른다.**
   * ex) Rect rect = Rect(240, 160, 100, 100)
   * .origin(Point Type)과 .size를 직접 참조할 수 있다.

* Sprite 상속 (스프라이트 상속)
   * [sprite 상속 예제(header)](https://github.com/atgchan/2015_GaeKyungPu/blob/master/Cocos_practice/Classes/Self_Tile.h)
   * [sprite 상속 예제(cpp)]
(https://github.com/atgchan/2015_GaeKyungPu/blob/master/Cocos_practice/Classes/Self_Tile.cpp)

##Sprite의 현재 이미지를 다른 이미지로 바꿀 때
* 이미지의 크기가 동일하다면
````c++
mySprite->setTexture(CCTextureCache::sharedTextureCache()->addImage("newImage.png"));
````

* 이미지의 크기가 변한다면
````c++
mySprite->initWithFile("Character/spear_red_04.png");
sprite->setAnchorPoint(Point(0.5, 0));
````

* 참조 url
    * [링크](http://stackoverflow.com/questions/10456040/how-to-swap-the-sprite-in-the-ccsprite-object-in-cocos2d-x)

## sprite의 현재 사용중인 이미지를 구하는 방법
* 기본 제공하는 방법은 없음..ㅜㅜ
* setTag(int i)와 getTag()를 사용해서 임시로 변수를 들고있을 수 있게 할 수 있음

## 자잘한 내용들
* USING_NS_CC
   * using namespace cocos2d; 와 같다.

#Link
* [Cocos2d-x 입력받기](https://github.com/atgchan/2015_GaeKyungPu/wiki/Cocos2d-x-입력-받기)
* [CC_CALLBACK_N](https://github.com/atgchan/2015_GaeKyungPu/wiki/CC_CALLBACK_N)