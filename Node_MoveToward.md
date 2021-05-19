![](https://user-images.githubusercontent.com/34429337/118749906-02b33600-b891-11eb-8be5-b98b6a8bc5bd.png)
## Description
使Bot朝指定目標移動。
## Members
### Target Variable
目標變數，可接受Vector3、FruitArea、Int型別。<br>
Vector3:指定移動座標(可搭配**AimTarget**節點取得預判後座標使用)<br>
FruitArea:移動到食物群集位置(群集中心點)<br>
Int:移動到指定玩家ID(SeatId)的座標<br>
### Arrive Distance
抵達距離，Bot會在抵達目標座標的一定距離內回傳成功(success)，<br>
數值越小，精度越高，但在座標經常更動的狀況下，Bot可能會持續追逐而進入失敗的情況。
### Max Arrive Time
最久抵達時間，Bot會在追逐時間達到此門檻值時，放棄追逐(failure)
