# クライアントのセットアップ

本記事を読む前に以下のタスクを終わらせて下さい

- [x] Minecraft Java Editionのインストール
- [x] OpenJDKのインストール

上記のタスクで分からないことがあれば鯖管まで

## 1. Tailscaleインストール
1. [https://tailscale.com/download](https://tailscale.com/download)からOSに合わせたtailscaleをダウンロード

2. 落としてきたexeファイルを起動してインストール

<img width="577" alt="image" src="https://github.com/user-attachments/assets/d009c36b-c9f0-4a5d-9411-ddce77855997" />

3. インストールが完了したらSign in to your networkを押してブラウザからTailscaleにログイン

<img width="700" alt="image" src="https://github.com/user-attachments/assets/eb9ca3b7-7498-42cf-8102-8495435d6909" />

4. アンケートみたいなのはテキトーに回答

5. 以下のような画面が出ればOK

<img width="700" alt="image" src="https://github.com/user-attachments/assets/2eab678f-0049-477b-ab54-0a7bf304a9ec" />

> # Tailscaleとは
> 簡単に言うとVPN. 端末同士で直接暗号化を行うタイプのVPNでTailscaleはその設定をよしなにやってくれる.
> 
> Talscale Network内では独自のIPが割り振られ、同じTailscale Network内であれば通信できる（ローカルIPでやりとりするのと似ている）
> 
> また、異なるTailscale Networkであっても、デバイス共有機能を使えば通信が可能. よって、ポート開放せずにマイクラ鯖を公開可能（しかも暗号化されるので安心っつーわけですよ）

## 2. modのインストール
## 2.1 Fabric
1. [https://fabricmc.net/use/installer/](https://fabricmc.net/use/installer/)からFabric loaderをダウンロード
- **Download for Windows**を選択

2. ダウンロードしたjarファイルを起動し、以下の設定でインストール。
- Fabric loaderバージョン: `0.15.11`
- Minecraftバージョン **1.20.1**

## 2.2 MODファイル
1. [このgoogle driveリンク](https://drive.google.com/drive/folders/1yzhj1PwvNntn8N7vom3CWsPfmvKskvFV)
に飛んでmods.zipをダウンロード→解凍

2. 中身のjarファイルを作成した起動構成のmodsディレクトリへコピー
