# 第三章 deck.gl で大量の点を見る

MapLibre は、地図そのもの(背景、スタイル)を描きます。deck.gl は、その上に、大量のデータの層を載せるためのライブラリです。この章では、2つを重ねて使います。

| ページ | 内容 | 形式 |
|---|---|---|
| deckgl-points | MapLibre の上に deck.gl を重ね、ダミーの点を点・ヘキサゴンで表示する | ハンズオン(時間があれば) |

## 考え方

- MapLibre: 地図(背景、スタイル、視点の操作)
- deck.gl: データの層(点、線、集計した柱など)
- 2つは、同じ視点(動かし方)で連動します。`MapboxOverlay` が、その橋渡しをします。

```js
const overlay = new deck.MapboxOverlay({ layers: [ /* deck.gl のレイヤー */ ] });
map.addControl(overlay);
```

## データについて

このページの点は、練習用にコードの中で生成した**ダミー**です。実在のデータではありません。

実際のデータを扱う場合は、次の点を決める必要があります。

- 形式: CSV、GeoJSON、バイナリ(Arrow、Parquet など)
- 点の数: 数万点までは、そのまま描ける。それ以上は、集計(ヘキサゴンなど)や、タイル化を検討する

## 点群(LAS)について

LAS などの点群は、2026-11-13 の教材に例があります。LAS のヘッダを読んで、deck.gl の `PointCloudLayer` で描いています。ファイルが大きいため、このハンズオンでは扱わず、紹介にとどめます。

- [04-pointcloud(2026-11-13)](https://alt9800.github.io/Seminars/handson/2026-11-13/chapter4/04-pointcloud/)

## 【要確認】

- `deck.MapboxOverlay` が、使用する deck.gl のバンドル(CDN版)に含まれているか、当日までに動作を確認する。
