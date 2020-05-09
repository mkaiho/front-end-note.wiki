## 概要
Bulmaに関するメモ。  
[公式リンク](https://bulma.io)

## Bulmaとは
FlexboxベースなCSSフレームワーク。  
フリーかつオープンソースである。  
レスポンシブに対応したデザインの作成もサポートしている。

## レスポンシブ
様々なデバイス（解像度）を考慮して柔軟にレイアウトを変化させることが可能。
[詳細リンク](https://bulma.io/documentation/overview/responsiveness)
### ブレークポイント
5つのブレークポイントが存在する。
- `mobile`:~768px
- `tablet`:769px~
- `desktop`:1024px~
- `widescreen`:1216px~
- `fullhd`:1408px~

## カラー
`is-$color`のような形式で色を指定するためのクラスが用意されている。
[詳細リンク](https://bulma.io/documentation/overview/colors)

## ヘルパー
スタイルを調整するために、ほとんどの要素で使用できるヘルパークラスが用意されている。
[詳細リンク](https://bulma.io/documentation/modifiers/helpers)

## カラーヘルパー
テキストや背景の色を変更するため、ほとんどの要素で使用できるカラーヘルパークラスが用意されている。
[詳細リンク](https://bulma.io/documentation/modifiers/color-helpers)

## タイポグラフィヘルパー
テキストのサイズや色を変更するため、ほとんどの要素で使用できるカラーヘルパークラスが用意されている。
[詳細リンク](https://bulma.io/documentation/modifiers/typography-helpers)

## Columns
カラムレイアウトを構成するためのクラスが提供されている。
各カラム同士の幅は等しく設定される
### 基本
1. カラムレイアウトの親となるコンテナ要素に`colums`を設定する
1. 各カラム要素に`colum`を設定する
```html
<div class="columns">
  <div class="column">
    カラム1
  </div>
  <div class="column">
    カラム2
  </div>
  <div class="column">
    カラム13
  </div>
</div>
```