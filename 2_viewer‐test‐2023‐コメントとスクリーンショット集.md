## テスト全体について

- 何度もすみませんが質問です。MDNの実装情報の根拠はなんでしょう？　見落としかもしれませんが、見つけられないので質問しました。（[ogwata 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217702707918278758)）
- MDNのbrowser-compat-dataは  https://github.com/mdn/browser-compat-data でコントリビュータがpull reqすることにより更新されています。詳しくはREADMEに書かれてます。（（[Shinyu 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217706107510984725)）
- なるほど、この数年MDNのコンテンツが充実してきた裏には、BCDの存在があったのですね。よく分かりました。（[ogwata 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217713169129144361)）
---
- **「rgb() 関数のコンマなし形式」のテスト結果の扱い**（[shinyu 2024/03/22 GitHub](https://github.com/jagat-xpub/viewer-test-2023/pull/3#issuecomment-2014726196)）
  - 「2-2-5 おもにモダンブラウザー系でサポートされるCSSモジュール」の「rgb() 関数のコンマなし形式」のテスト結果について</br>MURASAKI、Vivliostyle、Thoriumの「OK / N/A」を「OK」に、超縦書の「NG / N/A」を「NG」に直すべき</br></br>epubcsstest.epub とepubcsstest_voyager.epubの両方でテストして「OK / N/A」、「NG / N/A」となっているものについては、「OK」「NG」だけでよいと思います。</br>モダンブラウザ系である MURASAKI、Vivliostyle、Thoriumでは「OK」であるのが当然であるし、古いChromiumの超縦書で「NG」なのも当然です。epubcsstest_voyager.epubでのこのテストは存在しないのと同じことなので、「N/A」を併記する意味はありません。「OK」、「NG」だけに直して注10も付けないほうが見やすくてよいと思います。</br>
  - Thoriumでのテスト結果「OK / NG」と注15の疑問</br>Thoriumでのテスト結果が「OK / NG」で注15が次のように書かれています：</br>15……Windows</br>アプリ（2.3.0）がNG、Macアプリ（2.2.0）がNG</br>スプレッドシート「EPUBリーダー表示チェック（JAGAT次世代パブリッシング研究会）2023」の「Thorium Reader」を見ると、当該項目（45行目）のWindows（G列）は「NG」ですが、Mac（H列）は「OK」となっています。</br>Windowsが「NG」なのが疑問なので、私の方でWindows上のThorium Readerで epubcsstest.epub を開いてテストしてみました。その結果は「OK」です（添付スクリーンショット参照）。</br>「NG」は誤りなのではないでしょうか？</br>そうであれば、「OK / NG」を「OK」に直して注15を削除できます。

スクリーンショット：

![315962639-8f70fb62-051a-45b1-afa9-c046453ac26e](https://github.com/jagat-xpub/viewer-test-2023/assets/31482860/64f6063d-a1f7-4be1-8a01-ee8c4ddb2e1a)

- @ogwata @shinyu</br>お疲れ様です。</br>返信が遅くなり申し訳ありません。</br>私のパソコンではOKと表示されず「__」と表示されていましたのでNGで登録させていただきました。</br>私のパソコンのスペックは、PC（OSはWin11 pro）でThorium Readerのバージョン（v2.4.1）となります。</br>キャプチャー画面のPDFを添付いたします。
私のほうで操作方法などが異なるようであれば、ご連絡いただけると幸いです。</br>よろしくお願いいたします。</br>（[ふるまさ 2024/03/23 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1220981071303151646)）
- 「__」と表示されるのは、epubcsstest_voyager.epub のテストを使ったためでないでしょうか？　epubcsstest_voyager.epub ではVoyager Romancerでクラッシュする不具合が起きるこのテストを無効にしているためそうなります。（[Shinyu 2024/03/23 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1220983850625138748)）
- @shinyu @ふるまさ</br>お答えありがとうございます。</br>古門さん、村上さんがテストファイルについて質問していますが、epubcsstest_voyager.epubによるテストで間違いないでしょうか？</br>村上さんに質問です。epubcsstest_voyager.epubは独自エンジン系向けに作り直したテストだと思います。</br>「モダンブラウザー系であるThorium Readerは、epubcsstest_voyager.epubよりもepubcsstest.epubでテストすべき」という認識でよいのでしょうか？</br>（古門さんのテストがepubcsstest_voyager.epubだった場合に限りますが）</br>もしもそうなら、田嶋さんのテスト結果（H列）を掲載し、古門さんのテスト結果（G列）は掲載しないことにすればよいことになります。（[ogwata 2024/03/23 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1221089589989736448)）

## kobo

- > KoboのiOS版とAndroid版のテスト結果を見ると、iOS版は最新のブラウザ（たぶんiOSに入っているWebKit）で、Android版は2020年ごろのChromiumのようです。分けてもよいかもしれませんね。（[Sinyu  2024/01/31 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1202131967920054272)）
- koboを3つに分けた件を説明しておきたいのですが、「Android版は2020年ごろのChromium」の根拠となったのは、どのモジュールの実装でしょう？<br/>Chrome AndroidにおけるMulti-column Layoutの実装は[2016年、](https://developer.mozilla.org/ja/docs/Web/CSS/column-count#ブラウザーの互換性)同じくcounter-styleの実装は[2021年](https://developer.mozilla.org/ja/docs/Web/CSS/@counter-style#ブラウザーの互換性)で、いずれも違うようです。（[ogwata 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217486966103212052)）
- CSS Cascading and Inheritance Level 4の「プロパティの値 revert」（[Shinyu 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217501806070857809)）
- お答えありがとうございます。<br/>revertの実装を見ると、Safari on iOSが(9.3 /2016-03-21)である一方、Chrome Androidは(84 /2020-07-27)です。<br/>このことから、koboのAndroidアプリのエンジンは2020-07-27以降の実装と考えられる、と言うことでしょうか？<br/>たしかに、他のキーワードの実装も見ると、hwb()の実装はChrome Androidでは(101 /2022-04-26)、Safari on iOSは(15 /2021-09-20)で、この推測と整合します。（[ogwata 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217663466769481778)）
- 「2020-07-27以降」ではなくて以前です。Android版でrevertがNGなのですから。
iOS版はOSに入っているWebKitが使われていると推測します。ブラウザエンジンはそれしか使えない制約がiOSアプリにはあるので。iOS版で、最近のWebKitで使えるはずの機能でNGの項目がある（rgb() 関数のコンマなし形式など）理由は不明です。（[Shinyu 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217667861825327126)）
- （すいません、以降ではなく以前でした）<br/>ありがとうございます。そうすると、なぜ数多くあるCSSモジュールの実装情報の中で、revertの実装はキーになる一方で、hwb()やrgb() 関数のコンマなし形式などは無視してもよいのでしょうか？（[ogwata 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217669715510689823)）
- hwb()についてはiOS版はOKでAndroid版はNGなのでrevertと同様の推測ができます。rgb() 関数のコンマなし形式は「EPUBリーダー表示チェック」の「Kobo」のD列で「N/A」で不明ということです。アプリ側でrgb() 関数のコンマなしを通さないような何かをしているのかもしれません。<br/>それからいま気がついたのですが「viewer-test-2023表作成用」でkobo-1のopacityがNGですが、「EPUBリーダー表示チェック」の「Kobo」のD列ではOKです。（（[Shinyu 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217675786627321907)）
- > hwb()についてはiOS版はOKでAndroid版はNGなのでrevertと同様の推測ができます。
- この部分が分からないのですが、前述のようにhwb()の実装は「Chrome Androidでは(101 /2022-04-26)」です。
これはkobo-2のエンジンが「2020年ごろのChromium」という村上さんの推測と矛盾するのではないでしょうか？（[ogwata 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217681455904329738)）
- 2020年ごろというのはhwb()が実装された「Chrome Androidでは(101 /2022-04-26)」よりも前なので、NGで当然でないですか？（（[Shinyu 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217682139806433320)）
- あ、失礼しました。hwb()はkono-2で「NG」でしたね。たしかに整合します。（[ogwata 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217682796940886026)）