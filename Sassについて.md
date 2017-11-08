# Sass（SCSS）

- SassはSCSS記法で記述する。
- IDセレクタを使用せず、CLASSセレクタを使用すること。
- 「&」を含んだセレクタで指定する

## functions
```
font-size: fz(13);
```

```
font-size: 13px;
font-size: 1.3rem;
```

***

## mixins

### sprite

1. src/img/sprite以下にpngファイルを配置する。
2. ファイルの横、縦サイズは必ず偶数値にする。

#### 通常使用
spriteフォルダに配置した画像ファイル名を指定する

~~~~
@include sprite-ir($name);
~~~~

### モバイル対応

~~~~
@include sprite-ir($name,$mobile:true);
~~~~