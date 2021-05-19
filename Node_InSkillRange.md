![image](https://user-images.githubusercontent.com/34429337/118763319-364e8a00-b8aa-11eb-8e68-83ea40c14aac.png)
## Description
確認指定技能與目標距離是否在技能可命中範圍內。
## Members
### Skill Id
欲施放的技能欄位Id。
### Target
目標，可接受Vector3、FruitArea與Int三種類型。<br>
* Vector3:指定施放座標(可搭配**AimTarget**的回傳值進行預判)<br>
* FruitArea:朝指定食物群集位置(群集中心點)施放技能<br>
* Int:朝指定玩家ID(SeatId)的座標施放指定技能<br>