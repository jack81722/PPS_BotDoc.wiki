![image](https://user-images.githubusercontent.com/34429337/118754244-33976900-b899-11eb-9372-b91126bc8495.png)
## Description
尋找指定條件的食物群集，並根據策略找到最優的目標。
## Members
### Target Area
搜尋到的食物區域，可設定為區域變數供其他節點使用(如**MoveToward**、**CastSkill**、**AimTarget**等)
### Seek Type
搜尋策略，分_Nearest_、_Most_與_Random_三種。<br>
* Nearest：依當前座標尋找最近的食物群集
* Most：尋找最多的食物群集
* Random：隨機挑選食物群集