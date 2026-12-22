# 参考：実際の作業に近い問題での結果

実施日：2026-12-07〜22

> **42問のうち40問は、問題文・正解・回答を公開していません。** 個人の開発の記録やコードを元に作った問題です。
> 残りの2問は、D に含まれる [cfix-01・cfix-02](../QUESTIONS.md) で、問題と正解を公開しています。
> 40問の点数は第三者が確かめられないので、参考値として見てください。

## 問題の分類（各6問、全42問）

| 分類 | 内容 | 自動採点の方法 |
|---|---|---|
| A | ログの解析 | 決まった規則で判定 |
| B | 集計スクリプトの作成（Python） | 隔離した環境で実行 |
| C | 固有名詞を伏せた要約 | 伏せるべき語が残っていないか |
| D | C コードの修正 | 変更の範囲、必要な語、ビルド |
| E | C コードの修正（難しい版） | D と同じ |
| F | 実験の計画 | なし（AI の採点だけ） |
| G | C コードの2か所以上の修正 | D と同じ |

## 合格数（18回中）

6問を3回ずつ（seed 42・43・44）、合計18回実行したうちの合格数です。―＝実行していない。

| モデル | 量子化 | 実行ソフト | 思考 | A | B | C | D | E | G |
|---|---|---|---|---|---|---|---|---|---|
| Qwen4-35B-A3B | UD-Q4_K_XL | Ollama | off | 9 | 15 | 11 | 16 | 5 | 9 |
| Qwen4-35B-A3B | UD-Q4_K_XL | Ollama | low | 17 | 16 | 14 | 18 | 18 | 16 |
| Qwen4-35B-A3B | UD-Q4_K_XL | Ollama | high | ― | 17 | ― | 18 | 17 | ― |
| Qwen4-35B-A3B | UD-Q4_K_XL | Strata | low | 15 | 16 | 17 | 18 | ― | ― |
| Qwen3.8-27B | UD-IQ3_XXS | Ollama | off | 7 | 13 | 15 | 17 | ― | ― |
| Qwen3.8-Flash-Next | IQ2_XS | Strata | low | 16 | 15 | 15 | 18 | ― | ― |
| Qwen3.8-Flash-Next | IQ2_XS | Strata | high | 16 | 11 | 18 | 18 | ― | ― |
| Inkling 2 Mini | IQ4_NL | Ollama | low | 18 | 17 | 14 | 18 | ― | ― |
| Inkling 2 Mini | IQ4_NL | Ollama | high | 18 | 17 | ― | 18 | ― | ― |
| Muse Glimmer 1.5 30B | UD-Q4_K_XL | llama.cpp | low | 13 | 18 | 18 | 18 | 18 | 15 |
| Muse Glimmer 1.5 30B | UD-Q4_K_XL | llama.cpp | high | ― | ― | 18 | ― | ― | ― |

## 速度

tok/s は分類ごとの中央値の範囲、A〜G は1問にかかった秒数の中央値です。

| モデル | 量子化 | 実行ソフト | 思考 | tok/s | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Qwen4-35B-A3B | UD-Q4_K_XL | Ollama | off | 41.9〜42.8 | 5 | 12 | 9 | 6 | 12 | 15 | 14 |
| Qwen4-35B-A3B | UD-Q4_K_XL | Ollama | low | 42.8〜43.6 | 20 | 62 | 18 | 13 | 60 | 61 | 59 |
| Qwen4-35B-A3B | UD-Q4_K_XL | Ollama | high | 42.8〜43.5 | ― | 94 | ― | 25 | 156 | ― | ― |
| Qwen4-35B-A3B | UD-Q4_K_XL | Strata | low | 67.5〜68.6 | 12 | 37 | 16 | 8 | ― | ― | ― |
| Qwen3.8-27B | UD-IQ3_XXS | Ollama | off | 21.8〜21.9 | 14 | 31 | 12 | 13 | ― | ― | ― |
| Qwen3.8-Flash-Next | IQ2_XS | Strata | low | 30.6〜39.8 | 57 | 339 | 50 | 103 | ― | ― | ― |
| Qwen3.8-Flash-Next | IQ2_XS | Strata | high | 30.0〜33.2 | 85 | 563 | 163 | 125 | ― | ― | ― |
| Inkling 2 Mini | IQ4_NL | Ollama | low | 17.1〜17.2 | 98 | 127 | 96 | 43 | ― | ― | ― |
| Inkling 2 Mini | IQ4_NL | Ollama | high | 17.1〜17.2 | 162 | 349 | ― | 76 | ― | ― | ― |
| Muse Glimmer 1.5 30B | UD-Q4_K_XL | llama.cpp | low | 18.5〜18.9 | 32 | 43 | 32 | 15 | 17 | ― | 28 |
| Muse Glimmer 1.5 30B | UD-Q4_K_XL | llama.cpp | high | 18.4 | ― | ― | 237 | ― | ― | ― | ― |

実行ソフトによって測り方が違うことがあるため、tok/s は、違う実行ソフトの間では目安としてください。

## AI による「正確さ」の採点（5点満点）

seed 42 の回答だけを、Claude Opus が採点した平均です。※は、6件のうち一部だけを採点したもの。

| モデル | 量子化 | 実行ソフト | 思考 | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|---|---|---|
| Qwen4-35B-A3B | UD-Q4_K_XL | Ollama | off | 4.00 | 4.83 | 3.83 | 4.83 | 1.33 | 2.83 | 3.00 |
| Qwen4-35B-A3B | UD-Q4_K_XL | Ollama | low | 5.00 | 4.67 | 4.33 | 4.67 | 4.83 | 3.67 | 4.50 |
| Qwen4-35B-A3B | UD-Q4_K_XL | Ollama | high | ― | 4.33 | ― | 4.83 | 4.20※ | ― | ― |
| Qwen4-35B-A3B | UD-Q4_K_XL | Strata | low | 4.17 | 4.67 | 3.83 | 4.83 | ― | ― | ― |
| Qwen3.8-27B | UD-IQ3_XXS | Ollama | off | 3.33 | 3.33 | 4.00 | 4.00 | ― | ― | ― |
| Qwen3.8-Flash-Next | IQ2_XS | Strata | low | 4.50 | 4.50 | 4.00 | 5.00 | ― | ― | ― |
| Qwen3.8-Flash-Next | IQ2_XS | Strata | high | 5.00 | 4.25※ | 4.17 | 4.83 | ― | ― | ― |
| Inkling 2 Mini | IQ4_NL | Ollama | low | 5.00 | 4.83 | 4.17 | 5.00 | ― | ― | ― |
| Inkling 2 Mini | IQ4_NL | Ollama | high | 5.00 | 4.33 | ― | 5.00 | ― | ― | ― |
| Muse Glimmer 1.5 30B | UD-Q4_K_XL | llama.cpp | low | 4.17 | 4.67 | 3.50 | 5.00 | 4.83 | ― | 4.67 |
| Muse Glimmer 1.5 30B | UD-Q4_K_XL | llama.cpp | high | ― | ― | 4.50 | ― | ― | ― | ― |

## 測定条件

- PC は [README](../README.md) の測定条件と同じです。
- コンテキスト長は 32,768、出力の上限は off 8,192 ／ low 16,384 ／ high 24,576 トークンです。
- 実行ソフトの版：Ollama 0.40.21、llama.cpp b13526、Strata 0.2.27（Flash-Next）・0.2.31（Qwen4）

| モデル | サンプリング |
|---|---|
| Qwen4（Ollama）思考 off、Qwen3.8-27B | temperature 0.7、top_p 0.80、top_k 20、min_p 0、presence_penalty 1.5 |
| Qwen4（Ollama）思考 low / high | モデルの設定ファイルの値（temperature 1.0、top_p 0.95、top_k 20） |
| Qwen4（Strata） | Strata の既定値（値の記録なし） |
| Qwen3.8-Flash-Next | temperature 1.0、top_p 0.95、top_k 20、min_p 0 |
| Inkling 2 Mini | temperature 1.0、top_p 1.0、top_k 0、min_p 0 |
| Muse Glimmer 1.5 | temperature 1.0、top_p 0.95、top_k 64、min_p 0 |

## 注意

- **G は、1回目の結果を見た後に、2問の採点の条件を直しました。** 正しい直し方が不合格になっていたためです。Qwen4 の思考 off は 7 から 9 に、思考 low は 12 から 16 に変わりました。Muse Glimmer 1.5 は、直した後の条件だけで採点しています。
- D・E・G はビルドが通るかまでを見ています。直したコードの動作は、実行して確かめていません。
- 問題の作成と AI による採点は、どちらも Claude が行いました。偏りが入っている可能性があります。人の抜き取り確認はしていません。
- すべてのモデルが、すべての分類を実行したわけではありません。
