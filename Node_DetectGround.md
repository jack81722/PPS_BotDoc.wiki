![image](https://user-images.githubusercontent.com/34429337/118753791-4a898b80-b898-11eb-9688-ae877a9c2133.png)
## Description
將MapBakery烘焙後的兩個檔案分別帶進MapText與MapInfo，Bot便會以兩個檔案提供的資訊計算前方一定距離的地形斜率。
## Members
### Map Text
烘焙圖
### Map Info
烘焙資訊，必須與烘焙圖成對。
### Detect Distance
偵測距離
### Points
偵測點座標
### Slopes
偵測點座標之間的斜率
### MinSlope/MaxSlope
偵測點座標之間的最小斜率、最大斜率，可搭配**MapSlopeCodition**節點判斷後使用(設定區域變數)。
### Offset
偵測起點偏移值(以當前座標為中心，以當前方向為基準)