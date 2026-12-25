<img src="assets/LightViewR.png" width="64" alt="LightViewR アイコン">

# LightViewR　<sub><sup>[👏 Web拍手を送る](https://script.google.com/macros/s/AKfycbwu87NOfI1D063CgzvcfWmPQ9T2pOKdOXh_JVX5nop_zGRQxTA-IVnkT5i3uCxl1rCQSg/exec?app=TGlnaHRWaWV3Ug)</sup></sub>

PDF・Markdown・テキスト・表・HTMLを軽快に開き、検索やページ移動ができるWindows向けビューアです。

**[本体をダウンロード](https://github.com/mezon-web/LightViewR-Releases/releases/download/v0.3.25/LightViewR-v0.3.25.zip)**　｜　v0.3.25・Windows 11 x64・ZIP・約8.7 MB

<sup>[操作ガイド](docs/操作説明.md)　｜　[検証結果](docs/verification/v0.3.25.md)　｜　[更新内容](https://github.com/mezon-web/LightViewR-Releases/releases/tag/v0.3.25)　｜　[変更履歴](CHANGELOG.md)　｜　[リリース一覧](https://github.com/mezon-web/LightViewR-Releases/releases)　｜　[SHA-256](https://github.com/mezon-web/LightViewR-Releases/releases/download/v0.3.25/LightViewR-v0.3.25.zip.sha256)</sup>

Windows 10実機では未検証です。[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。Markdown・HTMLを使う場合は[必要な実行環境](#必要な実行環境)もご確認ください。

## v0.3.25 の主な変更

- **PDF**　画面に表示する範囲と先読みに合わせて画像の保持量を調整し、長い文書を読み進めたときのメモリ使用量を抑えます。連続表示で隣のページを指定すると、その次に表示する範囲も先読みします。
- **テキスト・ログ**　表示と検索で本文を共有します。追記を受け取ったときは、更新が必要な行の情報だけを作り直します。
- **CSV・TSV**　表示する行のセルを必要に応じて取り出します。絞り込みと並べ替えを組み合わせたときも、同じ行を読み直す処理を省きました。
- **Markdown・HTML**　検索を終えた後、スクロールのたびに空の強調表示を作り直す処理を省きました。

![右開きの見開きで、右に4ページ目、左に5ページ目を表示した例](assets/spread-right-0.3.22.png)

## 起動方法

1. ZIPを新しいフォルダーにすべて展開し、`LightViewR-v0.3.25` 内の `LightViewR.exe` を起動します。
2. 「開く」またはドラッグ＆ドロップで文書を開きます。

インストーラー不要のポータブル版です。補助フォルダー `_support` はEXEと一緒に保存してください。設定の保存には展開先への書き込み権限が必要です。

使い方は右端の **「？」／F1** または [操作説明](docs/操作説明.md) で確認できます。

## 必要な実行環境

**Markdown・HTMLの表示**にはMicrosoft Edge WebView2 Runtimeが必要です。[Microsoft公式ページ](https://developer.microsoft.com/ja-jp/microsoft-edge/webview2/) から取得できます。未導入の場合はアプリ内で導入先と再試行を案内します。

.NETとWebView2 RuntimeはZIPに同梱していません。PDF・TXT・LOG・CSV・TSV・JSON・XML・INIの利用ではWebView2を起動しません。

## 対応形式と主な機能

| 形式 | 主な機能 |
| --- | --- |
| PDF | 連続・単ページ・見開き表示、F5更新、サムネイル、ページ移動、文字選択・コピー、検索、しおり目次、文書内リンク、ドキュメントプロパティ |
| Markdown | 表、コードの色分け・コピー、ローカル画像、Mermaid、数式、見出し目次 |
| TXT・LOG | 行番号、検索・コピー、大きな文書の仮想化表示、LOGの追記追従 |
| CSV・TSV | 表表示、見出し固定、列幅変更、全セル検索、セル全文表示・コピー、絞り込み・並べ替え |
| JSON・XML・INI | 色分け、文字コード選択、折り返し、検索・コピー |
| HTML | ローカルの静的HTML、見出し目次、検索・コピー |

全形式でファイル履歴、拡大縮小、検索結果の一覧、読書位置の復元、戻る／進む、F5での更新を利用できます。PDF以外はファイルの保存時にも自動更新します。文書ごとに別のウィンドウが開きます。

対応する斜めのテキスト透かしがあるPDFでは「斜め透かしを非表示」を利用できます。Windows標準OCRが利用できる環境では、画像PDFの現在のページを認識して検索・コピーできます。元のPDFファイルは変更しません。

「検索」は「目次」の右にあります。画面幅に収まらない操作は「…」に入り、ウィンドウを広げるとボタンへ戻ります。

右上の太陽／月でライト／ダークを切り替えられます。設定は再起動後も復元し、PDFの紙面は元の色を保ちます。

Markdown・HTMLの埋め込みスクリプトを実行せず、外部画像を自動取得しません。閲覧専用です。

## PDFのページをめくる

**「見開き」** を押すと2ページずつ並びます。横書きの資料は左開き、縦書きの本は右開きが便利です。「見開き設定」で表紙を単独で表示するか選べます。青い線が付いたページが、OCRやページ番号の対象です。

**「単ページ」** を押すと、今のページ全体が画面に収まります。ホイールで前後のページに移動できます。拡大中はページ内をスクロールし、端でもう一度回すとページが切り替わります。もう一度「単ページ」を押すと、今のページのまま、以前の倍率で連続表示に戻ります。

**「サムネイル」** はどの表示モードでも使えます。一覧だけをスクロールして目的のページを探し、クリックすると本文が移動します。左パネルには目次と検索結果のタブもあります。検索を閉じると、検索前のタブや開閉状態に戻ります。

表示モード、見開き設定、サムネイルの開閉は次に開くPDFにも引き継がれます。読みかけのページと倍率は文書ごとに保存します。

4MiBを超えるPDFは表示と並行して一時コピーを作ります。画面下に準備中の案内がある間は、元ファイルの上書きをお待ちください。保存後は「更新」またはF5で読み直せます。

## 検索結果とセルの内容を確認する

検索中に「一覧」から「前後をプレビュー」を開くと、一致した言葉の前後を読めます。大きなテキストや表では、検索中に使うメモリの再確保も減らしました。

![検索一覧の下に、一致箇所の前後を表示した例](assets/preview-pdf-0.3.22.png)

表の「セル全文」では、一致した部分が強調されます。長い値は「‹」「›」で読み進められます。「全文コピー」は分割した部分を含むセル全体をコピーします。

![表の下に長いセルの値と検索語の位置を表示した例](assets/cell-details-csv-0.3.22.png)

「履歴」から履歴と読書位置の保存を停止できます。以前の記録も削除する場合は「履歴と読書位置を消去…」を選びます。

## 画面

[単ページとサムネイルの表示例](assets/pdf-single-0.3.19.png)と[長いPDFの表示例](assets/scrollbar-0.3.4.png)も確認できます。

![PDFのドキュメントプロパティ](assets/pdf-properties-0.3.15.png)

テーマ切り替えの左に「プロパティ」があります。PDFを開いているときだけ使えます。

検索欄内の×で検索語をクリアできます。右端の×は検索欄を閉じます。

![選択中のページ番号とPDFの検索矩形](assets/input-selection-0.3.14.png)

![検索語のクリア](assets/search-0.3.10.png)

<details>
<summary>表示テーマの比較と以前の画面例</summary>

![PDF検索画面：ライトとダーク](assets/compare-search-0.3.3-design.1.png)

![Markdown画面：ライトとダーク](assets/compare-markdown-0.3.3-design.1.png)

![PDF表示例](assets/viewer.png)

![アプリ内ヘルプ（旧版の表示例）](assets/help.png)

</details>

## 更新と確認

アプリを終了してから新しいZIPを別のフォルダーに展開します。旧版のEXEの隣に `UserData` がある場合は、フォルダーごと新しい `LightViewR.exe` の隣にコピーすると、履歴・読書位置・外観設定を引き継げます。旧保存先の `%LOCALAPPDATA%` からは自動移行しません。

各リリースにZIPの **SHA-256チェックサム** を添付しています。

追記読込や大きな文書の初回表示は、全体照合とCSVの構造検査により時間がかかる場合があります。大きな文書の一時保持には元ファイル相当のディスク空きが必要です。

[検証結果](docs/verification/v0.3.25.md) · [第三者ソフトウェアの表記](THIRD-PARTY-NOTICES.md)

このリポジトリは配布版と利用者向け文書を管理します。第三者ソフトウェアのライセンスは配布ZIP内の `_support/licenses` フォルダーに同梱しています。

リリースに自動表示される「Source code」は、この配布リポジトリの説明書・画像のアーカイブです。アプリ本体は、上記の正式版ZIPから入手してください。

## クレジット

開発・発行　Mezon-R　｜　© 2026 Mezon-R

---

**[Mezon-R 総合カタログ](https://github.com/mezon-web)**　ほかのゲームやWindowsアプリを画像付きで紹介しています。

<!-- 配布案内の更新手順: 実行用Assetは版番号付きのため、次回リリース公開時にREADMEの版番号・直リンク・展開先名を新しいAssetに合わせて更新する。更新内容・過去バージョンへのリンクを残し、匿名のHEADリクエスト等で直リンクの到達先を確認する。GitHub Actionsは使用しない。 -->
