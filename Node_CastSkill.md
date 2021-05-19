![image](https://user-images.githubusercontent.com/34429337/118753643-fe3e4b80-b897-11eb-891e-712503d7fe4e.png)
## Description
朝指定的目標或位置施放指定欄位的技能。
## Members
### Skill Id
技能欄位Id。
### Target
目標，可接受Vector3、FruitArea與Int三種類型。<br>
* Vector3:指定施放座標(可搭配**AimTarget**的回傳值進行預判)<br>
* FruitArea:朝指定食物群集位置(群集中心點)施放技能<br>
* Int:朝指定玩家ID(SeatId)的座標施放指定技能<br>