- SassはSCSS記法で記述する。
- IDセレクタを使用せず、CLASSセレクタを使用すること。
- 「&」を含んだセレクタで指定する。
- objectディレクトリ以下のファイルは、Blockセレクタごとに１ファイルとする。

***

# Output
- `dist/css/app.css`

# Directory Structure

```
./src/scss
├── app.scss
├── foundation
│   ├── _variables.scss
│   ├── base
│   │   ├── _default.scss
│   │   └── _normalize.scss
│   ├── functions
│   │   ├── _rem.scss
│   │   └── _z-index.scss
│   └── mixins
│       ├── _clearfix.scss
│       ├── _media-queries-only.scss
│       ├── _media-queries.scss
│       ├── _placeholder.scss
│       ├── _responsive_iframe.scss
│       ├── _sprite-image-replace.scss
│       └── _sprite.scss
├── layout
│   ├── _container.scss
│   ├── _footer.scss
│   ├── _header.scss
│   └── _sidebar.scss
└── object
    ├── component
    ├── project
    ├── utility
    ├── vender-extensions
    └── venderes
```

***

# functions
```
font-size: rem(13);
```

```
font-size: 1.3rem;
```
※gulp-pleeeaseでpxは自動出力される

***

# mixins

## sprite

1. src/img/sprite以下にpngファイルを配置する。
2. ファイルの横、縦サイズは必ず偶数値にする。

### 通常使用
spriteフォルダに配置した画像ファイル名を指定する

~~~~
@include sprite-ir($name);
~~~~

### モバイル対応

~~~~
@include sprite-ir($name,$mobile:true);
~~~~