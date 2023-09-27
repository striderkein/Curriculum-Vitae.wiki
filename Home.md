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

## GitHub Actions

おおむね [テンプレート](https://github.com/kawamataryo/resume-template) どおりなのだが、「手動でタグつけてプッシュする」ってとこだけがわずらわしかったので変更してみた。
具体的には `.github/workflows/build-pdf.yml` の下記部分を before から after に変更した。

before:

```
on:
  push:
    tags:
    - 'v*'
```

```
jobs:
  build:
    name: build pdf and upload release
    runs-on: ubuntu-18.04
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2-beta
        with:
          node-version: '14'
      - run: npm install
      - name: build pdf
        run: npm run build:pdf
      - name: create release
        id: create_release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: ${{ github.ref }}
          release_name: Release ${{ github.ref }}
          draft: false
          prerelease: false
      - name: upload Release Asset
        id: upload-release-asset
        uses: actions/upload-release-asset@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          upload_url: ${{ steps.create_release.outputs.upload_url }}
          asset_path: ./docs/README.pdf
          asset_name: resume.pdf
          asset_content_type: application/pdf
```

after:

```
on:
  release:
    types: [published]
```

```
jobs:
  build:
    name: build pdf and upload release
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '16'
      - run: npm install
      - name: build pdf
        run: npm run build:pdf
      - name: build pdf-en
        run: npm run build:pdf-en
      - name: Get release
        id: get_release
        uses: bruceadams/get-release@v1.3.2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      - name: upload Release Asset
        id: upload-release-asset
        uses: actions/upload-release-asset@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          upload_url: ${{ steps.get_release.outputs.upload_url }}
          asset_path: ./docs/README.pdf
          asset_name: Curriculum-Vitae.pdf
          asset_content_type: application/pdf
      - name: upload Release Asset en
        id: upload-release-asset-en
        uses: actions/upload-release-asset@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          upload_url: ${{ steps.get_release.outputs.upload_url }}
          asset_path: ./docs/en/README.pdf
          asset_name: Curriculum-Vitae-en.pdf
          asset_content_type: application/pdf
```

[このドキュメント](https://docs.github.com/ja/rest/releases/assets?apiVersion=2022-11-28#upload-a-release-asset) を参考にした。