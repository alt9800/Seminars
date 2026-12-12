# データ

## fukuoka-places.geojson

福岡の5地点(天神駅、博多駅、福岡タワー、大濠公園、福岡城跡)を入れた、練習用の GeoJSON です。座標は概略です。【要確認: 正式な座標に直すか、「概略」のまま使うかを決める】

## fukuoka.pmtiles (未作成)

第一章の maplibre3 で読む PMTiles です。会場の回線に依存しないよう、手元に置いて配布する想定です。

作り方の候補は次のとおりです。【要確認: どちらにするか決める。手順は未検証】

1. Protomaps の公開ビルドから、福岡周辺を切り出す(`pmtiles extract`)
2. OpenStreetMap のデータから、自分でタイルを作る(Planetiler など)

置き場所: `handson/data/fukuoka.pmtiles`(サイズが大きい場合は、リポジトリに入れず、別の置き場所とURLを決める)

## 出典

- 背景地図: [地理院タイル](https://maps.gsi.go.jp/development/ichiran.html)
- ベクタータイル: [OpenFreeMap](https://openfreemap.org/) / © OpenMapTiles / © OpenStreetMap contributors
- 標高: [Mapterhorn](https://mapterhorn.com/attribution)
- deck.gl の点データ: コード内で生成したダミー(実在のデータではありません)
