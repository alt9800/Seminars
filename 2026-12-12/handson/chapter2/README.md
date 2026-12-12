# 第二章 データを重ねる

第一章で、スタイル(ソースとレイヤー)の仕組みを見ました。この章では、公開されているデータを、ソースとして重ねます。

| ページ | 内容 | 形式 |
|---|---|---|
| maplibre-extrude | OpenStreetMap の建物を、高さの属性で押し出す | ハンズオン |
| maplibre-terrain | 標高タイルで、陰影と地形を作る | ハンズオン |

## 建物の押し出し(fill-extrusion)

建物の輪郭は、地図の上ではただの多角形です。これに「高さ」という属性を掛けて上に伸ばすと、箱型の立体になります。

```js
map.addLayer({
  id: 'bldg-3d',
  type: 'fill-extrusion',
  source: 'omt',
  'source-layer': 'building',
  paint: {
    'fill-extrusion-height': ['coalesce', ['get', 'render_height'], 5],
    'fill-extrusion-base':   ['coalesce', ['get', 'render_min_height'], 0]
  }
});
```

- 高さは、OpenStreetMap の `height`、`building:levels` などから計算された値です。
- 高さが登録されていない建物は、仮の値(コード中の `5`)で伸ばしています。
- 押し出しで作れるのは、「底面と天井が平らな箱」までです。

## 標高タイル(陰影と地形)

標高タイルは、見た目は画像ですが、各画素の色(R・G・B)が標高を表しています。MapLibre は、これを読んで、陰影を付けたり、地面を持ち上げたりできます。

- `hillshade` レイヤー: 隣の画素との標高差から、光の当たり方を計算する
- `setTerrain`: 地面そのものを、標高の分だけ持ち上げる

標高タイルの詳しい説明(Terrarium 形式、Mapterhorn)は、[2026-11-13 の第三章](https://alt9800.github.io/Seminars/handson/2026-11-13/chapter3/README.md)を参照してください。

## 【要確認】

- 福岡周辺は平地が多いため、地形の見栄えは、背振山地側(西〜南西)に寄せたほうがよいかもしれません。
- 標高タイルの配信元(Mapterhorn)の利用条件と、出典の表記を確認する。
