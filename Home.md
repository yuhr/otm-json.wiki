# はじめに

このWikiは、OTM-JSONの各項目がそれぞれどういった利用を想定しているのかということや、OTM-JSONに関してよくある質問、そしてこのリポジトリの使い方などを明記しておく場所です。ガイドラインやドキュメンテーションとして使ってください。[人工言語学Wiki](https://conlinguistics.wikia.org/ja/wiki/%E4%BA%BA%E5%B7%A5%E8%A8%80%E8%AA%9E%E5%AD%A6_Wiki)との違いは、OTM-JSONのための専用のWikiである点と、Markdownで書くことができる点です。技術者にとってはWikiaよりも書きやすいのではないかと思います。

## 仕様定義の形式

上流の仕様そのものは、[RFC8610](https://tools.ietf.org/html/rfc8610)、つまりCDDLに則って記述します。誤解を避けるためにはDiscussionsなどにおいてもこれを使うのが望ましいですが、議論を進める上で問題がなさそうなら、各人の書きやすい方式で構いません。

## ブランチの使い方

確定に近づいた仕様は、それぞれのトピックブランチにプッシュしてみてください。ブランチ名やディレクトリ構造の規則などは現状特に存在していません。デフォルトブランチの使い方もまだ定まっていません。

確定した仕様に対しては、そのバージョン専用のブランチ（`v1`、`v2`、⋯⋯）を用意します。必要であれば、上流仕様に対する各種スキーマ定義言語での対応物をコミットしていく形になるでしょう。

## リポジトリ機能の使い分け

- [Discussions](https://github.com/yuhr/otm-json/discussions): 一般の議論、質問、ラフアイデアなど。迷ったらここに書く。
- [Issues](https://github.com/yuhr/otm-json/issues): 細分化した個々のタスク。複数のタスクが単一の大きな目標を構成する場合、マイルストーンを使う。
- [Projects](https://github.com/yuhr/otm-json/projects): 未定。
- [Pull requests](https://github.com/yuhr/otm-json/pulls): 通常利用に従う。スキーマの更新など、リポジトリの内容を実際に変更するもの。