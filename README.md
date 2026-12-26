# KM-BASIC (MachiKania) for VS Code

MachiKaniaのKM-BASIC（`.BAS`ファイル）用のVS Code拡張です。
命令・関数・ラベル・クラス／メソッド・文字列・数値・`REM`コメントなどを
色分けします。大文字・小文字のどちらで書いても色が付きます。

## インストール

1. [Releases](https://github.com/momoji-san/vscode-km-basic/releases)から
   `km-basic-0.1.0.vsix`をダウンロードします。
2. VS Codeで`Ctrl+Shift+P`を押し、`Extensions: Install from VSIX...`を選んで
   ダウンロードしたファイルを指定します。
3. 再起動を求められたら、VS Codeを開き直します。

`.BAS`を開いて右下が`Visual Basic`になっている場合は、VS Code標準の
Visual Basicの`.bas`が優先して認識されています。右下の`Visual Basic`(言語モードの選択) をクリックし、
`Configure File Association for '.BAS'...`を選んでから`KM-BASIC`を選んでください。
作業フォルダの`.vscode/settings.json`に次を書いても良いです
（[examples/settings.json](examples/settings.json)）。

```json
{
    "files.associations": {
        "*.bas": "km-basic",
        "*.BAS": "km-basic"
    }
}
```

## できること

- シンタックスハイライト
  - 制御命令（`IF`／`FOR`／`WHILE`／`DO`／`GOTO`／`GOSUB`など）
  - 宣言（`USEVAR`／`DIM`／`USECLASS`／`FIELD`／`METHOD`など）
  - 一般命令・グラフィック命令・ファイル命令・入出力命令・ネットワーク命令
  - 組み込み関数（`CHR$`／`SIN#`／`SYSTEM$`など、`$`・`#`付きも含む）
  - ラベル定義と`GOTO`／`GOSUB`の飛び先、クラス名、メソッド呼び出し
    （`O.FQUERY#(...)`、`WGET::FORSTRING$(...)`の形）
  - 文字列（中の`%d`などの書式や`\r`などのエスケープも色分け）、
    数値（`123`、`10.5`、`2e-3`、`$FF`、`0xFF`）、行番号、`REM`コメント
- `Ctrl+/`で`REM`コメントを付ける／外す
- 括弧`()`と引用符`""`の自動補完
- `IF`／`FOR`／`WHILE`／`DO`ブロックの折りたたみと自動インデント
- スニペット：`if`、`ifelse`、`for`、`while`、`do`、`sub`、`usevar`、`usegraphic`

動作確認用の[examples/SAMPLE.BAS](examples/SAMPLE.BAS)も入っています。

## kmbasic.pyで実行する

別途公開している PC版 KM-BASICインタプリタ
[kmbasic-emu](https://github.com/momoji-san/kmbasic-emu)と組み合わせると、
開いている`.BAS`をVS Codeからそのまま実行できます。

[examples/tasks.json](examples/tasks.json)を作業フォルダの
`.vscode/tasks.json`に置くと下記が可能です。（`kmbasic.py`が作業フォルダ直下にある前提）

- `Ctrl+Shift+B` … Type PUで実行
- タスク一覧から`KM-BASIC: 実行 (Type P)` … Type Pで実行

さらに、
[examples/keybindings.json](examples/keybindings.json)の内容を、 VS Codeで`Ctrl+Shift+P`を押し、
`Preferences: Open Keyboard Shortcuts (JSON)`で追加すると、
`.BAS`編集中だけ`F4`でType PU、`Shift+F4`でType P実行になります。
MachiKaniaの実機のF4キーと同じ感覚で使えます。

## おすすめ設定（任意）

KM-BASICのファイルだけインデントを半角スペース1つにする例です。
`Ctrl+Shift+P`でコマンドパレットを開き、`Preferences: Open User Settings (JSON)`を選ぶ  
開いた`settings.json`の一番外側の{ }の中に、下記を追加

```json
"[km-basic]": {
    "editor.tabSize": 1,
    "editor.insertSpaces": true,
    "editor.detectIndentation": false
}
```

日本語（CKNJ12など）を含むファイルは、文字コードがUTF-8（BOMなし）に
なっていることを確認してください。

## アンインストール

拡張機能ビュー（`Ctrl+Shift+X`）で`KM-BASIC (MachiKania)`を開き、
`Uninstall`を選んでください。
