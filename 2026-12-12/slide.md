---
marp: true
paginate: true
theme: default
style: |
  section {
    font-size: 24px;
    background: #ffffff;
    color: #222222;
    padding: 48px 56px;
  }
  section h1 { font-size: 40px; color: #1a1a1a; }
  section h2 { font-size: 32px; color: #1a1a1a; border-bottom: 2px solid #d0d0d0; padding-bottom: 4px; }
  section h3 { font-size: 26px; }
  section code { background: #f2f2f2; }
  section pre { font-size: 20px; }
  section table { font-size: 21px; }
  section blockquote { color: #555; border-left: 4px solid #bbb; }
  section .small { font-size: 18px; color: #555; }
  section footer { color: #999; }
---

2026/12/12 OSC2026 Fukuoka 2コマ連続ハンズオン

# Web地図を実装しながら学ぶ
## 地理空間情報のためのOSS

Alt9800 / GeoTech Tenjin

---

## 今日の流れ

| 時間 | 内容 |
|---|---|
| 10:00 | 導入: Leaflet から WebGL へ、地図が表示される仕組み |
| 10:10 | 第一章 MapLibre GL JS の基礎 |
| 10:45 | 休憩(15分) |
| 11:00 | 第二章 データを重ねる |
| 11:25 | 第三章 deck.gl で大量の点を見る |
| 11:40 | まとめ |

進行を見て、省略や入れ替えをします。

---

## About Me

- ジャンル: 空間情報系技術者
- 最近は水門を遠隔操作したり、現実空間にオブジェクトを重ねたりしてご飯食べてます。
- 好きなもの : OpenStreetMap、WebGIS(MapLibre、deck.gl、PMTiles など)

---

## 今日のゴール

- Web地図が表示されるまでの部品を、順に説明できる
- AI が生成した地図のコードを見て、「どこを読めばよいか」が分かる
- 手元で動かせる最小のコードを持ち帰る

> コードを書かせる道具が増えた昨今、読むことにコストをかけられるとソフトウェア開発がロバストになるのでは？

---

## 導入: Web地図の部品

1. **タイル**: 地図を小さな正方形に切って、必要な分だけ取ってくる
2. **座標**: 緯度経度と、画面上の位置(Webメルカトル)の対応
3. **スタイル**: 「どのデータを、どう描くか」の指定
4. **データ**: ラスター(画像)か、ベクター(点・線・面)か

この4つが分かると、コードのどこで何が起きているかが見えてきます。

---

## Leaflet から WebGL へ

- Leaflet: ラスタータイルを並べる設計。軽く、導入しやすい
- MapLibre GL JS: WebGL で描く。ベクタータイル、回転・傾き、3D に強い
- 【要記入: 利用状況の数字と、取得日・取得元(例: npmtrends)】
- 【要記入: 新規採用がWebGL系に移っていることを示す事例】


---

## ラスタータイルとベクタータイル

| | ラスタータイル | ベクタータイル |
|---|---|---|
| 中身 | 画像(PNG、JPEG) | 点・線・面と属性(MVT形式) |
| 見た目の変更 | 配信側で決まる | 手元のスタイルで変えられる |
| 回転・傾き | 画像が回る | 描き直すので、文字が読める |
| 代表 | 地理院タイル | OpenFreeMap、PMTiles |

---

## エンジンの選び方(今日の範囲)

| 道具 | 得意なこと | 今日の扱い |
|---|---|---|
| Leaflet | ラスター、簡単な地図 | 導入で見る |
| MapLibre GL JS | ベクタータイル、スタイル、3D | **中心(約7割)** |
| deck.gl | 大量データの可視化 | 時間があれば |
| CesiumJS | 地球規模の3D | 紹介のみ |

---

## 環境の確認

- 資料のURL: 【要記入: GitHub Pages の公開URL】
- ブラウザだけで動きます(インストール不要)
- 手元で動かす場合は、ファイルをダブルクリックせず、ローカルサーバー経由で開く
- 通信が不安定な場合は、配布した手元データを使います

---

## 第一章
# MapLibre GL JS の基礎

---

## 第一章の流れ

| ページ | 内容 |
|---|---|
| maplibre0 | 地図を表示する(ラスターの背景) |
| maplibre1 | スタイルを読む。ベクタータイルを表示して、色を変える |
| maplibre2 | GeoJSON を重ねる。属性で見た目を変える |
| maplibre3 | PMTiles を読む |

---

## スタイル(style JSON)の構造

```js
{
  version: 8,
  sources: { /* データの置き場 */ },
  layers:  [ /* どのデータを、どう描くか(下から順に重なる) */ ]
}
```

- **source**: データの種類と場所(raster、vector、geojson、raster-dem)
- **layer**: 描き方(fill、line、circle、symbol、fill-extrusion …)

---

## データ形式の見取り図

| 形式 | 使いどころ |
|---|---|
| GeoJSON | 小さなデータ。人が読める。そのまま配布できる |
| ベクタータイル(MVT) | 大きなデータを、必要な分だけ取る |
| PMTiles | タイルを1ファイルにまとめる。サーバー不要で置ける |
| ラスタータイル | 画像の地図(地理院タイルなど) |

---

## 第二章
# データを重ねる

---

## 第二章の流れ

| ページ | 内容 |
|---|---|
| maplibre-extrude | OpenStreetMap の建物を、高さの属性で押し出す |
| maplibre-terrain | 標高タイルで、陰影と地形を作る |

<span class="small">建物の高さは、OSMの属性から計算された値です。高さのない建物は仮の値になります。</span>

---

## 第三章
# deck.gl で大量の点群を見てみよう ！ 

---

## MapLibre の上に deck.gl を重ねる

- MapLibre: 地図(背景、スタイル)
- deck.gl: その上に、大量のデータの層を載せる
- 同じ視点(動かし方)で、2つが連動する

第三章の点データは、練習用に生成したダミーです。点群(LAS)の読み込みは、教材トップの11/13の教材も参考になるかも。

---

## まとめ: AIが生成した地図コードを読むときの確認点

1. どの**エンジン**とバージョンか(CDN の URL を見る)
2. **背景地図**は何か(ラスターか、ベクターか、どんなデザインか)
3. **データ**はの配信元は？(URL、形式、座標系)
4. 表示が崩れたら: タイルが取れているか(ネットワーク)、座標の順序(経度, 緯度)、ズームの範囲
5. **ライセンスと出典**の表記

---

## 参考リンク

- MapLibre GL JS: https://maplibre.org/
- OpenFreeMap: https://openfreemap.org/
- PMTiles: https://docs.protomaps.com/pmtiles/
- deck.gl: https://deck.gl/
- 国土地理院タイル: https://maps.gsi.go.jp/development/ichiran.html
- 前回(11/13)の教材: https://alt9800.github.io/Seminars/handson/2026-11-13/

---

ありがとうございました

質問・感想: 【要記入: 連絡先 / ハッシュタグ #osc26fk】
