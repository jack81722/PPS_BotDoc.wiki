![image](https://user-images.githubusercontent.com/34429337/118754530-df40b900-b899-11eb-920e-f55ba41c60e6.png)
## Description
根據指定條件搜尋目標玩家(不論Bot或真人)，並根據策略找到最優的目標玩家。
## Members
### Target Seat
目標玩家，可設定成區域變數供其他節點使用(如**MoveToward**)
### Seek Strategy
尋找玩家的優先條件(策略)，有Low/HighHP、Nearest/Farthest、Low/HightAtk及Random共7種策略。<br>
* Low/HighHP：優先尋找低HP或高HP玩家
* Nearest/Farthest：優先尋找距離近或距離遠的玩家
* Low/HightAtk：優先尋找攻擊力低或高的玩家
* Random：隨機尋找玩家
### Filter
過濾尋找到的玩家，有Friendly、Enemy及Both三種。Friendly用於搜尋友軍玩家；Enemy用於搜尋敵方玩家；Both則是上述兩種都搜尋。