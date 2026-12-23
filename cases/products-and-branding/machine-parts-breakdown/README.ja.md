# 構成比どおりに部品へ分解した機械

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![ターボファンエンジン、機械式時計、F1マシン、6軸ロボットアームの分解図を並べた2×2グリッド。部品を機械のシルエットに並べ、それぞれにパーセンテージのラベルが付いている。](preview.webp)

*ターボファンエンジン、機械式時計、F1マシン、6軸ロボットアームの分解図を並べた2×2グリッド。部品を機械のシルエットに並べ、それぞれにパーセンテージのラベルが付いている。 [@Gdgtify](https://x.com/Gdgtify/status/2133541721619468514)*

## ワークフロー

4台の機械 → 部品を構成比どおりのサイズに → ラベル付きのシルエット平置き図

*テキストから画像を生成*

## 試し方

1. [FOUR MACHINES] を複雑な機械4台に、[SHAPE] を部品で形作るシルエットに置き換えます。
2. プロンプトを実行します。プロンプトは 16:9 を指定していますが、作者の作例は正方形だったので、アスペクト比を設定で明示します。
3. ラベルをすべて読みます。作者の作例では部品名が2つ重複し、1つはスペルが誤っています。パーセンテージの合計が100にならないこともあります。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

```text
A 2×2 grid at 16:9 for four highly complex machines: [FOUR MACHINES]. In each panel, show a top-down deconstruction of the machine. Lay out every real component, major and trace, at a size proportional to its true share of the whole, so that together the parts form the silhouette of [SHAPE, e.g. the machine itself]. Dominant parts are large, minor parts tiny and trace elements mere specks, so the quantities read like an honest recipe. Let the largest components anchor the layout, keep a clean silhouette edge and leave a generous margin. Give each component its real appearance with a consistent matte finish and soft shadows under a flat overhead softbox, without glare. Put a tiny percentage label beside each component. Avoid equal-sized parts, wrong proportions, missing components, a broken silhouette, overlapping or tilted parts, and hands.
```

## 出典

[@Gdgtify](https://x.com/Gdgtify/status/2133541721619468514)

[製品とブランディング](../../../README.ja.md#category-products-and-branding)
