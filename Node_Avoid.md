
![image](https://user-images.githubusercontent.com/34429337/118751816-92a6af00-b894-11eb-9840-b838d169223f.png)
## Description
對指定範圍內的障礙物(玩家)進行迴避，將所有射線得到的向量反向後總和得到一個向量，並控制Bot朝向該向量移動。
## Members
### Detect Degree
偵測角度範圍(0~360)，以移動方向正前方為基準。
### Detect Segment Count
偵測線(Ray)數量，越多偵測越精準，效能越差。
### Detect Range
偵測距離。
### Detect Degree Offset
偵測角度偏差值，預設90度。
### Max Avoid Time
最大迴避時間閥值，如果迴避持續超過此閥值時間，
### Min Avoid Distance
最小迴避距離，迴避失敗的依據，迴避失敗後可以搭配**Jump**節點使用
### Hits
取得偵測資訊，從區域變數帶入偵測後的結果進行判斷。