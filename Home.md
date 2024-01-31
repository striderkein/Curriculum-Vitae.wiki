Welcome to the Curriculum-Vitae wiki!

## めも

### 途中で `master` から `main` に変更した

参考:

- [GitHub Pages サイトの公開元を設定する](https://docs.github.com/ja/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [masterからmainに変更する（githubのリモート＆ローカルブランチ）branches - Qiita](https://qiita.com/masakinihirota/items/1a657674e609be112fc6)

そういえばこの変更を行ってから `release-drafter` のエラーが発生するようになった。  
後日調べてみたところ、当該 action はデフォルトブランチが `master` である前提で書かれているとのこと。  
これにより下記のコードが必要になった、ということらしい。

```
commitish: main
```

### LinkedIn への自動通知

Zapier の [この zap](https://zapier.com/editor/207372357/published) を使用。

### semantic version up

#### 方針

いつ、どれをアップデートするのかの素案

* major: 新たな職歴の追加
* minor: 既存の職歴への追記・修正など
* patch: タイポの修正やライブラリアップデートなど、上記以外の変更

### textlint について

[このへん](https://blog.solunita.net/posts/fully-customized-textlint/) を参考にした

## dependencies

- [markdownlint](https://github.com/DavidAnson/markdownlint)

## GitHub Actions

おおむね [テンプレート](https://github.com/kawamataryo/resume-template) どおりなのだが、「手動でタグつけてプッシュする」ってとこだけがわずらわしかったので変更してみた。
変更内容は [ここ](https://github.com/striderkein/Curriculum-Vitae/pulls?q=is%3Apr+release) を参照のこと。

## 今後こんなのが追加できたらいいなっていうやつ（追加するとは言っていない）

```
## 課外活動

### 社外プロジェクト
* [運営に携わっているコミュニティ](そのコミュニティのconnpassやカンファレンスページのリンクとか)
* [副業で携わっているサービス](そのサービスのランディングページのリンクとか)

### 過去の登壇資料
* [Speaker Deck](Speaker Deckの自分の資料のページとか)

### 受賞歴
* [イベント名と受賞した賞](イベントのランディングページのリンクや、結果がわかる記事など)

### 執筆歴
* [書籍の名前](Amazonのリンクとか)
* [Qiita](Qiitaの自分のプロフィールのリンクとか)
* [ネットメディアの記事](記事のリンクとか)
* [SoftwareDesignやWEB+DBのこの月の特集](その月のアーカイブのリンクとか)
* [技術系同人誌](boothのリンクとか自分のサイトの紹介リンクとか)
```