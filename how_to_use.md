
<img  alt="image" src="https://github.com/user-attachments/assets/02d37f53-ca22-4c2f-96cc-2ee911c9ebc4" />

## 概要
ローポリマスクビルダーは、ローポリデザインのお面を作るためのWindowsアプリです。  
顔の正面からみた右側の平面に、ローポリ（大きめ三角形）を並べます。  
頂点の高さを設定して立体化します。  
3Dプリンターで印刷可能なSTLファイルを出力します。

## 推奨環境
* Windows11 64bit
* 解像度FullHD(1920x1080)以上のモニタ
* RAM:8GB以上

## インストール
* 最新リリースからlowpoly_mask_builder_vXXX.zipファイルをダウンロード
  * https://github.com/rsna6ce/lowpoly_mask_builder/releases/latest
* ダウンロードしたzipを好きな場所に展開
* 展開したフォルダの中の lowpoly_mask_builder.exe をダブルクリックして実行
## アンインストール
* 展開したフォルダを削除する

## 操作方法
### 起動
* lowpoly_mask_builder.exe をダブルクリックして実行するとウィンドウが表示されます<br>右側の方眼紙の方が編集画面です  
<img alt="lowpoly0022" src="https://github.com/user-attachments/assets/8b8ffef9-0c7c-4487-a7a5-4cecd0abb038" /><br><br>

* (おすすめ設定）オプションメニューから`Preview 3D`をクリックします  
<img  alt="image" src="https://github.com/user-attachments/assets/90d2c242-91e8-46e3-832d-a4db72ebc641" /><br><br>

* 3Dプレビューは独立したウィンドウなので適当な場所に移動できます  
（Previewウィンドウのマウス操作は、左ボタンドラッグは回転、右ボタンドラッグで平行移動、マウスホイールで拡大縮小できます）  
<img alt="image" src="https://github.com/user-attachments/assets/ab7ac90c-c840-4674-ad2a-40e6e69a3a4b" /><br><br>

### 頂点の移動
* 頂点をクリックすると赤い表示で頂点選択状態になります  
<img  alt="image" src="https://github.com/user-attachments/assets/27b8ba88-6de1-411f-b1d0-247d9fc9af9f" /><br><br>

* 頂点をドラッグすると移動できます  
<img alt="image" src="https://github.com/user-attachments/assets/af005adc-b196-43d0-9655-b44393c24008" /><br><br>

* 頂点を選択している状態で、右端のスクロールバーを上げ下げすると、頂点の高さを設定できます  
(Tips:マウスホイールを動してもスクロールバーを動かして高さが設定できるので便利です）  
<img  alt="image" src="https://github.com/user-attachments/assets/bbbdfba5-8ab2-494d-b39a-c341c3b96b27" /><br><br>

### 頂点の削除
* 削除したい頂点を移動して、別の頂点に完全にぴったり重ねます  
<img  alt="image" src="https://github.com/user-attachments/assets/6a41e6d0-f9ec-4415-be13-5144e723d3d8" /><br><br>

* 移動した頂点は、重ねた場所にあった別の頂点に吸収されて消えます  
（Tips:ちょっとでもずれてると吸収されません。わけ分からなくなったら**Ctrl＋Zを押して操作をいったん戻して**もう一度操作してください）　　
<img  alt="lowpoly0007" src="https://github.com/user-attachments/assets/0a2c21e6-2110-43ae-8231-80bc5532905f" /><br><br>

### 三角形の追加
* 三角形を追加したい場所の三角形の辺の中央にマウスを乗せると、線が太くなって辺が準備状態になります 
<img  alt="image" src="https://github.com/user-attachments/assets/47dfc36b-f268-4afc-8cf0-f72c9c5eeccd" /><br><br>

* 辺の中央からドラッグすると、三角形が伸びてきます  
<img  alt="image" src="https://github.com/user-attachments/assets/5e9cbee8-baf1-44ac-8601-f865186bce63" /><br><br>

* マウスを離すと、新しい頂点が配置されて三角形が追加されます  
（Tips:マウスを離す位置を隣の三角形の頂点の上で離すと、三角形が連結されます）  
<img alt="image" src="https://github.com/user-attachments/assets/be909b6d-b017-4f95-9763-7fb9544306b8" /><br><br>

### 三角形の分割
* 三角形に囲まれている辺の中央をクリックする
<img  alt="image" src="https://github.com/user-attachments/assets/980bb51f-a72f-4633-8207-b27727b202b3" /><br><br>

* 三角形が分割されて、新しい辺が２本作られます
<img alt="image" src="https://github.com/user-attachments/assets/f43fd77b-6c54-45be-b76c-d0c3ad84112e" /><br><br>

* 左右の境界ラインにくっついている三角形は、左側の三角形に囲まれてものとして分割します    
<img  alt="image" src="https://github.com/user-attachments/assets/ec34d910-c820-44ed-859d-4f4a6032e602" /><br><br>

* 上下に分割されます  
<img  alt="image" src="https://github.com/user-attachments/assets/a9b8110c-88dd-4e61-9c4a-fed80050bf5b" /><br><br>

### 三角形の削除（穴あけ）
* 削除したい三角形の上にマウスを置いた状態で、`Shift + Delete`キーを押します。確認メッセージは、はいをクリックします  
<img alt="image" src="https://github.com/user-attachments/assets/e01cb208-05f6-43b5-8673-e3b62a350cde" /><br><br>

* 対象の三角形が削除されて穴があきます  
（Tips:お面の目の部分の穴あけなどに使用できます）
<img alt="image" src="https://github.com/user-attachments/assets/7e955541-c512-409b-90ed-ca5206f0eac2" /><br><br>

### エッジの回転（辺の回転）(New!!)
* 回転したい辺の上にマウスを置いた状態で、`Shift`キーを押しながらクリックするとエッジを回転します  
<img  alt="image" src="https://github.com/user-attachments/assets/8f9d29ab-ebb0-4820-8249-116b199763fa" /><br><br>

* エッジを回転しました。もう一度`Shift`＋クリックすると元に戻ります
<img  alt="image" src="https://github.com/user-attachments/assets/248d634a-84b2-40fe-9ca1-54846b017c92" /><br><br>

### 保存と読み込み
* ファイルメニューから`Save as`をクリックすると、デザインを保存することができます
<img  alt="image" src="https://github.com/user-attachments/assets/cd6ee5bf-ec32-4c53-9e2a-bc6d50965fff" /><br><br>


* ファイルメニューから`Open`をクリックすると、保存してあるデザインを読み込むことができます  
<img  alt="image" src="https://github.com/user-attachments/assets/3ccf55e7-d3f7-4bb2-a21f-2042d1bd6cde" /><br><br>

### STLファイルエクスポート
* ファイルメニューから`Export Volume STL`をクリックすると、板の厚さ2mmの3Dプリンター用ファイルを保存することができます
<img  alt="image" src="https://github.com/user-attachments/assets/15ed5cca-4891-441a-9a6d-9a1dc9577dbe" /><br><br>

* 3Dモデリングソフトで開いて確認します（画像はWindows 3D builder）  
適宜分割する加工などを行って、3Dプリンターで印刷します
<img alt="lowpoly0019" src="https://github.com/user-attachments/assets/70d435c5-abb4-4a3e-92f1-a50dce61b07d" /><br><br>

## おまけ機能
### 透過モード
* オプションメニューから`Transparent`をクリックすると、透過モードを使用できます
<img  alt="image" src="https://github.com/user-attachments/assets/9159474a-2c4a-4288-aa2f-71781d2ea4a8" /><br><br>

* ウィンドウが透けて、下のウィンドウが見えるようになります。下書きをなぞってトレースできます
<img alt="lowpoly0021" src="https://github.com/user-attachments/assets/c4d362be-9e5a-4874-8c56-5600a70ad5a4" /><br><br>


### 編集画面のズーム 
* オプションメニューから`Zoom`をクリックすると、編集画面をズーム・解除することができます。  
また、ショートカット機能として、Ctrlキーを押しながら、マウスホイールを上にスクロールすると拡大、下にスクロールすると縮小することができます。  
編集画面の右と下にあるスクロールバーを操作するか、マウスの右ボタンでドラッグすると、画面の表示を移動することができます。  
<img alt="lowpoly_relase0002" src="https://github.com/user-attachments/assets/7588fba4-009c-4548-be9a-05acffeea62d" /><br><br>

### モデルの拡大縮小モード
* エディットメニューから`Scale model`をクリックすると、拡大縮小モードを使用できます  
<img  alt="image" src="https://github.com/user-attachments/assets/bee02f6c-7319-4ed5-9567-d892eef266ff" /><br><br>

* XYZそれぞれの拡大倍率を設定してOKボタンをクリックします  
(Tips: 拡大は、原点O（あごの位置）を起点にして拡大します。エリア外にはみ出す頂点は、エリア内に収まるように制限されます)
<img  alt="image" src="https://github.com/user-attachments/assets/2d3104b1-6f19-4a4e-a2dd-b880b39de0ae" /><br><br>

### モデルの移動モード
* エディットメニューから`Move model`をクリックすると、移動モードを使用できます  
<img alt="image" src="https://github.com/user-attachments/assets/6e9f09ef-76ef-4f2a-bcf8-3f08bd0b9b3d" /><br><br>

* XYZそれぞれの移動量を設定してOKボタンをクリックします  
(Tips: 移動は、すべての頂点を移動します。エリア外にはみ出す頂点は、エリア内に収まるように制限されます)  
<img  alt="image" src="https://github.com/user-attachments/assets/8d82e706-3693-4c68-a933-c3569ae89990" /><br><br>

### 三角形統合
* 3D Previewで赤い三角形が混ざることがあります。そんな時はエディットメニューから`Unify triangle`をクリックしてください
（三角形が裏返ってしまうのは編集アルゴリズムのバグです。Unify triangleで方向をそろえます）
<img alt="image" src="https://github.com/user-attachments/assets/0bdceef4-21f6-40ca-ac54-25cda4ff7de9" />
