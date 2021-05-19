![image](https://user-images.githubusercontent.com/34429337/118752921-84f22900-b896-11eb-9671-bc8f6de82678.png)
## Description
在指定的範圍內產生數個射線並判斷前方是否有障礙物(玩家)。
## Members
### Detect Degree
偵測角度範圍(0~360)，以移動方向正前方為基準。
### Detect Segment Count
偵測線(Ray)數量，越多偵測越精準，效能越差。
### Detect Range
偵測距離。
### Detect Degree Offset
偵測角度偏差值，預設90度。
### Hits
偵測資料回傳值，可將偵測到的資訊透過區域變數儲存起來給其他節點使用(如:**Avoid**)。