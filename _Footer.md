[TOP](https://github.com/Hiroyuki-Moriya/PowerShell_knowledge/wiki)  
---
[スクリプトの個別説明は、Readmeを参照](https://github.com/Hiroyuki-Moriya/PowerShell_knowledge/blob/main/[Memo]PowerShell開発ノート.txt)
---
### V1
* PowerShellの勉強がてら、実際に使えそうなファイル操作スクリプトを作成した  
* 実践を意識した改修はV2で行う 
---
### V1→V2改修
* 動作環境パスを固定文字列としていたが環境パスで取得する
* 起動したPowerShellスクリプト自身はリネーム対象外にする
* スクリプト実行時に 接頭文字、接尾文字、対象ファイル などを指定できるようにする
* 処理開始/終了時のメッセージやログを省略
---
### 気づき
* 変数の大文字小文字の違いに気づかずミスる

