## テストそのものについて

- 「モダンブラウザ系」は、現在ウェブの閲覧に使われているのと同じブラウザエンジンが使われていてそのCSSの機能が利用できるということです。<br/>この定義で疑問が生じるかもしれないのは「超縦書」くらいです。Chromiumを改造して使っているはずなのに、最近のCSS機能が使えません。<br/>古いChromium（たぶん2014年ごろ）がベースに使われているよう（FlexboxはOKだが、CSS変数やGrid LayoutはNG）<br/>Chromiumが使われているということは次の記事で<br/>https://techracho.bpsinc.jp/baba/2017_06_30/42515
超縦書エンジン(C++/Chromium)<br/>という記述があることからわかります。<br/>開発されたのがだいぶ前で、その当時は最新のブラウザエンジンを使っていてもそれからバージョンアップをしていないということでしょう。10年くらい前のブラウザはもはや「モダン」とはいえないでしょう。<br/>現在のWebで普及しているCSS機能が使えるということが条件になるかと思います。<br/>CSSWGで、「Let’s Define CSS 4」という議論があります。CSS 4という定義はこれまで存在しなかったのですが、10年くらい前には「CSS 3」がバズワードになっていて、最新のCSSを表していたのに、それに変わるそれ以降の新しいCSSを表す言葉がないのは不便だから、「CSS  4」「CSS 5」などを定義していこうという議論です。この議論の中での次のコメントに、各年でどのCSS機能が標準となったかがまとめられてます：<br/>https://github.com/w3c/csswg-drafts/issues/4770#issuecomment-585617222<br/>
2017年のCSS variables<br/>2018年のCSS Grid<br/>が、現在Webでとても普及しているCSS機能なので、これらが使えることがモダンブラウザの条件になると思います。（[2023/12/14 @shinyu Slack](https://vivliostyle.slack.com/archives/DN1PNBUBH/p1702522800781299?thread_ts=1702518331.522539&cid=DN1PNBUBH)）
- CSS Compositing and Blending Level 1の「isolation プロパティ」のテストは「mix-blend-mode プロパティ」がOKの場合のみ有効なので、それ以外はNAに直すのが適切でしょう。（[2023/12/29 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1189965324683055134)）
- また、例えば私の担当分の中で「本扉配置指定テスト」「実ページ番号表示テスト」はCSS対応など外部環境側の仕組みに依存して実装されるようなものではないと思うのですが、ここの記述に関しては「各OSで利用できるブラウザエンジンに依拠するもの」「独自レイアウトエンジンで動作するもの」に分けて書く必然性はないようにも思えます（EPUB内部の独自記述プロパティへの対応なので）。（[2024/01/05 @田嶋淳 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1192643896430301235)）
- 「機材名」ですが、WindowsやMacはOSのバージョンだけで十分だと思います。とくにWindowsパソコンはパーツの寄せ集めで作れるので名前は意味がないです。書かなければないなら「不明」でよいです。（[2024/01/08 @shinyu Discord]Z(https://discord.com/channels/1011072514392330254/1052204695998955571/1193586894580240494)）
- 長さの単位のテストで、中黒が表示されるかどうかはエンジンによってリストの表示の違いがあるために変わります。Chromiumでは表示されてWebKitでは表示されません。「OK」の表示があればOKです。<br/>「多分誤り」は最初に作ったepubcsstest.epubの「OK」はCSS Level 2も忠実に実装されていない独自エンジンでは信用できないためです。<br/>「多分誤り」と書いていないものも、独自エンジンのものはepubcsstest.epubの「OK」は信用できません。 epubcsstest_voyager.epubで再テストしないと正しいかどうかわからないということです。（[2024/01/08 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1193595328021147718)）

## Kindle

- [Kindle for PC-Windows](https://cdn.discordapp.com/attachments/1052204695998955571/1194583631428071444/2024-01-10_18.40.21.png?ex=65cc9134&is=65ba1c34&hm=89171ebdd3e2bf6b30f8a2e7b5f9e815de6f3368b091bcdead9451eacc0a0b36&)
- [Kindle for PC-Windows](https://cdn.discordapp.com/attachments/1052204695998955571/1194989759102201866/175.png?ex=65c4d0f0&is=65b25bf0&hm=3d01158db5d78fb53db1de35aaf788a99ee55796769fb801b0a9776c38437239&)
- [Kindle-iPhone](https://photos.app.goo.gl/gANPS1SW8SyAhEH57)
- https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit#gid=0<br/>の「Kindle」のシートにQ列「Kindle Previewer3(Mac)」とR列「Mac」を加えました。最新epubcsstest_voyagerでテストしたものです。KindleのMac版（Version 7.0）はKindle Previewer3(Mac)と同じ結果になっています。エンジンが同じもののようです。（[2023/12/28 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1189849975841095733)）
- KindleのN列とO列「村上（最新epubcsstest_voyagerでテスト）」で、CSS Writing Modes Level 3のテストは3つともOKですが色が赤くなってます。Mac版の最新のKindleのエンジンは-epub-プレフィックスなしのプロパティがサポートされるようになったということです。Windows版のKindleの最新版も試しましたが残念ながらNGでした。ただしKindle Previewer 3 Windows版の最新版は、Mac版と同じになってました。（[2023/12/29 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1189973618420097086)）
- 各CSSモジュールでのチェックする機能の選定は、EPUBリーダーでテストする意味があるかを考えて選んでます。「CSS Level 2, latest revision」(CSS2.1)などすべてチェックするのは大変ですので省いてます。このチェックリストを作るときEPUB 3.0のEPUB 3 CSS Profileは特に意識してませんでしたが、EPUB3をサポートするEPUBリーダーならCSS2.1などのサポートは当然だから必要ないだろうと考えていたというのもあります。（実際はCSS2.1のサポートも不完全で、そのためにCSS2.1の機能が使えるのを前提に作ったテストでは誤判定になるという問題がわかったのですが）（[2023/12/30 @shinyu Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1190341320577921024)）





- [「EPUBリーダー表示チェック（JAGAT次世代パブリッシング研究会）2023」](https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit#gid=0)にKindleのKindle Previewer3(Win)、Windows、Android版アプリ、iPad版アプリを追加しました。<br/>（「iPad版アプリ」は、たぶんiOS版と変わらないと思いますが、iOSとiPadOSは分かれているので「iPad版アプリ」と書きました。iPhoneは持っていないので）<br/>これらのKindleの各OSでのテストで分かったことは、Windows版アプリ（Kindle for PC）だけほかと明らかに違うことです。そのほかの種別はほぼ同じ結果です。<br/>[「viewer-test-2023表作成用」](https://docs.google.com/spreadsheets/d/1n-h88MSGROvjo1JhSJL-JzHD8SP4F-qOo7wiQJPnYv4/edit#gid=0)の「小形（統合前）」にもKindleの追加を入れました。
それから、「メジャーなEPUBリーダーでおもにサポートされている」にCSS Cascading and Inheritance Level 4の「プロパティの値 initial」を追加、
CSS Counter Styles Level 3の「定義済みカウンタースタイル lower-greek」、「定義済みカウンタースタイル katakana」、「定義済みカウンタースタイル katakana-iroha」を「モダンブラウザ系でおもにサポートされているもの」から移動しました。<br/>「小形（統合前）」の表のOK、NGで誤判定と考えられるものは「?」に、疑問なものは「OK(?)」「NG(?)」としました。（[2024/01/10 Slack @shinyu](https://vivliostyle.slack.com/archives/DN1PNBUBH/p1704821202409919)）


- Kindleの一部の種別（MacとAndroidとiPadとiOS）のテスト表示の画面では、灰色で「OK」などが表示される場合がある。これは文字表示を消すためにcolor:whiteの指定をしているのに、Kindleアプリでは白の代わりに灰色で表示するためである。したがって、テストの判定をするとき、灰色で表示された文字は表示されていない扱いにする必要があった（灰色の「OK」はNG扱い。黒の「OK」のあとの灰色の「ではなくてNG」はOK扱い）（[EPUBリーダー表示チェック（JAGAT次世代パブリッシング研究会）2023](https://docs.google.com/spreadsheets/d/1xKDlL4TrMHMa1qq2QsWcXLEGMPjx-JWcTdaw_8KkftE/edit?pli=1#gid=0&range=S1:W1)）。




## kobo

- [kobo-iPhone](https://photos.google.com/share/AF1QipOqX38fNfdG060xHsqG-1F5dBpppajLdjwTmRySo6XU84_vKf3_oq30nhNfMqg0QA?key=MHZYX0ExTzdPVm1mdEZYS2RmMHNCREUzSU1mVkZn)
- [kobo-macOS-1](https://cdn.discordapp.com/attachments/1052204695998955571/1201542636151001138/2024-01-29_23.56.40.png?ex=65ca32c8&is=65b7bdc8&hm=556467f5e35789456b86ff095bf859a53c2167b440d63a601a857801d74eb02b&)
- [kobo-macOS-2](https://cdn.discordapp.com/attachments/1052204695998955571/1201543741123596328/2024-01-30_0.04.15.png?ex=65ca33cf&is=65b7becf&hm=49fbb0258c58b26a8846cc3fe9bb955a9a38a99f2eb84af3695372aaf40c4c03&)
- [kobo-macOS-3](https://cdn.discordapp.com/attachments/1052204695998955571/1201549163125559467/CSSFontLevel3.png?ex=65ca38dc&is=65b7c3dc&hm=52c1f3ce5c2a0dc73385399655bfc290c4c7da7241d54d9776226c4b60493ef3&)
- [kobo-macOS-4](https://cdn.discordapp.com/attachments/1052204695998955571/1201557164507017316/CSSLogicalProp_aValsLevel1.png?ex=65ca404f&is=65b7cb4f&hm=1652383663c7c9e7a92f40f3a2e7c523bc1f60afcf01044ca7747c1515f3481d&)

## honto

- [honto-iPhone](https://photos.app.goo.gl/gANPS1SW8SyAhEH57)


## Kinoppy

- [Kinoppy-Windows-first-letter疑似要素関連（epubcsstest.epub-誤判定）](https://cdn.discordapp.com/attachments/1052204695998955571/1193849130016059392/Kinoppy_firstletter.png?ex=65c9e525&is=65b77025&hm=914162d86b3090f972e8d7422f542cab2032de72cae23962df1ef7c89b73cdbc&)
- [Kinoppy-Windows-first-letter疑似要素関連（epubcsstest_voyager.epub）](https://cdn.discordapp.com/attachments/1052204695998955571/1193877951515742318/Kinoppy_first_letter.png?ex=65c9fffc&is=65b78afc&hm=340267c664bb40f795935e9046f94fe4eb5623cdaa309e0f902caf603d4711fa&)

- Kinoppy のテストで、テストの誤判定でのOKが多いようだったので、epubcsstest_voyager のCSSテストをご判定が起きないように修正をして、Kinoppy Windows版で再テストしました。EPUBリーダー表示チェックのスプレッドシートのKinoppyのWindowsのテストを１列追加しました。「村上（最新epubcsstest_voyagerで再テスト）」と記入。OKだったのは、ほとんどNGになってます。（[2023/12/07 @shinyu Diccord](https://discord.com/channels/1011072514392330254/1052204695998955571/1182265492174536756)）

## BOOK☆WALKER

- BOOK☆WALKERは独自エンジンではなくブラウザエンジンなので、iOSはWebKitで、AndroidはChromiumです。AndroidのChromiumバージョンが少し古いのはKoboのAndroid版の場合と同じです。<br/>https://developer.mozilla.org/en-US/docs/Web/CSS/revert<br/>を見ると revert プロパティは Chrome 84 (2020-07-27)からです。それより少し古いChromiumが動いているということでしょう。<br/>段組についての違いは、Android版のほうは画面の大きさの関係などで段組の表示になっていないということで、段組がNGとなっていて、そのためそれ以下の段組関連テストはN/Aです。（[@shinyu 2024/02/02 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1202893995361959976)）
