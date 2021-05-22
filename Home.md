### 操作の流れ
1. パスワードの文字数を決める
1. パスワード作成ボタンを押す
1. 作成されたパスワードが表示される
1. コピーボタンを押すとクリップボードにコピーされる

### 実装の流れ
1. select要素でパスワードの文字数を設定
1. button要素でパスワード作成
1. input要素に作成したパスワードを表示
1. button要素でパスワードをコピーする

```
function addOption() {
 // selectタグを取得する
 var select = document.getElementById("sampleSelect");
 // optionタグを作成する
 var option = document.createElement("option");
 // optionタグのテキストを4に設定する
 option.text = 4;
 // optionタグのvalueを4に設定する
 option.value = 4;
 // selectタグの子要素にoptionタグを追加する
 select.appendChild(option);
}
```