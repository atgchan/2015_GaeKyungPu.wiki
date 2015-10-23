1. mainScene 출력
2. MainScene Button_Click -> GameScene 출력
3. GameScene_Init()
     Map 그리기, UI 그리기
4. 클릭하면
     * -> addChild(게임 말)
     * -> rotate 게임 말
4. UI Button_Click -> toggleTurn()


class TileMap_layer
class Tile_sprite

####interface를 맞추자
**auto tileMap = TileMap::create();**
GameScene에서
**this->backLayer->addChild(tileMap);**
하면 맵이 구현되도록 만들자

####tile
* tile은 owner 속성을 가진다.

####player
* 현재 자원
* 최대 자원

setMap() 7 * 9 array로 불러오기
this->backlayer->addChild()

