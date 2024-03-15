## テストそのものについて

- 「モダンブラウザ系」は、現在ウェブの閲覧に使われているのと同じブラウザエンジンが使われていてそのCSSの機能が利用できるということです。<br/>この定義で疑問が生じるかもしれないのは「超縦書」くらいです。Chromiumを改造して使っているはずなのに、最近のCSS機能が使えません。<br/>古いChromium（たぶん2014年ごろ）がベースに使われているよう（FlexboxはOKだが、CSS変数やGrid LayoutはNG）<br/>Chromiumが使われているということは次の記事で<br/>https://techracho.bpsinc.jp/baba/2017_06_30/42515
超縦書エンジン(C++/Chromium)<br/>という記述があることからわかります。<br/>開発されたのがだいぶ前で、その当時は最新のブラウザエンジンを使っていてもそれからバージョンアップをしていないということでしょう。10年くらい前のブラウザはもはや「モダン」とはいえないでしょう。<br/>現在のWebで普及しているCSS機能が使えるということが条件になるかと思います。<br/>CSSWGで、「Let’s Define CSS 4」という議論があります。CSS 4という定義はこれまで存在しなかったのですが、10年くらい前には「CSS 3」がバズワードになっていて、最新のCSSを表していたのに、それに変わるそれ以降の新しいCSSを表す言葉がないのは不便だから、「CSS  4」「CSS 5」などを定義していこうという議論です。この議論の中での次のコメントに、各年でどのCSS機能が標準となったかがまとめられてます：<br/>https://github.com/w3c/csswg-drafts/issues/4770#issuecomment-585617222<br/>
2017年のCSS variables<br/>2018年のCSS Grid<br/>が、現在Webでとても普及しているCSS機能なので、これらが使えることがモダンブラウザの条件になると思います。（[2023/12/14 @shinyu Slack](https://vivliostyle.slack.com/archives/DN1PNBUBH/p1702522800781299?thread_ts=1702518331.522539&cid=DN1PNBUBH)）
---
- WebでのCSSの使われ方が大きく変わったのは、CSS変数によってなので、CSS変数が使えるかどうかで分けるのがよさそう。
何年と書く必要はなくて、この数年の間に普及したCSSの機能（CSS変数など）が使えることという定義でよいのでは。（[2023/12/30 @shinyu Discord](https://vivliostyle.slack.com/archives/DN1PNBUBH/p1702523234872479?thread_ts=1702518331.522539&cid=DN1PNBUBH)
---
- CSS Compositing and Blending Level 1の「isolation プロパティ」のテストは「mix-blend-mode プロパティ」がOKの場合のみ有効なので、それ以外はNAに直すのが適切でしょう。（[2023/12/29 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1189965324683055134)）
---
- 各CSSモジュールでのチェックする機能の選定は、EPUBリーダーでテストする意味があるかを考えて選んでます。「CSS Level 2, latest revision」(CSS2.1)などすべてチェックするのは大変ですので省いてます。このチェックリストを作るときEPUB 3.0のEPUB 3 CSS Profileは特に意識してませんでしたが、EPUB3をサポートするEPUBリーダーならCSS2.1などのサポートは当然だから必要ないだろうと考えていたというのもあります。（実際はCSS2.1のサポートも不完全で、そのためにCSS2.1の機能が使えるのを前提に作ったテストでは誤判定になるという問題がわかったのですが）（[2023/12/30 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1190341320577921024)）
---
- また、例えば私の担当分の中で「本扉配置指定テスト」「実ページ番号表示テスト」はCSS対応など外部環境側の仕組みに依存して実装されるようなものではないと思うのですが、ここの記述に関しては「各OSで利用できるブラウザエンジンに依拠するもの」「独自レイアウトエンジンで動作するもの」に分けて書く必然性はないようにも思えます（EPUB内部の独自記述プロパティへの対応なので）。（[2024/01/05 @田嶋淳 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1192643896430301235)）
---
- 「機材名」ですが、WindowsやMacはOSのバージョンだけで十分だと思います。とくにWindowsパソコンはパーツの寄せ集めで作れるので名前は意味がないです。書かなければないなら「不明」でよいです。（[2024/01/08 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1193586894580240494)）
---
- 長さの単位のテストで、中黒が表示されるかどうかはエンジンによってリストの表示の違いがあるために変わります。Chromiumでは表示されてWebKitでは表示されません。「OK」の表示があればOKです。<br/>「多分誤り」は最初に作ったepubcsstest.epubの「OK」はCSS Level 2も忠実に実装されていない独自エンジンでは信用できないためです。<br/>「多分誤り」と書いていないものも、独自エンジンのものはepubcsstest.epubの「OK」は信用できません。 epubcsstest_voyager.epubで再テストしないと正しいかどうかわからないということです。（[2024/01/08 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1193595328021147718)）
- > なぜその結果になるのか不明です。テストに問題があるかもしれません。
テスト結果が疑問なものは新しく別のテストを作って再テストする必要があるかもしれません。
- 「::first-line擬似要素」など、テスト結果に疑問点のあるテストについては、もっと改良したテストを作ってテストし直す必要があるだろうと思います。（[shinyu 2024/02/14 Discord](https://discord.com/channels/1011072514392330254/1204704661655916615/1207171814170689556)）
- この件ですが、「rgb() 関数のコンマなし形式」はN/Aでよいとして、現時点で他にテスト結果が疑問な項目はありますでしょうか？（[ogwata  2024/02/16  Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207981833199951882)）
- 少し疑問なところが残っても、このぐらいでよいのでないでしょうか？（[shinyu 2024/02/16 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207985870460690442)）
- 了解です。程々にしないと終わりません。（[ogwata  2024/02/16  Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207986228088143923)）
---
- みなさん<br/>ようやく表の統合が一通り終わりました。いくつか疑問点は残りましたが、これで文章に取りかかれます。<br/>その過程で、テスト環境のカラムを私なりに修正しました。他の方の表にも関わることなので、詳しく説明します。異論反論があればぜひお聞かせください。では、修正後の表をご覧ください。<br/>https://docs.google.com/spreadsheets/d/1n-h88MSGROvjo1JhSJL-JzHD8SP4F-qOo7wiQJPnYv4/edit?pli=1#gid=1725356077&range=A2<br/>まず、リーダー名をストアなどを参照して、なるべく正確な表記にしました。これにより、従来「Kindle」で一括されていたものが「Kindle Previewer3 (Mac)」「Kindle for PC」「Kindle Fire HD 10 Plus」などに分かれました。これに伴い、従来専用タブレットなどは「機材名」にその名前を記入していましたが、これはリーダー名に移動して、機材名の方には「リーダーと同」とだけ入れることにしました。<br/>今まで製品名がリーダー名にあったり機材名にあったり、はたまたリーダーのバージョン欄にもあったりして混乱していましたが、これでスッキリしたと思います。<br/>その上で「略称」のカラムを新設し（「掲載しなかったテスト環境」では旧来のまま）、テスト結果の表や原稿ではこれを使うことにしました。たくさんあるKindleの類いは「Kindle」で一括されている一方、koboを見ると分かるとおり、略称が3つもあるものもあります。この違いはレイアウトエンジンの違い（独自エンジン／モダンブラウザ系）によるものです。<br/>さらに「種別」を以下の6つに整理しました。<br/>

  - Macアプリ
  - Windowsアプリ
  - Androidアプリ
  - iOSアプリ
  - 専用タブレット
  - ブラウザー・ポリフィル

- アプリというのはそれ自身が実行可能なファイル形式のことです。他方、ブラウザー・ポリフィルというのはそれ自身だけでは実行できず、ブラウザと一体となって動作するものです。たとえばRomancer、BiB/i、Vivliostyle Viewerがそうです。このブラウザー・ポリフィルについては、リーダーver.欄でブラウザ名とそのバージョンも明記することにします。<br/>将来的には、読者が分かりやすいように、大元の「EPUBリーダー表示チェック」の方もこれを反映した名称に変更した方がいいかもしれません。<br/>以上について、ご意見があればぜひお聞かせください。（[ogwata 2024/02/23 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1210266780992536586)）
---
- ところで「Romancer」は独自エンジンなのでChromeのバージョンは関係ないはずです。種別が「ブラウザー・ポリフィル」となってるのも疑問です。
ChromeのバージョンはThorium Readerのですね？　Chromiumのバージョンを入れるなら「Chromium 114」までで十分でしょう。[（Shinyu 2024/03/06 Discord）](https://discord.com/channels/1011072514392330254/1052204695998955571/1214780030874419280)
- たしかに、ブラウザ上で動作はするものの、そのレイアウトエンジンは使っていないので「ブラウザー・ポリフィル」はおかしいですね。となると、「Webアプリ」とするのはいかがでしょうか？（[ogwata 2024/03/06 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1214785006615138395)）
- 普通のブラウザで利用するものはすべて「Webアプリ」でよいと思います。「ブラウザー・ポリフィル」をすべて「Webアプリ」に直すとよいでしょう。サーバー側でレンダリングするものとブラウザー側でレンダリングするものとがあります。（[Shinyu 2024/03/06 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1214801471854481418)）

## Kindle

- https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit#gid=0<br/>の「Kindle」のシートにQ列「Kindle Previewer3(Mac)」とR列「Mac」を加えました。最新epubcsstest_voyagerでテストしたものです。KindleのMac版（Version 7.0）はKindle Previewer3(Mac)と同じ結果になっています。エンジンが同じもののようです。（[2023/12/28 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1189849975841095733)）
---
- KindleのN列とO列「村上（最新epubcsstest_voyagerでテスト）」で、CSS Writing Modes Level 3のテストは3つともOKですが色が赤くなってます。Mac版の最新のKindleのエンジンは-epub-プレフィックスなしのプロパティがサポートされるようになったということです。Windows版のKindleの最新版も試しましたが残念ながらNGでした。ただしKindle Previewer 3 Windows版の最新版は、Mac版と同じになってました。（[2023/12/29 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1189973618420097086)）
---
- 昨日Kindleの各OS版での epubcsstest_voyger.epub を使ったテストを追加しました。<br/>https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit#gid=0<br/>気が付いたことは、現時点の最新版のKindleアプリでは各OS版での差異はあまりなくなっていることです。ただしWindows版アプリ（Kindle for PC）とそれ以外とで若干の違いがありました。<br/>「複数の背景画像」のテスト（横線と縦線の2つの背景画像が合わさって格子柄になっていればOK）で、私のテストしたものではどのOS版でもNGでした。しかし、Kindle for PCでは縦線の背景画像だけは表示され、それ以外のOS版ではまったく背景画像が表示されないという違いがありました（どちらもNGですが）。<br/>ほかの方によるKindleのWindows版でのテストの結果を見て、「複数の背景画像」が「OK」となっているものがあるのが気になりました。そのテストした当時のバージョンでは「OK」だったのでしょうか。 @田嶋　淳 さん、  @木龍美代子 さん、どうだったか分かるでしょうか？<br/>私のところでのKindle for PCでのこのテストの結果のスクリーンショットを添付します（縦線の背景画像しか出ていないのでNG）。（[2024/01/10 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1194583631319027812)）
- [「EPUBリーダー表示チェック（JAGAT次世代パブリッシング研究会）2023」](https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit#gid=0)にKindleのKindle Previewer3(Win)、Windows、Android版アプリ、iPad版アプリを追加しました。<br/>（「iPad版アプリ」は、たぶんiOS版と変わらないと思いますが、iOSとiPadOSは分かれているので「iPad版アプリ」と書きました。iPhoneは持っていないので）<br/>これらのKindleの各OSでのテストで分かったことは、Windows版アプリ（Kindle for PC）だけほかと明らかに違うことです。そのほかの種別はほぼ同じ結果です。<br/>[「viewer-test-2023表作成用」](https://docs.google.com/spreadsheets/d/1n-h88MSGROvjo1JhSJL-JzHD8SP4F-qOo7wiQJPnYv4/edit#gid=0)の「小形（統合前）」にもKindleの追加を入れました。
それから、「メジャーなEPUBリーダーでおもにサポートされている」にCSS Cascading and Inheritance Level 4の「プロパティの値 initial」を追加、
CSS Counter Styles Level 3の「定義済みカウンタースタイル lower-greek」、「定義済みカウンタースタイル katakana」、「定義済みカウンタースタイル katakana-iroha」を「モダンブラウザ系でおもにサポートされているもの」から移動しました。<br/>「小形（統合前）」の表のOK、NGで誤判定と考えられるものは「?」に、疑問なものは「OK(?)」「NG(?)」としました。（[2024/01/10 Slack @shinyu](https://vivliostyle.slack.com/archives/DN1PNBUBH/p1704821202409919)）
  - [Kindle for PC-Windows](https://cdn.discordapp.com/attachments/1052204695998955571/1194583631428071444/2024-01-10_18.40.21.png?ex=65cc9134&is=65ba1c34&hm=89171ebdd3e2bf6b30f8a2e7b5f9e815de6f3368b091bcdead9451eacc0a0b36&)
  - スクリーンショットは、こちらになります。拡大して表示してみたのですが、平網に見えてしまいます。([2024/01/10 @木龍美代子 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1194989759009919048))
  - [Kindle for PC-Windows](https://cdn.discordapp.com/attachments/1052204695998955571/1194989759102201866/175.png?ex=65c4d0f0&is=65b25bf0&hm=3d01158db5d78fb53db1de35aaf788a99ee55796769fb801b0a9776c38437239&)
  - スクリーンショットありがとうございます。これを拡大してみると、縦線だけが見えて、格子柄にはなっていないので「NG」となります。（[2024/01/10 Discord @shinyu](https://discord.com/channels/1011072514392330254/1052204695998955571/1194997557236084776)）
---
- iOSでKindleの追加チェックをしているのですが、やはりWrithing-modeの指定をどうやってもsend-to-kindleでは横書きになるのは変わっていないようです。ベンダープレフィックスを付けない指定を追記しても同じです。（[2024/01/18 @田嶋淳 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1197442040720531539)）
  - Kindle iOS版アプリで、「本扉配置指定テスト　タテ」が横書きになるという問題ですが、CSS Writing Modes Level 3のテスト結果では縦書きになってます（@ふるまさ さんの最新のテスト結果でもそうなっている）。縦書きの指定方法が「本扉配置指定テスト　タテ」とCSS Writing Modes Level 3のテストとで違うのが関係しているかもしれません。<br/>「本扉配置指定テスト　タテ」では、<html … class="vrtl"> によって縦書きが指定されています。このスタイルは style-standard.css で<br/>
```css
.vrtl {
  -webkit-writing-mode: vertical-rl;
  -epub-writing-mode:   vertical-rl;
}
```
と設定されています。<br/>一方、CSS Writing Modes Level 3のテストでは、
```css
html {
  writing-mode: vertical-rl; /* 縦書き */
}
```
によって縦書きが指定されています。「本扉配置指定テスト　タテ」ではプレフィックス付きのプロパティのみ、CSS Writing Modes Level 3のテストでは、プレフィックスなしのプロパティのみを指定しているという違いです。<br/>@田嶋　淳 さん、「本扉配置指定テスト　タテ」のテストにプレフィックスなしの html { writing-mode: vertical-rl; } も指定してテストするとどうでしょうか？（[2024/01/23 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1199168318951653396)）
  - いろいろ試したのですがどうやっても縦書きにならないですね。epubcsstest_voyager.epubではちゃんと縦書きになっているので、そのページのヘッダ部分をまるごと移植してepubhontobiratest_V.epubを修正もしたのですがなぜか横書きになります。もしかするとKindleのサーバ内にキャッシュ的なものが残っていてそれをクリアしない限り古いデータが延々出てくるのかも。（[2024/01/23 @田嶋淳 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1199240885213351938)）
---
- Kindleの一部の種別（MacとAndroidとiPadとiOS）のテスト表示の画面では、灰色で「OK」などが表示される場合がある。これは文字表示を消すためにcolor:whiteの指定をしているのに、Kindleアプリでは白の代わりに灰色で表示するためである。したがって、テストの判定をするとき、灰色で表示された文字は表示されていない扱いにする必要があった（灰色の「OK」はNG扱い。黒の「OK」のあとの灰色の「ではなくてNG」はOK扱い）（[EPUBリーダー表示チェック（JAGAT次世代パブリッシング研究会）2023](https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=0&range=S1:W1)）。
---
- お疲れ様です。<br/>iOS　Kindleでepubの確認を行いました（Voyagerバージョン含めすべてsend-to-kindleを使ってiPhoneに移管）。<br/>https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit#gid=0<br/>私のOK・NGが間違えていると思いますので、キャプチャー画面をアルバムに置きました。<br/>https://photos.app.goo.gl/Yfx7LdnHru4QaFbMA<br/>（[2024/01/21 @ふるまさ Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1198524360370176070)）
  - [Kindle-iPhone](https://photos.app.goo.gl/gANPS1SW8SyAhEH57)
  - キャプチャー画面ありがとうございます。表の私のチェックしたKindleのところに説明を書いたとおり、灰色で「OK」と表示されたのはNGとしなくてはなりません（「@supportsルール」など灰色のOKなのでNG）。それから、長さの単位のテストでは、長方形の枠の幅が横幅いっぱいならNGです（rem以外はNG）。<br/>そのようにしてテスト結果を見ると、私がチェックしてiPadOSでのテスト結果とほぼ同じ結果です。唯一、「::first-line擬似要素」がOKなのが私のiPadOSの結果と違うようです。（[2024/01/21 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1198533550308335726)）
---
- @Wabun001<br/>2つ質問があります（黄色のセル背景色）。
  - ①Kindle for PCのアプリのバージョンを記入願います。<br/>https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=0&range=P5
  - ②以下のアプリのバージョンが複数の機種が記入されています。これは「チェック端末名」にあるKindle Paperwhite Signature Edition(第11世代)以外に、Kindle Paperwhite (第7世代)でもテストをしたという意味でしょうか。もしそうだとしたら、どのテストが前者で、どのテストが後者かを教えてもらえませんか？　ついでに複数の機種にした理由もお教えください。<br/><https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=0&range=I5> （[ogwata 2024/02/27 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1212037976004231259)）
---
- ①バージョンを記載しました。<br/>②以前小形さんに口頭で説明しましたが、Kindle Paperwhite Signature Edition(第11世代)の画面表示ができなくなったからです。Kindle Paperwhite (第7世代)のテスト対象は当該列の198行目を見てください（[Wabun 2024/02/29 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1212567999991517274)）
- ご説明ありがとうございます。何度もすみませんでした。ところで、Kindle Paperwhite Signature Editionのバージョンは分かりませんでしょうか？（[ogwata 2024/02/29 Discord](https://discord.com/channels/1011072514392330254/1212582602498637854/1212639753464193064)）


## kobo

- @Wabun001 <br/>koboの再テストが必要になりました。<br/>https://discord.com/channels/1011072514392330254/1052204695998955571/1199655599504371722<br/>そこで、自分のMacでアプリをインストールして再テストしようとしたところ、テストファイルのインポートでつまづいてしまいました。<br/>調べたところ、koboで購入した以外のEPUBは、kobo専用端末のみでインポートが可能とのこと（その後に同期）。<br/>https://kobo.faq.rakuten.net/detail/000001246<br/>お忙しいところ大変恐縮ですが、仁科さんの方で再テストをお願いできないでしょうか。どうかお願いいたします。（[2024/01/24 @ogwata Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1199655599504371722)）
  - 承知しました。2つめのテスト画面をアップします。画像でOKとあってもOKではないパターンがあれば教えてください。（[2024/01/30 @Wabun001 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1201542636427813073)）
    - [kobo-macOS-1](https://cdn.discordapp.com/attachments/1052204695998955571/1201542636151001138/2024-01-29_23.56.40.png?ex=65ca32c8&is=65b7bdc8&hm=556467f5e35789456b86ff095bf859a53c2167b440d63a601a857801d74eb02b&)
---
- OKの前に中黒が2つあるもの、OKの文字が縦になっているもの、があります。中黒が1つ、あるいは2つだけあるものはNGとしますが、問題あれば教えてください。
- [kobo-macOS-2](https://cdn.discordapp.com/attachments/1052204695998955571/1201543741123596328/2024-01-30_0.04.15.png?ex=65ca33cf&is=65b7becf&hm=49fbb0258c58b26a8846cc3fe9bb955a9a38a99f2eb84af3695372aaf40c4c03&)
- OKの前に中黒が2つあるもの、OKの文字が縦になっているものもOKとしてください。（[2024/01/30 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1201544935371964506)）
- 「参考に」と書かれている「コロン1つの形式」の部分は表に記載しなくて良いでしょうか。（[2024/01/30 @Wabun001 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1201545042070868048)）
- 不要です。コロン2つがNGでコロン1つの旧形式だけOKという実装があるかもしれないと思ってこの参考を入れてました。（[2024/01/30 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1201545528215871538)）
- 赤枠部分で、等幅フォントになっているか微妙なのはOKでしょうか？（[2024/01/30 @Wabun001 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1201549163310100610)）
  - [kobo-macOS-3](https://cdn.discordapp.com/attachments/1052204695998955571/1201549163125559467/CSSFontLevel3.png?ex=65ca38dc&is=65b7c3dc&hm=52c1f3ce5c2a0dc73385399655bfc290c4c7da7241d54d9776226c4b60493ef3&)
- この「@font-face ルール」のテストは、微妙ですね。上の行は font-family: monospace; を指定して、下の行は font-family: "test", monospace; を指定し @font-face で "test" を "CrimsonText" フォントに割り当ててます。見たところ、正しく "CrimsonText" のフォントになっているようなので、「OK」としてよいでしょう。（[2024/01/30 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1201717930526789662)）
- 微妙に枠の天地のサイズと文字の上下位置が違うものはNGですか？（[2024/01/30 @Wabun001 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1201557164716740648)）
  - [kobo-macOS-4](https://cdn.discordapp.com/attachments/1052204695998955571/1201557164507017316/CSSLogicalProp_aValsLevel1.png?ex=65ca404f&is=65b7cb4f&hm=1652383663c7c9e7a92f40f3a2e7c523bc1f60afcf01044ca7747c1515f3481d&)
- はい、NGです。「論理プロパティ block-size」のテストに不備があり、実際はblock-sizeが機能していないのに、上下のボックスが同じ大きさになる場合があることが分かりました。他の論理プロパティがすべてNGでblock-sizeだけがOKになっているものは、誤判定です。すみません。（[2024/01/30 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1201718194981830667)）
- Selectors Level 4のテストはVoyagerでエラーが起きてテストできなかったので、epubcsstest_voyagerでは削除しています。Voyager以外ではエラーなくテストできるかもしれませんが、独自エンジンで実装されている可能性はまずないので、テストしなくてよいでしょう。（[2024/01/30 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1201830534599430175)）
---
- 「EPUBリーダー表示チェック」に記入されたkoboの再テストの結果（J列）を、「viewer-test-2023表作成用」にどう反映させるか質問です。<br/>1. J列だけをkoboのテスト結果とする<br/>2. 他の列も勘案する
- まず、Koboは、iOS・Android版はモダンブラウザ系で、それ以外は独自エンジンで分かれているので、それらは別の扱いにする必要があります。<br/>今回のepubcsstest_voyger.epubで再テストされたMac版の結果と以前のepubcsstest.epubでのMac版のテスト結果を比べると、ほとんど一致しています。違いは以下のみ：<br/>
「::first-line 擬似要素」の結果がNGからOKに変わっている。この理由は、前のテストのNGは誤判定だったことです。前のテストではCSSのvisivilityプロパティを使って「OK」の表示・非表示を変えてるのに対して新しいテストではcolorプロパティを使ってます。この擬似要素で有効なプロパティには制限があると仕様に書かれています：<br/>https://drafts.csswg.org/selectors-3/#first-formatted-line<br/>これによると、colorは有効ですが、visibilityはそうではありません。UAによっては他のプロパティも適用されるとあるので、モダンブラウザではOKになるけれど、独自エンジンのKoboでは::first-line擬似要素にcolorは有効でvisibilityは無効なために、前のテストでNG（誤判定）で新しいテストでOK（正しい判定）になったということです。
  - 「@font-face ルール」（「N/A」になってる）についてはすでに回答したとおり、このテスト結果は「OK」と判定できます。したがって前のテストの結果の「OK」と同じです。
  - 「isolation プロパティ」のテストはその前の「mix-blend-mode プロパティ」がNGであれば意味がないので前のテストも今回のも「N/A」です。
  - 「論理プロパティ block-size」についてはすでに回答したとおり「OK」は誤判定で実際は前のテスト結果と同じ「NG」です。
  - 「論理プロパティ max-block-size」についてはすでに回答しましたが、これは明らかに「NG」ですので、前と同じ結果です。
- 以上から、新しいテストの結果は基本的に前のテストの結果と同じであり、前のテストでは「::first-line」のみ誤判定で「NG」となっていたということが分かりました。（[2024/01/30 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1202123488668942336)）
---
- KoboのiOS版とAndroid版のテスト結果を見ると、iOS版は最新のブラウザ（たぶんiOSに入っているWebKit）で、Android版は2020年ごろのChromiumのようです。分けてもよいかもしれませんね。（[2024/01/30 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1202131967920054272)）
---
- 小形様　皆さま<br/>お世話になっております。<br/>大変遅くなりましたが、iOS　koboでepubの確認を行いました（Voyagerバージョン）。（[20/02/01 @ふるまさ　Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1202426158407356436)）
  - [kobo-iPhone](https://photos.google.com/share/AF1QipOqX38fNfdG060xHsqG-1F5dBpppajLdjwTmRySo6XU84_vKf3_oq30nhNfMqg0QA?key=MHZYX0ExTzdPVm1mdEZYS2RmMHNCREUzSU1mVkZn)
- キャプチャー画面ありがとうございます。以下の修正をしました：
  - 「writing-mode プロパティ vertical-rl」が「NG」とされてましたが、このテスト結果を見ると正しく縦書きになっているので「OK」です。
  - 「@counter-style ルール」が「NG」とされてましたが、テスト結果画面で「OK.」と表示されているので（中黒がそのあとにあるのはこのテストでは正常）「OK」です。
  - 「break-before:column プロパティ」、「break-after:column プロパティ」、「break-inside:avoid プロパティ」が「NG」とされてましたが、これらのテスト結果画面で正しく改段の制御がされている（3段組の中での強制改段と改段禁止が効いている）ので「OK」です。
  - 「orphans1;widows1 プロパティ」、「orphans2;widows2 プロパティ」のテスト結果画面からは、「NG」「OK」が判定できません。ウインドウサイズを自由に変えて改段位置が変わるのを確認できるパソコン以外ではこのテストの判定は難しいです。「?」としました。
  - 「hyphens プロパティ auto」が「NG」とされてましたが、テスト結果画面では正しくハイフネーションがされているのが確認できるので「OK」です。（[2024/01/30 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1202443969192271922)）
- > epubcsstest.epub のほうのテストでOKならばOKでよいでしょう（モダンブラウザ系の場合）
  - そこで質問ですが、モダンブラウザ系のkobo-3は、epubcsstest.epub はNGです。この場合はviewer-test-2023表作成用で統合する際NGにしてよいのでしょうか？<br/>https://discord.com/channels/1011072514392330254/1052204695998955571/1207255973505269840<br/>（[ogwata  2024/02/14  Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207255973505269840)）
- KoboはiOS版とAndroid版のみモダンブラウザ系です。（[shinyu 2024/02/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207258078073061450)）
- 失礼しました。ではNGに統合してよいですね（[ogwata  2024/02/14  Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207273949810008115)）
---
- > KoboはiOS版とAndroid版のみモダンブラウザ系です。
- 上記に関連して質問です。<br/>Kobo Libra 2はテスト結果がMacやWindowsと近似しているので、iOS（kobo-1）、Android（kobo-2）から区別して「kobo-3」にしましたが、あらためて考えてみるとAndroidです。本当に「kobo-3」に入れてしまってよいでしょうか？<br/><https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=396838262&range=H2:H7>（[ogwata  2024/02/14  Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207320729784422410)）
- Kobo Libra 2というのは専用端末ですね？　たとえその専用端末のOSにAndroidが使われていてもAndroid版のKoboアプリとは違うものです。アプリのバージョンの欄をみると、Android版アプリ（F列）は9.4.8.1で、kobo-3（H〜K）はすべて4.37.* で別の系統であることが分かります。（[shinyu 2024/02/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207322634530979871)）
---
- @Wabun001<br/>kobo  Libra 2のアプリバージョン欄を、「4.37.21586（42535ad976, 2023/07/06）」のように記入されています。これについて質問です。<br/>https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=396838262&range=H5<br/>これはテストの途中でアップデートしたことを表しているように思いますが、アップデートした理由はなんでしょう。註に書いておきたいので、その事情をお教えいただけませんか？（[ogwata 2024/02/23 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1210256628054499379)）
- Kobo Libra 2のバージョン（4.38.21908 (fac580f37d, 2023/08/22)）を入れました。遅くなり失礼しました。（[Wabun 2024/02/27 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1211841576188248134)）


## ブック

- iOS版のブックに関しては私もバージョンはわからないので記入していません。OSバージョンと連動でいいのでは。（[2024/01/24 @田嶋淳 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1199494705541562428)）
---
- @shinyu <br/>Appleのブックについて、①MacBook Pro 13-inch, 2019, Four Thunderbolt 3 portsと②MacBookAir M2 2022の2機種を対象に、新旧のテストファイルで再テストしてみました。すると、5月に私がおこなったテストは不十分であったことが分かりました。<br/>（すみません、まずは第2章の範囲内だけです。田嶋さん、仁科さん、必要であれば追加しますが、どうでしょう？）<br/>https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=212733997&range=L2:O7<br/>NGのものだけスクリーンショットをまとめました。<br/>https://paper.dropbox.com/doc/EPUBApple--CJAnR12zbxlff7G2~edq3GLIAQ-rwaEapgWsDLuUp97oawuS<br/>以上、ご確認ください。（[ogwata  2024/02/07  Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1204704661655916615)）
---
- @shinyu<br/>EPUBリーダー表示チェックのうち、同じmacなのに本体やOSが違うと結果が異なってしまう項目の背景色を淡黄色にしました。<br/>これらの結果を、どのように1つに統合すればよいのか、そもそもこの結果は正しいのか、村上さんに確認してもらいたいと思っています。<br/>どうかお願いします。 （[ogwata  2024/02/08  Discord](https://discord.com/channels/1011072514392330254/1204704661655916615/1205072786528276500)）
- WebKitのバージョン（＝Safariのバージョン）が違えば結果が違います。たとえば @counter-style がサポートされたのは Safari 17 (2023年9月)からです。 See: https://developer.mozilla.org/en-US/docs/Web/CSS/@counter-style#browser_compatibility（[shinyu 2024/02/14 Discord](https://discord.com/channels/1011072514392330254/1204704661655916615/1207176941480714271)）

## MURASAKI

- 引き続き、ブックと同じタイプであるMURASAKIのテストに取りかかっています。MURASAKIをMacBook Proで新旧のテストファイルで表示させた結果を追記しました。（ブックと違い、こちらは以前のテスト結果とあまり変わりません）<br/>https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=610814699&range=E2:F7<br/>キャプチャは下記のとおりです。<br/><https://paper.dropbox.com/doc/EPUBMURASAKI--CJGx5kP_wMCHtkdgqL1Rw17UAQ-rwaEapgWsDLuUp97oawuS>（[ogwata 2024/02/08 Discord](https://discord.com/channels/1011072514392330254/1204704661655916615/1205132033605640202)）
- WebKitのバージョン（＝Safariのバージョン）が違えば結果が違います。たとえば @counter-style がサポートされたのは Safari 17 (2023年9月)からです。 See: <https://developer.mozilla.org/en-US/docs/Web/CSS/@counter-style#browser_compatibility>（[shinyu 2024/02/14 Discord](https://discord.com/channels/1011072514392330254/1204704661655916615/1207176941480714271)）


## honto

- 小形さん・村上さん・皆さん<br/>お疲れ様です。古門です。<br/>小形さんが記載いただきました、「hontoはiOS（Android版より「OK」が少し多いので気になる）」とご指摘がありましたので、iPhoneでvoyagerバージョンのCSS仕様適合性テストのepubを再度確認しました（[2024/01/24 @ふるまさ Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1199680058491674664)）
  - [honto-iPhone](https://photos.app.goo.gl/gANPS1SW8SyAhEH57)
  - ありがとうございます。キャプチャー画面を見て私の方で修正をしました。修正したのは以下です：
    - 長さの単位はすべてNG。このテストは長方形の枠の幅が横幅いっぱいならNGです（テストの説明に「次のように青い横長の長方形の枠が…」としてOKの例として途中までの横幅の枠を出していたのですが、横幅いっぱいならNGということも書くべきでした。すみません）
    - 「writing-mode プロパティ vertical-rl」が「NG」とされていたのですが、縦書きの表示になってるので「OK」です。
    - 段組関係は「段組 2段組」がNGならそのあとのテストは無意味なので「-」にしました。
    - 「break-inside:avoid プロパティ」〜「box-decoration-break:clone プロパティ」は、段組が有効でないと判定できないので「-」にしました。
    - 「line-break プロパティ loose」〜「line-break プロパティ anywhere」は、この結果からは判定できないので「-」にしました。（このテストでは10emの幅のボックス内に「ファッション・ショー、」という11文字を入れてどこで改行が起きるかをテストしている。しかし、テスト結果を見ると文字間が詰まった詰め組になっていて、「ファッション・ショー、」の11文字が10emに収まってしまっているのでテストにならない）（[2024/01/24 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1199716114242994206)）
---
- hontoのテスト結果のまとめ方について質問です。<br/>古門さんのiOS再テスト結果と、Androidのテストを比べると、ほぼ同じ結果ですが、以下の項目だけiOSがNG、AndroidがOKです。<br/>::before 擬似要素<br/>::after 擬似要素<br/>長さの単位 ch<br/>長さの単位 rem<br/>長さの単位 vw<br/>長さの単位 vh<br/>長さの単位 vmin<br/>長さの単位 vmax<br/>長さの単位 Q<br/>まとめ方としては、iOS（再テスト）とAndroidを統合して、上記の項目だけ註で違いがあることを説明しようと思いますが、それでよいでしょうか？（[2024/02/01 @ogwata Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1202605708567126026)）
- Android版は再テストはされていないので、「OK」なのは誤判定と考えられます。（[2024/02/01 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1202609024714014803)）
- なるほど、ではiOSの再テストをそのまま掲載すればよいのですね。で、註でAndroidのテスト結果について「誤判定と思われる」と説明する。（[2024/02/01 @ogwata Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1202609345586798692)）


## Kinoppy

- Kinoppyのfirst-letter疑似要素関連のテスト結果です。（[2024/01/08 @田嶋淳 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1193849130188021791)）
  - [Kinoppy-Windows-first-letter疑似要素関連（epubcsstest.epub-誤判定）](https://cdn.discordapp.com/attachments/1052204695998955571/1193849130016059392/Kinoppy_firstletter.png?ex=65c9e525&is=65b77025&hm=914162d86b3090f972e8d7422f542cab2032de72cae23962df1ef7c89b73cdbc&)
  - epubcsstest.epub で「OK」と表示されるのは、誤判定と考えられます。正しく判定されるように修正した epubcsstest_voyager.epub のほうではOKにならないはずです。（[2024/01/08 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1193858252992167948)）
  - なるほど。そのようですね。（[2024/01/08 @田嶋淳 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1193877951750615080)）
  - [Kinoppy-Windows-first-letter疑似要素関連（epubcsstest_voyager.epub）](https://cdn.discordapp.com/attachments/1052204695998955571/1193877951515742318/Kinoppy_first_letter.png?ex=65c9fffc&is=65b78afc&hm=340267c664bb40f795935e9046f94fe4eb5623cdaa309e0f902caf603d4711fa&)
---
- Kinoppy のテストで、テストの誤判定でのOKが多いようだったので、epubcsstest_voyager のCSSテストをご判定が起きないように修正をして、Kinoppy Windows版で再テストしました。EPUBリーダー表示チェックのスプレッドシートのKinoppyのWindowsのテストを１列追加しました。「村上（最新epubcsstest_voyagerで再テスト）」と記入。OKだったのは、ほとんどNGになってます。（[2023/12/07 @shinyu Diccord](https://discord.com/channels/1011072514392330254/1052204695998955571/1182265492174536756)）
---
- > 各CSSモジュールでのチェックする機能の選定は、EPUBリーダーでテストする意味があるかを考えて選んでます。「CSS Level 2, latest revision」(CSS2.1)などすべてチェックするのは大変ですので省いてます。（…）EPUB3をサポートするEPUBリーダーならCSS2.1などのサポートは当然だから必要ないだろうと考えていたというのもあります。（実際はCSS2.1のサポートも不完全で、そのためにCSS2.1の機能が使えるのを前提に作ったテストでは誤判定になるという問題がわかったのですが）（2023/12/30 Shinyu Discord）
- @Sinyu この「CSS2.1のサポートも不完全」とは独自エンジン系のリーダーを指すのでしょうが、具体的にどのリーダーなのでしょう？<br/>誤判定の件を説明する際、よい例になりそうなので経緯を教えてもらえませんか。（ogwata 2024/03/12 Discord）
- Kinoppyのテストで、epubcsstest.epubを使ったテスト結果で「OK」となって、epubcsstest_voyger.epubを使ったテスト結果で「NG」となっているのが、そのような誤判定の例です。<br/>epubcsstest.epub の多くのテストは、CSS2.1のプロパティである`visibility`を使っています。たとえば、Selector 3の「:root擬似クラス」のテストは次のようになっています：

```css
<style>
.OK {
  visibility: hidden;
}
:root #root-pseudo .OK {
  visibility: visible;
}
</style>
<section id="root-pseudo">
  <h2>:root 擬似クラス</h2>
  <ul>
    <li><span class="OK">OK</span></li>
  </ul>
</section>
```
- これで、:root擬似クラスが機能している場合には`visibility: visible`が適用されて「OK」が表示され、そうでない場合には`visibility: hidden`が適用され「OK」が非表示になるはずです。しかし、`visibility: hidden`が機能しない場合は常に「OK」が表示されるため、誤判定になります。（[Shinyu 2024/03/13 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217420182444576809)）

## Voyager

- 「viewer-test-2023表作成用」の整理を続けています。<br/>テストファイルepubcsstest_voyagerは、Voyagerでは使われていないように思いますが、その理由はなんでしょう？<br/>https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=272285188&range=C2:H7 （[ogwata  2024/02/16  Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207974965333459014)）
- VoyagerのAndroid版アプリとWindowsでのテスト（仁科さんによる2023/07/23の）ですが、これはepubcsstest_voyagerを使ったもののはずです。（[shinyu 2024/02/16 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207977775768666113)）
- 今週末作業進めます。voyagerはwindowsは村上さんおっしゃる通りです（[Wabun001 2024/02/16  Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207980289251344384)）


## BOOK☆WALKER

- BOOK☆WALKERは独自エンジンではなくブラウザエンジンなので、iOSはWebKitで、AndroidはChromiumです。AndroidのChromiumバージョンが少し古いのはKoboのAndroid版の場合と同じです。<br/>https://developer.mozilla.org/en-US/docs/Web/CSS/revert<br/>を見ると revert プロパティは Chrome 84 (2020-07-27)からです。それより少し古いChromiumが動いているということでしょう。<br/>段組についての違いは、Android版のほうは画面の大きさの関係などで段組の表示になっていないということで、段組がNGとなっていて、そのためそれ以下の段組関連テストはN/Aです。（[@shinyu 2024/02/02 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1202893995361959976)）

## 超縦書

- @jun_tajima 
超縦書をepubcsstest_voyagerで再テストしました。<br/>https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=1234705026&range=H2:H7<br/>スクリーンショットをまとめました。<br/>https://paper.dropbox.com/doc/EPUB--CJbnxvynVtjtZiQtCwjxladPAQ-xRvsumds960g16uyw4wIP<br/>田嶋さんの5月のテストと比べて、以下の2項目が食い違っています。<br/>::first-line 擬似要素<br/>複数の背景画像<br/>お手数ですが、上記を旧テストファイルで再確認していただけませんか。もし同じ結果ならテストファイルが新しくなったことが食い違いの理由ということになると思います。（[ogwata 2024/02/13 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1206966982810017813)）
- 超縦書テスト結果のスクリーンショットです。超縦書バージョン2.3.1、Windows10 Home 22H2です。（[jun_tajima 2024/02/13 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1206973208431955968)）
  - [その1](https://cdn.discordapp.com/attachments/1052204695998955571/1206973208218173511/01.png?ex=65ddf465&is=65cb7f65&hm=3285a3d3c5af4b64bdc288ccfbf8722c3eb2dc4e093e97010dbf88742a57cc38&)
  - [その2](https://cdn.discordapp.com/attachments/1052204695998955571/1206973207777902592/02.png?ex=65ddf465&is=65cb7f65&hm=25f0d5e195884ed5c5c8f407d07990f090cb43e4af87d134ca76f1229b973f5f&)

## Vivliostyle Viewer

- > テストは引き受けますがどういう形を取ればよいでしょうか？テストファイルアップロード済みのURL等ありますでしょうか？（[jun_tajima 2024/02/13 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1206816178039947344)）
- ありがとうございます！　以下からVivliostyle Viewerで「epubcsstest_voyager」を読めます。<br/>https://vivliostyle.org/viewer/#src=https://github.com/jagat-xpub/epub-css-test/tree/main/epub-exp/epubcsstest_voyager/&bookMode=true&f=epubcfi(/6/8!)<br/>オンライン版のVivliostyle Viewerを使って、GitHub上のepubcsstest_voyagerを読み込む訳です。<br/>詳細は下記をご覧ください。<br/>https://docs.vivliostyle.org/#/ja/vivliostyle-viewer#epub （[@ogwata 2024/02/13 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1206827007187492895)）
- @shinyu こちら、「rgb() 関数のコンマなし形式」はNGで大丈夫でしょうか？（[jun_tajima 2024/02/13 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1206850593558110278)）
 - [rgb() 関数のコンマなし形式](https://cdn.discordapp.com/attachments/1052204695998955571/1206850645743767552/IMG_3608.png?ex=65dd8240&is=65cb0d40&hm=786e8d17237ffe750876886468f21ffe416c0b0ca68ba28f19931d9d3b63a6b2&)
- なぜその結果になるのか不明です。テストに問題があるかもしれません。<br/>テスト結果が疑問なものは新しく別のテストを作って再テストする必要があるかもしれません。
（[@shinyu 2024/02/13 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1206853471614140446)）
- なるほど。再テストは今のテストを一通り終わらせてからの方が良いかと思いますのでお待ちください。<br/>@shinyu これ、margin-inline-startはNGですかね？（[jun_tajima 2024/02/13 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1206859202602082334)）
  - [margin-inline-start](https://cdn.discordapp.com/attachments/1052204695998955571/1206859295409578014/IMG_3609.png?ex=65dd8a4e&is=65cb154e&hm=4c6684f56f0a9fa2643c7f31d8d46eedd50a15863a4fbaba445c1ea4bff83c8c&)
- > @shinyu こちら、「rgb() 関数のコンマなし形式」はNGで大丈夫でしょうか？
  - すみません、epubcsstest_voyager.epub でのこのテストの結果が「--」と表示されるのは、わざとでした。Voyagerで「rgb() 関数のコンマなし形式」があるとエラーが起きてテストができなかったために、このテストは無効にして常に「--」と表示するようにしてました。 （[shinyu 2024/02/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207151420575318067)）
  - なるほど、ということはepubcsstest_voyager.epub における「rgb() 関数のコンマなし形式」は全て「N/A」に変更しないといけませんね。<br/>@shinyu<br/>質問ですが、「rgb() 関数のコンマなし形式」もテストを書き直しますか？（[ogwata  2024/02/14  Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207237612071428096)）
  - epubcsstest.epub のほうのテストでOKならばOKでよいでしょう（モダンブラウザ系の場合）（[shinyu 2024/02/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207237873217183774)）
  - 了解です。epubcsstest_voyager.epubによるテストでは「N/A」としておき、viewer-test-2023表作成用で統合する際、epubcsstest.epub のテストでOKならば「OK」とし、解説でその旨説明するようにしましょう。（[ogwata  2024/02/14  Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1207238721343332382）
  - 「EPUBリーダー表示チェック」で、epubcsstest_voyager.epubによる再テストのうち「rgb() 関数のコンマなし形式」の項目は、Kindle等も含め全てN/Aに変更しようと思います。

## Thorium Reader

- @ふるまさ<br/>Thorium Readerで、「rgb() 関数のコンマなし形式」がNGになっていますが、田嶋さんのテストではOKです。OSが異なるだけでこの項目のみNGになるのは、ちょっと不思議です。<br/>https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=1485835292&range=G45<br/>お忙しいところ申し訳ありませんが、テストファイルepubcsstest.epubで再確認していただけないでしょうか。<br/>また、NGの場合はスクリーンショットもお願いいたします。（[ogwata 2024/02/23 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1210253309911240815)）
  - おはようございます。<br/>返信が遅くなり申し訳ありません。<br/>私のPCで確認したところ「OK」の表示にはなっていませんでした。<br/>キャプチャー画面を添付させていただきます。ご確認のほどよろしくお願いいたします。（[ふるまさ 2024/02/24 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1210715200035102830)）
