* CC_CALLBACK_N 이놈은 무얼 하는 놈인가?!__[더 많은 자료를 필요로 합니다!]
* 보통 KeyBoard, Mouse 입력을 받을 때 사용하던 함수... 어디에, 어떻게 쓰는걸까

##CC_CALLBACK_N 함수는 무엇인고?
CC_CALLBACK_N 함수는 cocos2d-x에서 주로 사용하는 콜백함수
종류별로 CC_CALLBACK_0, CC_CALLBACK_1, CC_CALLBACK_2 등 뒤에 숫자가 붙는다. 
기본적으로 뒤에 붙는 숫자는 설정한 콜백함수에 자동으로 전달되는 매개변수의 수를 의미한다.
필요한 매개변수는 숫자에 상관없이 전달시킬 수 있다.

##CC_CALLBACK_00
CallFunc와 함께 사용된다.
실행하는 주체를 전달하지 못한다.

```c++
bool HelloWorld::init(){
    if (!Layer::init()){
        return false;
    }
    
    auto spr = Sprite::create("CloseNormal.png");
    auto act1 = MoveTo::create(3, Point(100, 100));
    auto callback = CCCallFunc::create(CC_CALLBACK_0(HelloWorld::playSound, this));
    auto seq = Sequence::create(act1, callback, NULL);
    
    this->addChild(spr);
    spr->runAction(seq);
    
    return true;
}

void HelloWorld::playSound(){
    CCLOG("play sound");
}
```

##CC_CALLBACK_01
CallFuncN과 함께 사용된다.
실행하는 주체를 전달한다.

```c++
bool HelloWorld::init(){
    if (!Layer::init()){
        return false;
    }
    
    auto spr = Sprite::create("CloseNormal.png");
    auto act1 = MoveTo::create(3, Point(100, 100));
    auto callback = CCCallFuncN::create(CC_CALLBACK_1(HelloWorld::playSound, this));
    auto seq = Sequence::create(act1, callback, NULL);
    
    this->addChild(spr);
    spr->runAction(seq);
    
    return true;
}

void HelloWorld::playSound(Ref *sender){   
    CCLOG("play sound");
}
```

##CC_CALLBACK_02
터치 이벤트를 구현할 때 사용한다.
주체와 이벤트를 자동으로 전달한다.

```c++
bool HelloWorld::init(){
    if (!Layer::init()){
        return false;
    }
    
    auto listener = EventListenerTouchOneByOne::create();
    listener->onTouchBegan = CC_CALLBACK_2(HelloWorld::onTouchBegan, this);
    Director::getInstance()->getEventDispatcher()->addEventListenerWithSceneGraphPriority(listener, this);
    
    return true;
}

bool HelloWorld::onTouchBegan(Touch *touch, Event *event){
    CCLOG("click");
    return true;
}
```

##추가
CallFunc 액션과 함께 사용되는 콜백함수는 무조건 CC_CALLBACK_0
그리고 CC_CALLBACK_0 에서 타겟 다음으로 입력한 매개변수는 개수에 상관없이 무조건 전달
 
CallFuncN 액션과 함께 사용되는 콜백함수는 무조건 CC_CALLBACK_1
이것도 역시 타겟 다음으로 입력한 매개변수는 개수와 상관없이 무조건 전달
 
**2개에 차이점은 액션을 실행하는 주체(Node)를 전달하느냐 못하느냐**

CallFuncN 액션은 마지막 N에서 알수 있듯이 액션을 실행하는 주체는 자동으로 전달하며, 자동으로 전달되는 매개변수가 1개가 있기 때문에 CC_CALLBACK_1를 사용해야 함
뒤에 있는 숫자는 콜백 함수를 등록할 때 입력하는 매개 변수와는 상관없이 내가 입력하지 않고도 전달되는 매개변수에 개수를 말하는 것
그래서 호출되는 메소드를 구현할 때에도 CC_CALLBACK_1로 호출한 메소드는 자동으로 액션을 실행한 주체를 받기 때문에 이 부분을 sender라는 이름으로 매개변수로 구현한 것
 
참고로 터치 이벤트를 등록할 때 아래와 같이 사용
TouchListener->onTouchBegan = CC_CALLBACK_2(HelloWorld::onTouchBegan, this);
 
그리고 onTouchBegan() 메소드는 아래와 같이 선언해서 사용
bool onTouchBegan(Touch *touch, Evnet *event);
 
터치 이벤트를 구현할 때에도 콜백함수를 등록할 때 추가로 입력하는 매개변수가 없지만 CC_CALLBACK_2이기 때문에 2개의 매개변수가 자동으로 전달되는 것을 볼 수 있다.

##참고
* [[Cocos2d-x]CC_CALLBACK](http://gnosy1590.tistory.com/17)
* [CC_CALLBACK_0, CC_CALLBACK_1의 차이점|작성자 인자건](http://injakaun.blog.me/220057713284?Redirect=Log&from=postView)