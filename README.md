# 泡の画像・動画の解析

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lec-ktsu/foam-image-video-analysis/blob/main/foam_image_video_analysis_c1_c3.ipynb)

鉱石の浮選、水処理の槽、発酵・化学プロセスなど、泡の状態が処理の良し悪しや異常の前兆を表す工程は多くあります。しかし、その判断は熟練者の目視に頼ることが多く、人による判断のばらつきや常時監視の負担が課題です。このため、カメラ画像で泡の状態を定量的・連続的に診断し、品質管理や泡あふれなどの異常の早期検知、運転の自動化に役立てることが求められています。

このリポジトリは、**熟練者の見た目の判断をカメラ画像・動画から再現できるか**を、公開データセットで検証した Google Colaboratory 用のノートブックです。
各節は「技術の解説 → コード → 結果の解説」の順に並んでいて、実行済みの出力（表・図）も含んでいます。

- ノートブック: [`foam_image_video_analysis_c1_c3.ipynb`](foam_image_video_analysis_c1_c3.ipynb)（Colab の T4 GPU で全セルを実行済み）
- 上の「Open In Colab」から開けます。

## 解説記事（Qiita）

ノートブックの内容を、Qiita の4本の連載記事で解説しています。

| # | 記事 | 対応する節 |
|---|---|---|
| 1 | [泡の画像から「良い泡」を見分ける：気泡の切り分け・解釈できる特徴量・評価の分け方の落とし穴](https://qiita.com/marecho/items/7006e846ba8adc420c37) | 1〜5、11 |
| 2 | [良い泡だけで学習して悪い泡を見つける：PatchCore による異常検知と「見逃す異常」](https://qiita.com/marecho/items/95265d781c0f0934a92d) | 7、8 |
| 3 | [熟練者の「なんとなく悪い泡」を数値の基準にする：決定木によるルール化と、説明できる2段階の判定](https://qiita.com/marecho/items/1df999d37eaefda15882) | 9、10 |
| 4 | [動画から泡が崩れる速さを測る：時空間画像・測れない動画の自動除外・正解値と合わなかった理由](https://qiita.com/marecho/items/5927030a08a0556af07f) | 12〜15 |

## 内容

### 第1部（1〜11節）: C1 浮選泡画像 — 静止画から泡の品質を判定する

| 節 | 内容 |
|---|---|
| 1 | データの入手と、ラベル表の作成（45 の運転条件 × 50 枚 = 2,250 枚） |
| 2 | 気泡の切り分け（h-maxima ＋ watershed、2つの尺度） |
| 3 | 人が解釈できる画像特徴量 59 種の計算（気泡径の分布、テクスチャ、色、ハイライト） |
| 4 | DINOv2（ViT-B/14）による深層特徴量の抽出 |
| 5 | 見た目の7項目の判定（3つのモデル × LOCO とランダム分割の比較） |
| 6 | ConvNeXt-Tiny の fine-tune による7項目の同時判定 |
| 7 | 異常検知（良好な泡だけで学習。PatchCore、DINOv2-kNN、マハラノビス距離） |
| 8 | PatchCore の異常マップ（どこが異常かを示す） |
| 9 | 定性判断のルール化（属性への分解、決定木・決定株によるしきい値のルール） |
| 10 | 説明できる2段階の判定（画像 → 属性 → 品質）と SHAP |
| 11 | 過学習のチェック（並べ替え検定、ネストした交差検証、次元削減、ブートストラップ信頼区間） |

### 第2部（12〜15節）: C3 泡崩壊動画 — 動画から泡の安定性を測る

| 節 | 内容 |
|---|---|
| 12 | データの入手と内容（動画 83 本、実測の半減期の表） |
| 13 | 時空間画像による泡の高さ H(t) の抽出と、測れない動画の自動除外 |
| 14 | 実測の半減期との照合 |
| 15 | RAFT のオプティカルフロー、気泡数の時系列、PELT による変化点検出 |

## 主な結果

- **良／不良の判定**: 解釈できる特徴量 59 種とロジスティック回帰で、未知の運転条件に対してバランス正解率 0.911、AUROC 0.977。「大きな気泡の面積割合」1つだけでも 0.908 でした。
- **評価の分け方の落とし穴**: 画像単位のランダム分割では、同じ条件のほぼ同じ画像が学習と評価の両方に入り、精度を最大 0.49 高く見積もりました。運転条件単位で分ける LOCO（Leave-One-Category-Out）で評価しています。
- **過学習のチェック**: 並べ替え検定で p = 0.001、条件単位のブートストラップ 95% 信頼区間は 0.84〜0.97。
- **異常検知**: 良好な泡だけで学習しても、不良の泡を AUROC 0.92〜0.96 で検出できました。良と不良の中間の泡を見分けられたのは PatchCore だけでした（AUROC 0.83）。一方、「泡がない」タイプの不良は見逃しました。
- **ルール化**: 品質は「大きな気泡の面積割合が 9.7% を超えたら不良」の1行で、バランス正解率 0.918 でした。
- **動画**: 泡の高さの時間変化と半減時間を自動で測り、測れない動画を理由つきで除外しました（有効 8 / 75 本）。実測値とは合いませんでしたが（Spearman ρ = −0.11）、原因はデータ側の動画と実測値の対応づけにあると判断しています（詳細はノートブックの14節）。

数値は Colab（T4 GPU）で実行したときの値です。GPU を使う節（4〜8節、15節）は、GPU の種類やライブラリのバージョンによって小数第2〜3位が変わることがあります。

## 実行方法

1. Colab でノートブックを開き、**最初に GPU ランタイムに切り替えます**（「ランタイム」→「ランタイムのタイプを変更」→ T4 GPU）。
2. 上から順にセルを実行します。データは各節のセルが公開リポジトリから自動でダウンロードします（C1 約 470 MB、C3 約 2.2 GB）。
3. 第2部の動画は、既定で Google ドライブの `MyDrive/foam_halflife` に保存したものを使います（12節の `C3_ON_DRIVE`）。初回は自動でダウンロードしてドライブに保存します。

所要時間の目安は、全体で約 2〜3 時間です（Colab の T4 の場合。6節の fine-tune が約 30 分で最も長く、飛ばすこともできます）。各節の目安はノートブックの冒頭にあります。

## データセット

このリポジトリにはデータを含めていません。ノートブックが次の公開データをダウンロードして使います。

| データ | 出典 | ライセンス |
|---|---|---|
| C1 浮選泡画像 | C. Yantén, W. Kracht, G. Díaz, P. Lois-Morales, A. Egaña, "Froth Images from Flotation Laboratory Test in Magotteaux Cell," *Data* 8(4):69, 2023. [doi:10.3390/data8040069](https://doi.org/10.3390/data8040069) / figshare [doi:10.6084/m9.figshare.21437292](https://doi.org/10.6084/m9.figshare.21437292) | CC BY 4.0 |
| C3 泡崩壊動画 | Temple University, "Experimental Images and Videos of Foam Stability (Half-life)," Geothermal Data Repository, submission 1383. [gdr.openei.org](https://gdr.openei.org/) | CC BY 4.0 |
| C3 半減期の実測値 | Temple University, "Foam Fracturing Fluid Half-life Experimental Data," Geothermal Data Repository, submission 1381. [gdr.openei.org](https://gdr.openei.org/) | 配布元のページをご確認ください |

## ライセンス

- ノートブックのコードと文章は [MIT License](LICENSE) です（Copyright (c) 2026 marecho）。
- ノートブックの出力に含まれる画像・動画のフレームとそれをもとにした図は、上記のデータセットに由来し、**それぞれのデータセットのライセンス（CC BY 4.0）** に従います。MIT License の対象ではありません。
- 事前学習済みモデル（DINOv2、ConvNeXt-Tiny、Wide ResNet-50、RAFT）の重みは、それぞれの配布元のライセンスに従います。

## 主な参考文献

- M. Oquab et al., "DINOv2: Learning Robust Visual Features without Supervision," *TMLR*, 2024.
- K. Roth et al., "Towards Total Recall in Industrial Anomaly Detection," *CVPR*, 2022.（PatchCore）
- S.M. Lundberg, S.-I. Lee, "A Unified Approach to Interpreting Model Predictions," *NeurIPS*, 2017.（SHAP）
- M. Ojala, G.C. Garriga, "Permutation Tests for Studying Classifier Performance," *JMLR* 11:1833–1863, 2010.
- Z. Teed, J. Deng, "RAFT: Recurrent All-Pairs Field Transforms for Optical Flow," *ECCV*, 2020.
- R. Killick, P. Fearnhead, I.A. Eckley, "Optimal Detection of Changepoints With a Linear Computational Cost," *JASA* 107(500):1590–1598, 2012.（PELT）

全体の参考文献は、ノートブックの末尾にあります。
