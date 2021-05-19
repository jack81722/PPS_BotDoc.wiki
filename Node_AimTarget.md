![image](https://user-images.githubusercontent.com/34429337/118753082-cbe01e80-b896-11eb-95fd-58adf229f4f0.png)
## Description
瞄準指定目標或座標，使用偏移值來進行預測，如可以設定遠距離攻擊瞄準敵方移動的方向前方2單位施放。
## Members
### Aim Goal
瞄準結果，將其設成區域變數後供其他節點使用(如**MoveToward**、**CastSkill**)。
### Target Seat
目標玩家編號。
### Offset
目標前方偏移量，如果設定成(0, 0, 1)則為目標朝向正前方1單位距離；如果設定成(5, 0, 0)則為目標朝向正右方5單位距離。