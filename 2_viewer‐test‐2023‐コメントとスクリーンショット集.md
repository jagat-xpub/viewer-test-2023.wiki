## テスト全体について

- 何度もすみませんが質問です。MDNの実装情報の根拠はなんでしょう？　見落としかもしれませんが、見つけられないので質問しました。（[ogwata 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217702707918278758)）
- MDNのbrowser-compat-dataは  https://github.com/mdn/browser-compat-data でコントリビュータがpull reqすることにより更新されています。詳しくはREADMEに書かれてます。（（[Shinyu 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217706107510984725)）
- なるほど、この数年MDNのコンテンツが充実してきた裏には、BCDの存在があったのですね。よく分かりました。（[ogwata 2024/03/14 Discord](https://discord.com/channels/1011072514392330254/1052204695998955571/1217713169129144361)）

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