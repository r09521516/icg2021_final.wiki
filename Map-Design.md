# 地圖設計


* 環境  
> 經由Mapbox下載地圖，可以選擇自製地圖或是套用真實地景，由於我們的模型需要較為複雜的城市樣貌，因此選擇使用內建package的模擬真實城市景觀作為基本設定。  
> 首先設置經緯度呈現範圍 (,)，將地表和建築物設置Collider以及NavMesh，增加邊界防止出界墜落。
  
  
* 人物  
> NavMeshAgent
> 避開建築物範圍隨機產生人物隨機遊走，形成路上障礙物。
  

  
* 玩家模型  

> Player
> * Player Control Script 
> * Box Collider
> * Rigidbody (use gravity)
> * Mesh Renderer
  

* 食物模型  
<img src="https://github.com/assistantor/icg2020_mid_B/blob/master/picture/carrot.png" width="150" height="200"/>   

> Carrot
> * Entity  
> * Box Collider
> * Rigidbody (use gravity)
> * Mesh Renderer

***
  
>  [Back to Top](https://github.com/r09521516/icg2021_final/wiki/Map-Design#地圖設計)
>  
>> 地圖來源：[Mapbox - Map for Unity](https://www.mapbox.com/unity)  
>> 地圖設置：許苡蕾  
>> 撰寫人：許苡蕾  