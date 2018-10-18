# PHPStorm側設定
## Languages & Flameworksの設定
"PhpStorm"->"Preferences"を開く。   
サイドバーの"Languages & Frameworks"->"PHP"->"Servers"を選択する。   
"Languages & Frameworks"の"+"をクリックする。  
各項目の設定を以下のように行う。  
```
"Name": laradock（なんでもよい）
"Host": localhost
"Port": 80
"Debugger": Xdebug
"User path mapping": チェックを入れる
パスマッピング（ローカルPCとdockerでリンクされるプロジェクトのパス）
"File/Directory":  project_root/myappの場所を選択(ローカルPC上のlaravelプロジェクトのパス)
"Absolute path on the server": /var/www/myapp(docker上のlaravelプロジェクトのパス)
```

## Debugの設定
"PhpStorm"->"Preferences"を開く。   
サイドバーの"Languages & Frameworks"->"PHP"->"Debug"を選択する。   
"Xdebug"項目中の項目を以下のように設定する。  
```
"Debug port": 9001
```

## PHP Remote Debugの設定
"Run"->"Edit Configurations..."を開く。   
サイドバーの"Defaults"->"PHP Remote Debug"を選択する。  

各項目の設定を以下のように行う。  
```
"Filter debug connection by IDE key": チェックを入れる
"Server": laradock（"Language & Framework"で付けた名前）
"IDE key(session id)": PHPSTORM
```
## 動作確認
実行→PHPデバック接続のリッスンを開始　をON  
実行→PHPスクリプトの最初の行で中断する　をON  
[http://localhost/](http://localhost/)にアクセス  
PHPStorm上でデバッグ状態で止まっていればOK。
