- HTMLタグは必ず小文字で記述する。
- 終了タグは必ず記述する。
- Alt属性は必ず記述する。適切な文言がない場合はNull値とする。
- HTMLファイル内では基本的にHTMLのみのマークアップ行い、視覚表現（装飾やアニメーション）は外部ファイル化したCSS、JavaScriptで行う。
- スタイル目的のIDセレクタは使用しないこと。
- CLASSセレクタの命名規則においては、レイアウト要素については、接頭詞「l-」を使用する。また、ブロック要素に対してはBEM記法を用いること。

***

## 参考例

~~~
<div class="l-container">
  <header class="l-header">
    <h1 class="logo">Site</h1>
  </header>
  <div class="block">
    <h2 class="block__title">Title</h2>
    <p class="block__description">Description</p>
  </div>
  <footer class="l-footer">
    <p class="copyright"><small>Copyright &copy; All Rights Reserved.</small></p>
  </footer>
</div>
~~~	

***

## BEM

BEMとは、Block、Element、Modifierの略語
CLASSセレクタの命名規則においては、BEMの命名規則を用いること。

![BEM](http://img-fotki.yandex.ru/get/9347/221798411.0/0_babd8_4e505a88_XXL.png)

> <a href="http://bem.info/method/definitions/">Definitions / Methodology / BEM. Block, Element, Modifier / BEM</a>

- `__` BlockとElementの区切り

- `--` Modifierの区切り

### Element

- Elementは1つまでとする
Elementの階層が深くなるとその分セレクタ名称も長くなるため、可読性及びメンテナンス性が失われるため。

- クラス名がなくてもセレクターで文脈が固定できる場合、要素構造的にそれ以外ありえない場合などは、Elementにおけるクラス名振り分けは省略できるものとする
あるブロック要素内に、例えば「li」要素しか使わないのが決まっているのであれば、クラスを振る必要はないものとする。

- 単語区切りは「-」を利用せず、キャメルケースで繋げること

#### 主なElement使用単語一覧

| 単語       | 説明        |
|:-----------|:------------|
| inner      | wrapに対する内側のコンテナ |
| block      | コンテンツを内包するブロック |
| slider     | スライドコンテンツ |
| next       | 次へナビゲーション |
| prev       | 前へナビゲーション |
| tab        | タブメニュー |
| nav        | ナビゲーション・メニュー |
| list       | リスト |
| item       | 子要素 |
| heading    | 見出しを内包する要素 |
| title      | タイトル |
| subTitle   | サブタイトル |
| content    | コンテンツ |
| description| コンテンツ説明本文 |
| caption    | 画像に対する説明 |
| summary    | コンテンツの概要 |
| note       | コンテンツの補足 |
| text       | 一つの文章 |
| thumb      | コンテンツのサムネイル |
| image      | サムネイル以外の画像要素 |
| banner     | 主にリンクに使用される画像要素 |

***

## Pug

- ファイル間で共通で使用するデータは、setting.jsonでまとめる。

### Output directory
- `./dist/`

### Directory Structure

```
./src/pug
├── inc
│   ├── core
│   │   ├── _base.pug
│   │   ├── _config.pug
│   │   └── _mixin.pug
│   ├── layout
│   │   ├── _footer.pug
│   │   └── _header.pug
│   └── module
├── index.pug
└── setting.json
```
