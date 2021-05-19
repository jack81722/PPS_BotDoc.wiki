對場景地圖依指定長寬和解析度網格化後，掃描高度烘焙出RGBA圖與烘焙資訊(長寬高等資訊)。
## 烘焙工具介面
可於Tools->Bot->MapBakery打開此介面；設定好烘焙範圍後，按下Bake並輸入儲存的檔名，工具會產生一張烘焙圖檔與烘焙資訊檔，可將兩個檔案帶進**DectectGroud**節點，Bot會根據兩個檔案提供的資訊做地形判斷。
### Members
* Info:可將烘焙後的資訊重現
* Range:XY表示範圍初始座標，WH表示長與寬(Rect資訊)
* MaxHeight、MinHeight:最高高度值與最低高度值，決定烘焙地圖高度的上下限，Bot會從烘焙圖的RGBA取得對應的浮點數(0~1)並乘算高度取得不精確實際高度
* HieghtColor:決定高度的RGBA通道
![烘焙工具介面](https://user-images.githubusercontent.com/34429337/118750875-ea441b00-b892-11eb-8a74-fd1f31016402.png)
## 烘焙範圍預覽(白色邊線)
![烘焙範圍預覽(白色邊線)](https://user-images.githubusercontent.com/34429337/118750818-c84a9880-b892-11eb-8258-be477f6182a7.png)
## 烘焙圖
烘焙後的圖必須開啟**Read/Write Enabled**
![烘焙出來的圖](https://user-images.githubusercontent.com/34429337/118750681-70139680-b892-11eb-832b-b42450c42592.png)
## 烘焙資訊
![烘焙資訊](https://user-images.githubusercontent.com/34429337/118750715-86b9ed80-b892-11eb-903c-ba15923268a0.png)