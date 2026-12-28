# ホバーで夜になる SVG の街並みポスター

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![中央で左右に分かれたフラットなイラストの街並み。左は照りつける太陽と桃色の雲の下に高層ビルと青い港が広がり、右は同じ街並みの夜で、三日月、星、点線の星座、水面に映る明かりのついた窓が描かれ、境目にマウスポインターがある。](preview.webp)

*中央で左右に分かれたフラットなイラストの街並み。左は照りつける太陽と桃色の雲の下に高層ビルと青い港が広がり、右は同じ街並みの夜で、三日月、星、点線の星座、水面に映る明かりのついた窓が描かれ、境目にマウスポインターがある。作者の紹介画像は、SVG の昼の状態とホバー時の状態を左右に並べたものです。 [@LyalinDotCom](https://x.com/LyalinDotCom/status/2137216169706660310)*

## ワークフロー

1文のポスターの依頼 → CSS のホバー状態を持つレイヤー構造のベクターコードを生成 → インタラクティブな SVG と PNG プレビュー

*テキストから画像を生成*

## 試し方

1. gemini-api CLI（v0.8.0 以降）をインストールし、有料枠の Gemini API キーを設定します。引用符の中の場面と効果は変えてかまいません。
2. `--task svg_layering` と `--thinking-level high` を付けて実行します。2〜4分ほどで SVG と PNG プレビューが書き出されます。
3. SVG をブラウザで開いてマウスを乗せ、なめらかに切り替わり、離すと元に戻ること、ファイルに script タグや埋め込みのビットマップがないことを確認します。

## 英語プロンプト

*Dmitry Lyalin（@LyalinDotCom）が X の記事で紹介したコマンドをそのまま掲載しています。*

```text
gemini-api image \
  "Make a pure-vector interactive SVG poster of a sunlit city skyline. Using only CSS :hover and no JavaScript, hovering smoothly shifts the sky to night, swaps sun for moon, reveals stars, and lights up building windows." \
  --task svg_layering \
  --thinking-level high \
  --aspect-ratio 3:4 \
  --image-size 2K \
  --out ./skyline-poster.svg
```

## 出典

[@LyalinDotCom](https://x.com/LyalinDotCom/status/2137216169706660310)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
