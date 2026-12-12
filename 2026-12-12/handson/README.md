# ハンズオン・デモ一覧

OSC2026 Fukuoka「Web地図を実装しながら学ぶ地理空間情報のためのOSS」 2026年12月12日

各ページはブラウザで開くだけで動きます。手元で動かす場合は、ファイルをダブルクリックで開くとブラウザの制限でデータが読めないことがあるため、ローカルサーバーか静的サイトのホスティングサービスを使ってください。

## 導入

| ページ | 内容 |
|---|---|
| [leaflet](./chapter0/leaflet/) | Leaflet の最小の地図。ラスタータイルを並べる |

## 第一章 MapLibre GL JS の基礎

| ページ | 内容 | 形式 |
|---|---|---|
| [README](./chapter1/README.md) | 第一章の解説。スタイルとデータ形式 | 資料 |
| [maplibre0](./chapter1/maplibre0/) | 地図を表示する(ラスターの背景) | ハンズオン |
| [maplibre1](./chapter1/maplibre1/) | スタイルを読む。ベクタータイルを表示して、色を変える | ハンズオン |
| [maplibre2](./chapter1/maplibre2/) | GeoJSON を重ねる。属性で見た目を変える | ハンズオン |
| [maplibre3](./chapter1/maplibre3/) | PMTiles を読む | ハンズオン |

## 第二章 データを重ねる

| ページ | 内容 | 形式 |
|---|---|---|
| [README](./chapter2/README.md) | 第二章の解説 | 資料 |
| [maplibre-extrude](./chapter2/maplibre-extrude/) | OpenStreetMap の建物を押し出して立体にする | ハンズオン |
| [maplibre-terrain](./chapter2/maplibre-terrain/) | 標高タイルで陰影と地形を作る | ハンズオン |

## 第三章 deck.gl で大量の点を見る

| ページ | 内容 | 形式 |
|---|---|---|
| [README](./chapter3/README.md) | 第三章の解説 | 資料 |
| [deckgl-points](./chapter3/deckgl-points/) | MapLibre の上に deck.gl を重ね、ダミーの点を表示する | ハンズオン(時間があれば) |

点群(LAS)の読み込みは、[2026-11-13 の教材](https://alt9800.github.io/Seminars/handson/2026-11-13/chapter4/04-pointcloud/)を参照してください。

## データ

| ファイル | 内容 |
|---|---|
| [data/fukuoka-places.geojson](./data/fukuoka-places.geojson) | 福岡の地点(練習用。座標は概略) |
| [data/README.md](./data/README.md) | データの説明と、PMTiles の用意の手順 |
