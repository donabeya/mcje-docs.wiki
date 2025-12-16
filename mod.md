# MODリスト

主な導入MOD

|ファイル名|概要|バージョン|
|:---|:---|:---|
|create|水車や歯車などを追加する本鯖のメイン工業MOD. アドオンも複数入れてます|6.0.6|
|lightmanscurrency|通貨やATM、ショップなどが追加される経済MOD. くっっっそ多機能|2.2.6.4|
|FarmersDelight|料理系MOD|1.2.9|
|immersive_aircraft|飛行機や飛行船などを追加するMOD. 今回はエリトラが使用不可なので重要な移動手段となる|1.4.1|
|Mekanism|工業MOD. 鉱石を倍加させたり色々なツール類が追加|10.7.17.83|
|camera mod|マイクラ内で写真撮影したり、PNGファイルを壁紙として貼り付けられる||
|Simple Voice Chat|ワールド内で近くにいる人とVCができる||
|Ping Wheel|FPSみたいに画面内にピンが立てられる。他人とも共有可能||

---

# MODの導入方法
## 🦊Neoforge

- [https://neoforged.net/](https://neoforged.net/)からダウンロード
  - Minecraft Version: `1.21.1`
  - Neoforge Version: `21.1.213` ちょっと古いかも？

- インストール後、起動構成を作成しておく

## 🗃️modファイル
どちらかの方法で入れる
### 🔰Google Driveからダウンロード(初心者向き)
1. [ここ](https://drive.google.com/drive/folders/1BNVIz0ZLtmxlmco238q0lV5oa3WciXop)からmods.zipをダウンロード
2. neoforgeの起動構成にコピー

### 🤓Packwiz installで導入(手軽で簡単)
1. 起動構成の`mods`フォルダを削除
2. [packwiz-installer-bootstrap](https://github.com/packwiz/packwiz-installer-bootstrap/)をダウンロード
    - Releaseから最新バージョンをクリック -> Assetsの`packwiz-installer-bootstrap.jar`をクリックして任意の場所にダウンロード
3. ターミナルから上記の場所に移動して以下のコマンドを叩く

```sh
java -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/donabeya/mcje-container/refs/heads/main/release/minecraft/packwiz/pack.toml

```

以上！！！！

---

# ⚙️MOD設定⚙️
> [!TIP]
> MODの設定は任意ですが、快適に遊ぶためには変更しておくことをオススメします！

## lightmanscurrency-client.txt
- `起動構成フォルダ/config/lightmanscurrency-client.txt`の以下の項目を変更

    > - `itemTraderRenderLimit`は商品棚のアイテムをどれだけ描画するか。オススメは2~4
    > - `displayType`は財布を腰に下げている時に表示される金額を
```diff
[quality]
	#Maximum number of items each Item Trader can renderBG (per-trade) as stock. Lower to decrease client-lag in trader-rich areas.
	#Setting to 0 will disable item rendering entirely, so use with caution.
	#Range: 0 -> 2147483647
	#Default: 2147483647
+	itemTraderRenderLimit=2

---中略---

[wallet_hud]
	#Whether an overlay should be drawn on your HUD displaying your wallets current money amount.
	#Default: true
	enabled=true
	
	#The corner of the screen that the overlay should be drawn on.
	#Options: TOP_LEFT, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_RIGHT
	#Default: BOTTOM_LEFT
	displayCorner=BOTTOM_RIGHT
	
	#The position offset from the defined corner.
	#Default: 5,-5
	displayOffset=5,-5
	
	#Whether the wallets contents should be displayed as a coin item, or as value text.
	#Options: ITEMS_WIDE, ITEMS_NARROW, TEXT
	#Default: ITEMS_WIDE
+	displayType=TEXT
```




