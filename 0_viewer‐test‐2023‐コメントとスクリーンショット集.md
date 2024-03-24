## Kindle

- Kindle Previewerで、段落先頭の外字画像の配置の問題を調べました。
分かったことは、img 要素に display: inline-block の指定があるとこの問題が起きることです。CSSファイル style-standard.css で外字画像のスタイルが次のようになってます。
```
/* 外字画像
---------------------------------------------------------------- */
img.gaiji,
img.gaiji-line,
img.gaiji-wide {
  display:    inline-block;
  margin:     0;
  padding:    0;
  border:     none;
  background: transparent;
}
```
- この  display: inline-block が問題です。これを display: inline に直すとこの問題は起きなくなります。
テストEPUB内の p-007.xhtml に次のstyle要素を追加してテストしたスクリーンショット画像を添付します。
```
<style>
img.gaiji,
img.gaiji-line,
img.gaiji-wide {
  display: inline;
}
</style>
```
![2023-06-27_16 10 41](https://github.com/jagat-xpub/viewer-test-2023/assets/31482860/12c65667-2b5d-4fed-99b6-b5cb03003b57)
- （[Shinyu 2023/06/27 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1123151237425143848)）
- 村上さん　ありがとうございました！　これは見事に修正されますね。これは大変助かります。<br/>元のinline-blockの記述ですが、電書協ガイドのCSSのママですね。CSS 機能一覧 （電書協ガイド ver.1.1.3 ［2015/01/01 更新］）でも添付画像のように記されています。<br/>また、ガイド ver.1.1.3 の仕様書で関係のありそうな記述は、P67に下記があるだけでした。<br/>
ーーーーーーーーーーーーーーー<br/>・ボックスの種類<br/>【CSS class】<br/>class="display-none" : 要素を { display: none; } に指定<br/>class="display-inline" : 要素を { display: inline; } に指定<br/>class="display-inline-block" : 要素を { display: inline-block; } に指定<br/>class="display-block" : 要素を { display: block; } に指定<br/>ーーーーーーーーーーーーーーー<br/>
- （[wabun001 2023/06/27 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1123155960102396006)）
- Kindleでどうして段落先頭の画像が display: inline-block だとこのようなレイアウトになるのかは謎です。img要素は、display: inline でも inline-block でも同じ結果になるべきものです。（img要素はデフォルトでは display: inline。どうして電書協ガイドのCSSでinline-blockにしているのかは分かりません。display:inlineのままでは問題が起きるビュワーがある？）<br/>Kindle＋電書協ガイドのCSSでこの問題が起きて困っているということを関係者たちに知ってもらうためにこのテストは残すべきでしょう（[Shinyu 2023/06/27 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1123159072389206126)）
- 承知しました。では残します。電書協ガイドでinline-blockとしている理由は、角川のXXXXさん？　などがご存じかと思うのですが、個人として関わりがなく、聞けないのが残念です。ちなみにこれはKindle PaperwhiteなどモノクロのKindle ビューワではこの現象は発生していませんでした。Kindleの問題としてもあるのでしょうね。<br/>
大変勉強になりました。ありがとうございます。引き続きよろしくお願いいたします。（[wabun001 2023/06/27 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1123161459979989136)）
- 
