# 1 ゲーム内容
## 1.1 ゲーム概要
シリアスゲーム・シミュレーションゲーム  
「環境問題の未来」に着目 → ニンゲンを発展させつつ自然環境を維持させる難しさを体験できるゲーム．  
  
＜ゲームストーリー＞  
あなたは一つの島の行く末を見守るカミサマになりました．
島には自然の中で人が発展を遂げようとしています．

## 1.2 ニンゲンの繁殖と、木の消費
ニンゲンは移動をしながらどうぶつと木を消費して繁殖，発展していきます．  
  
↓ゲームの初期地形は、ニンゲンとドウブツと木のみが存在している．  
![image](https://user-images.githubusercontent.com/120199775/207062838-eb6e2bb8-d2e9-4eaa-81f0-53c879ea016c.png)  
  
↓ニンゲンに体力があり、時間経過とともに減っていく．体力が0になると消滅する．  
![image](https://user-images.githubusercontent.com/120199775/207225423-3d96d45d-b5d6-447d-bdf0-d89bccb4d55f.png) 
![image](https://user-images.githubusercontent.com/120199775/207228100-e70b019e-e8e6-443f-89ea-d411daa475e4.png) 
![image](https://user-images.githubusercontent.com/120199775/207226738-f0c44748-f4da-4b6d-8c9f-bf7788e03034.png)
  
↓ドウブツとニンゲンがぶつかると、ニンゲンがドウブツを食べる．ドウブツを食べることでニンゲンの体力は回復する．  
![image](https://user-images.githubusercontent.com/120199775/207064414-750e65e0-2afb-4a6d-8bd4-370c4d6e139c.png)
![image](https://user-images.githubusercontent.com/120199775/207224298-6c8654ed-e541-47fd-8834-67882d00f698.png)
![image](https://user-images.githubusercontent.com/120199775/207228330-1fa1bd85-fda2-4aca-a61b-af631138798d.png)
  
↓体力が一定数以上あり、木にぶつかると．木を家に変える．  
![image](https://user-images.githubusercontent.com/120199775/207236761-e138970d-58d9-4898-88a4-c47bcda5a8a1.png) ![image](https://user-images.githubusercontent.com/120199775/207236808-1dcc6a9d-d752-4b62-a6b1-350045cefe21.png)

↓家は一定時間おきにニンゲンを生む．  
![image](https://user-images.githubusercontent.com/120199775/207244906-a4c89cab-4410-4f60-888c-f009ffdc1dba.png)  
  
↓家には耐久値があり、時間経過とともに減少していく．耐久値が0になると消滅する．  
![image](https://user-images.githubusercontent.com/120199775/207245195-a2587a8a-bd90-4a5f-a6ea-aac1504fdac7.png) 
![image](https://user-images.githubusercontent.com/120199775/207245671-c5f0da77-24b0-4b36-bf31-602fa0c24583.png)
  
↓家は周りに木を消費することで、耐久値を回復できる．  
![image](https://user-images.githubusercontent.com/120199775/207249105-d1485edb-cdf6-4146-aa9a-ae2946b432be.png) ![image](https://user-images.githubusercontent.com/120199775/207249028-c610bc3b-64ad-4f4b-b172-18f8a44db451.png) ![image](https://user-images.githubusercontent.com/120199775/207249156-32a7d5f3-e399-4650-8331-b4fc595a4122.png)

## 1.3 自然ポイントと発展ポイント
ユニットごとに，自然ポイントと発展ポイントが加算されていく．  
ゲーム開始時に目標ポイント数が提示され、その数値になるようにプレイヤーはマップを操作しないといけない．
## 1.4 カミサマカード
カミサマが使用できるカード．カードごとに効果があり，マップに影響を及ぼす．一定時間ごとに手札が増えていく．

# 2 各システム仕様
## 2.1 ゲームタイル（土地）
ゲーム内のタイルの仕様．
### 2.1.1 草原(field)
![image](https://user-images.githubusercontent.com/120199775/207304224-f5273d50-0c1c-4b85-9ac5-bf382070a443.png)  
**タイル名**: 草原  
* 毎秒，0.5%の確率で，そのタイルにユニットが乗っかていないときに限り，ドウブツ(animal)が出現する．

### 2.1.2 海(sea)
![image](https://user-images.githubusercontent.com/120199775/207306052-32cde8cc-7c35-494d-b421-04df3eacce47.png)  
**タイル名**: 海  
* 特殊なユニット以外はこのタイルの上に乗ることは出来ない．

### 2.1.3 焼野原(burnt field)
![image](https://user-images.githubusercontent.com/120199775/207785626-09ba4e4a-e33a-40c7-98c3-f25f68d4d18f.png)  
**タイル名**: 焼野原

## 2.3ゲームユニット
ゲーム内で表示されるユニットの仕様.
### 2.3.1 ニンゲン(human)
![image](https://user-images.githubusercontent.com/120199775/207262245-703c0149-a99b-4bfe-b2ed-a3da41fac8b9.png)  
**ユニット名**: ニンゲン  
**数値**: 発生時の体力[10], 体力上限[20], 発展ポイント[1]  
* 体力が5秒に1ポイントずつ減少していく．
* 体力が0になると消滅する．
* ユニットか海タイル(sea)にぶつかるまで歩き続ける．ぶつかると上下左右ランダムな方向に歩き出す．
* ドウブツ(animal)にぶつかると，ぶつかったドウブツ(animal)を消し，体力が5回復する．
* 体力が15以上の状態で木(tree)にぶつかると，ぶつかった木(tree)を家(house)に変える．

### 2.3.2 ドウブツ(animal)
![image](https://user-images.githubusercontent.com/120199775/207268682-1f0f29d8-37ad-4c0c-92cf-898f8a00cc76.png)  
**ユニット名**: ドウブツ  
**数値**: 発生時の体力[ナシ], 体力上限[ナシ], 自然ポイント[1]  

### 2.3.3 木(tree)
![tree](https://user-images.githubusercontent.com/120199775/206887379-4907dc5b-54f7-4067-b7cb-8f0e5b2f9528.png)  
**ユニット名**：木  
**数値**: 発生時の体力[ナシ], 体力上限[ナシ], 自然ポイント[2]  

### 2.3.4 家(house)
![image](https://user-images.githubusercontent.com/120199775/207271524-9a3a8a93-edc1-4009-9d26-3002f6b13367.png)
**ユニット名**：家    
**数値**: 発生時の耐久値[20], 体力上限[20], 発展ポイント[4]  
* 耐久値が5秒に1ポイントずつ減少していく．
* 体力が10以下になり，家(house)の周り8タイルに木(tree)があると，木(tree)を1つ消し耐久値を5回復する．
* 家(house)の周りに上下左右のどれにニンゲン(human)を配置する場所があれば，5秒に1回ニンゲン(human)を配置する．

### 2.3.5 農場(farm)
![image](https://user-images.githubusercontent.com/120199775/207790713-14c6a768-76cb-43da-a2c9-a5195b6ad794.png)  
**カード名**: 農場
**数値**: 発生時の耐久値[23], 体力上限[23], 発展ポイント[6] 
* 耐久値が5秒に1ポイントずつ減少していく．
* 体力が10以下になり，家(house)の周り8タイルに木(tree)があると，木(tree)を1つ消し耐久値を5回復する．
* ニンゲン(human)の体力減少が5秒に1ポイントから、7秒に1ポイントに変化する。

### 2.3.6 世界樹(world tree)
![image](https://user-images.githubusercontent.com/120199775/208137469-3e688b98-4cb1-4fc8-a970-393273a77f61.png)  
**カード名**: 世界樹
**数値**: 発生時の体力[ナシ], 体力上限[ナシ], 自然ポイント[5] 

### 2.3.5 工場(factory)
![image](https://user-images.githubusercontent.com/120199775/207791040-e84999b6-bc57-4a30-a756-b1d1b8194cd2.png)  
**カード名**: 工場
**数値**: 発生時の耐久値[25], 体力上限[25], 発展ポイント[8] 
* 耐久値が5秒に1ポイントずつ減少していく．
* 体力が10以下になり，家(house)の周り8タイルに木(tree)があると，木(tree)を1つ消し耐久値を5回復する．
* ニンゲン(human)の体力減少が5秒に1ポイントから、10秒に1ポイントに変化する。

## 2.3 カード効果
仕様できるカードの効果
### 2.3.1 恵みの雨
![image](https://user-images.githubusercontent.com/120199775/207826397-7cae6fd8-f983-4f8c-811f-02bfc2cb765f.png)  
**カード名**: 恵みの雨
* 【公開時】ユニットが存在しない草原(field)に1%の確率で木(tree)を出現させる．

### 2.3.2 農業の開始
![image](https://user-images.githubusercontent.com/120199775/207856701-6f949713-e773-4207-b901-3cd2f20dfff5.png)  
**カード名**: 農業の開始
* 【永続】ニンゲン(human)が30%の確率で、家(house)の代わりに農場(farm)を生成するようになる．

### 2.3.3 突然変異
![image](https://user-images.githubusercontent.com/120199775/207863998-bed69c0a-b822-4e7a-af59-a5d0345478d8.png)  
**カード名**: 突然変異
* 【永続】草原(field)が出現させるドウブツ(animal)の確率を0.5%から1%に上昇させる．

### 2.3.4 産業革命
![image](https://user-images.githubusercontent.com/120199775/207867340-0196279b-dc5a-4d49-93ad-5a28d3a7003a.png)  
**カード名**: 産業革命
* 【永続】これから生成される農場(farm)を工場(factory)に変える．

### 2.3.5 雷
![image](https://user-images.githubusercontent.com/120199775/207821520-36f600b8-386c-4668-8e56-60ba54c1723b.png)  
**カード名**: 雷
* 【公開時】ランダムなマス10個のユニットを消し、タイルを焼野原(burnt field)に変換する．

### 2.3.6 隕石
![image](https://user-images.githubusercontent.com/120199775/207817512-b9f57ef1-2dc7-4906-aa1d-978a502d4892.png)  
**カード名**: 隕石
* 【公開時】ランダムなマス25個のユニットを消し、タイルを焼野原(burnt field)に変換する．

### 2.3.7 疫病
![image](https://user-images.githubusercontent.com/120199775/208036879-88706380-82c4-43b0-99e5-6a9d0bf01290.png)  
**カード名**: 疫病
* 【公開時】マップにいるニンゲン(human)を各ユニット30%の確率で消去する．

### 2.3.8 世界樹
![image](https://user-images.githubusercontent.com/120199775/208128296-825624e3-9994-44f2-8434-733900925411.png)  
**世界樹**: 世界樹
* 【公開時】マップ上に１つユニット世界樹(World tree)を生成する．

### 2.3.9 太陽
![image](https://user-images.githubusercontent.com/120199775/208048452-ae70597e-eddc-4e4a-a009-c5852181db40.png)  
**カード名**: 太陽
* 【公開時】ランダムな海タイル(sea)5つを焼野原(burnt field)に変える．

### 2.3.10 豪雨
![image](https://user-images.githubusercontent.com/120199775/208120571-c4a644a8-02e4-4c3e-b643-ec5f70bb2862.png)  
**カード名**: 豪雨
* 【公開時】焼野原(burnt field)をすべて草原(field)に変える．