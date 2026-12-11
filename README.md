# claude-colab-render（クロード・コラボ・レンダー）

Blender の描画（EEVEE・Cycles）を Google Colab の GPU に出して、Google Drive に連番と MP4 を書き出す、Claude Code のスキルとノートブック。

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-2b2b2b?style=for-the-badge)](https://docs.anthropic.com/en/docs/claude-code)
[![Made with Claude Opus 5.5 (MAX)](https://img.shields.io/badge/Made%20with-Claude%20Opus%205.5%20%28MAX%29-D97757?style=for-the-badge)](https://www.anthropic.com/claude)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-1f6fff?style=for-the-badge)](./LICENSE)
[![DEMO: Open in Colab](https://img.shields.io/badge/%E2%96%B6%20DEMO-Open%20in%20Colab-F9AB00?style=for-the-badge)](https://colab.research.google.com/github/tanuu5/claude-colab-render/blob/main/notebooks/demo_eevee.ipynb)
[![日本語 | English](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-English-ffd23a?style=for-the-badge)](#english)

<p align="center">
  <img src="docs/screenshots/demo.webp" width="800" alt="見本の場面：床に並んだ色とりどりの猿の頭のまわりを、カメラがゆっくり回りながら下りていく（EEVEE）">
</p>

<p align="center"><b>▶ 見本を Colab で開く：<a href="https://colab.research.google.com/github/tanuu5/claude-colab-render/blob/main/notebooks/demo_eevee.ipynb">EEVEE</a> ／ <a href="https://colab.research.google.com/github/tanuu5/claude-colab-render/blob/main/notebooks/demo_cycles.ipynb">Cycles</a></b></p>

**Claude Code × Claude Opus 5.5（MAX）** で作りました。

Mac で何時間もかかる Blender の描画を、Google Colab の NVIDIA の GPU（L4 など）に任せるための道具です。区切りごとに描いて Google Drive に書き出し、途中で切れても続きから描き、描き終えたら MP4 を作って、ランタイムを自分で手放します。Claude Code のスキルとして入れると、「この場面を Colab で描いて」と頼むだけで、見積もり・場面の確かめ・zip づくり・ノートブックの用意までを Claude が進めます。English follows below.

上の映像は、見本の場面を描いたものです。見本のノートブックは、この場面をノートブックの中で組み立てて 120 コマ描き、4 秒の MP4 にします。用意する物はありません。Colab で開いて「すべてのセルを実行」を押し、Drive へのアクセスを許可するだけで、仕組みを通しで試せます（手順は下の「見本を試す」）。

## 結果：Mac と比べて

<p align="center">
  <img src="docs/screenshots/gpu_comparison.png" width="800" alt="毛のある作例の場面で、Colab の L4・A100・T4 と Mac の速さと費用を比べた図。L4 がいちばん速く（Cycles で Mac の 1.40〜1.75 倍、EEVEE で 1.52 倍）、動画 1 分ぶんの費用もいちばん少ない（8.5 ユニット）">
</p>

- **いちばん速く、1 コマあたりいちばん安いのは L4** でした。EEVEE は、アニメとして続けて描くと差が開き、Mac の 2.2 倍になりました。
- **T4** は Mac より遅く、**A100** は L4 より遅いうえに、ユニットを 4 倍ほど使う計算です。
- **絵は Mac とほぼ同じ**です（色の差の平均は、EEVEE で 0.04/255、Cycles で 0.5/255）。
- 描いているあいだ Mac が空きます。速さがほぼ同じ場面でも、夜通しの描画を手元でしなくて済みます。
- 比べた Mac は 1 台だけです。機種が違えば、倍率も変わります。

### 速さは場面で大きく変わる

図は、毛があって GPU の仕事が重い場面のものです。ほかの場面では、次のように変わりました。

| 場面 | 描き方 | L4 の速さ（Mac を 1 とした倍率） |
|---|---|---|
| ガラスの屈折と動きのぼけが多い | Cycles | 4〜6 倍 |
| 細かい物の多い屋外、動きのぼけ | Cycles | 3 倍ほど |
| 湯気やもやなどの体積、光の透ける葉 | Cycles | 2〜4 倍 |
| 毛のある場面（上の図） | Cycles | 1.4〜1.75 倍 |
| 同じ場面を、アニメとして続けて | EEVEE | 2.2 倍 |
| 軽い場面（見本の場面） | EEVEE | ほぼ同じ |
| コマごとに場面を組み直す（CPU を待つ） | Cycles・EEVEE | 0.8〜2 倍 |

- **GPU の仕事が重い場面ほど、L4 の差が開きます。** 1 コマが CPU を待つ場面（コマごとに物を置き直す、地面を細かく割り直すなど）では、L4 でもあまり速くなりません。そのときは GPU が空いているので、1 台の L4 に Blender を並べて描けます（下の `workers`。2 個並べて、1 個の 1.49 倍進みました）。
- **見積もりは、自分の場面を手元で数コマ描いて出します。** GPU の仕事が重い場面なら、手元の 3 分の 1 の時間が目安です。サンプル数を大きく減らしたコマが、本番の設定の半分以上の時間かかるなら、CPU を待つ場面です。
- L4 が 1 時間に使うユニットは、画面の表示で 1.94（2026 年 11 月）と 2.73（同 12 月）でした。値は変わるので、描く前に Colab の「リソース」の画面で確かめてください。

数字の表・測り方・見積もりのしかたは [references/gpu-table.md](references/gpu-table.md) にあります。見本のほかは作者の作例で測った値で、場面そのものは公開していません。

## しくみ

- **区切りごとに描いて Drive へ**：1 回の Blender で数十〜数百コマを描き、描き終えた区切りを Google Drive に写して、印を付けます。
- **途中から続けられる**：ランタイムが切れても、同じノートブックをもう一度実行すれば、印のある区切りを飛ばして続きから描きます。
- **MP4 まで作る**：全部描き終えたら、Colab の中で ffmpeg を使って MP4 を作ります（macOS の QuickTime などで、PNG と同じ色に見える色のタグを付けます）。
- **ランタイムを自分で手放す**：描き終えたとき、または先へ進めなくなったときに、Drive への書き込みを送りきってから手放し、ユニットの消費を止めます。
- **描く前に GPU を確かめる**：Cycles は OptiX（だめなら CUDA）、EEVEE は NVIDIA の OpenGL（EGL）で描けるかを見ます。CPU に落ちていたら、描かずに止まります。
- **Mac 用の設定を GPU に戻す**：Metal を決め打ちしたスクリプトは、Linux では何も言わずに CPU に落ちることがあります。`gpu_pick.py` が、描く直前に GPU へ戻します（作品のファイルは変えません）。
- **頼んでいない GPU を断る**：選んだのと違う GPU につながることがあります。使ってよい GPU を `accept_gpus` に書いておけば、ほかの GPU のときはすぐに手放します。
- **1 分ごとの記録**：GPU の使用率とメモリ・機械のメモリ・CPU の込み具合を、Drive の書き出し先の `_colab_render/watch.txt` に書きます。場面が GPU と CPU のどちらを待っているかが分かります。
- **1 台の GPU に Blender を並べる（`workers`）**：1 コマが CPU を待つ場面で、区切りをいくつか同時に描きます。

次の 3 つは、手元の Mac で試しただけで、**Colab ではまだ動かしていません**。

- **落ちても、続きのコマから（`resume`）**：Blender が区切りの途中で落ちても、描けたコマを残して、ない最初のコマから別の Blender で続けます。たまに起きる GPU のエラーへの保険です。
- **2 台目のランタイムを後から足す**：同じノートブックを別のランタイムでもう一度実行すると、描き終えた区切りと描いている区切りを飛ばして、残りを分け合います。
- **メモリの見張り（`ram_limit`）**：Blender を並べているあいだ、機械のメモリの使用が 85% を超えたら、いちばん後に始めた Blender を止めて、1 個少ない数で続けます。

## 使い方

### 見本を試す

1. 上の「見本を Colab で開く」から、EEVEE か Cycles のノートブックを開きます（[notebooks/](notebooks/) のファイルを、Colab の「ファイル」→「ノートブックをアップロード」で開いても同じです）。
2. 「ランタイム」→「ランタイムのタイプを変更」で GPU を選びます（ふだんは L4）。
3. 「ランタイム」→「すべてのセルを実行」を押し、Google Drive へのアクセスを許可します（項目を選ぶ欄が出たら、全部にチェックを入れます）。許可の画面が出るので、ここだけはその場にいる必要があります。
4. 終わると、Drive の `マイドライブ/colab_render/out/demo_eevee/`（Cycles なら `demo_cycles/`）に、120 枚のコマと MP4 ができています。ランタイムは自分で手放されます。

EEVEE 版は、L4 で描画に 4 分あまり（120 コマで 254 秒）かかりました。Cycles 版のノートブックは手元の Mac で通しただけで、Colab ではまだ通していません（Cycles の描画そのものは、ほかの場面で Colab の本番に使っています）。

### 自分の場面を描く

1. .blend が外のファイルに頼っていないかを確かめます：`blender -b scene.blend -P scripts/blend_check.py`（`-- --pack --save bundle/scene.blend` を足すと、外のファイルを中に入れた写しを作れます）。
2. 場面一式を zip にします：`python3 scripts/make_bundle.py --root <フォルダ> --top my_scene --out my_scene.zip scene.blend`
3. 仕事の設定を書きます。[assets/job_bundle_example.json](assets/job_bundle_example.json) をもとに、描く命令・コマの範囲・区切りの大きさ・書き出し先・MP4 の設定を直します。
4. ノートブックを作ります：`python3 scripts/make_notebook.py job.json --out my_scene.ipynb`
5. zip を Drive の `マイドライブ/colab_render/` に置き、ノートブックを Colab で開いて、見本と同じ手順で実行します。

`scripts/colab_job.py` は手元の Mac でもそのまま動くので、Colab に出す前に、zip を開いた一式から数コマ描いて確かめられます。くわしい手順は [SKILL.md](SKILL.md)、つまずきやすい所は [references/troubleshooting.md](references/troubleshooting.md) にあります。

### Blender を並べて描く（`workers`）

仕事の設定に次の行を足すと、1 台の GPU で Blender を 2 個ずつ動かします。

```json
"workers": 2
```

- **まず 1 個で描いて、まとめを見ます。** `gpu_util_mean`（GPU の使用率の平均）が 3〜4 割なら、並べる値打ちがあります。9 割を超える場面は、並べても GPU の取り合いになるだけです。
- **数は、機械のメモリで決めます。** Blender 1 個ごとに、場面ぶんのメモリを使います。1 個で描いたときの `ram_peak_gb` を目安に、個数ぶんがランタイムのメモリ（L4 は 55GB ほど）に収まる数にします。埋まると、Colab はランタイムを何も言わずに切ります。
- **区切りは長めにします。** Blender ごとに、立ち上げと場面の用意がかかるためです。

### Claude Code のスキルとして入れる

```bash
git clone https://github.com/tanuu5/claude-colab-render.git ~/.claude/skills/colab-render
```

「この場面を Colab で描いて」「Mac と分けて描きたい」などと頼むと、Claude が SKILL.md の手順で、見積もり（時間とユニット）・場面の確かめ・zip・ノートブックを用意します。人がするのは、zip を Drive に置くことと、Colab の操作（ノートブックを開く、GPU を選ぶ、Drive の許可）です。

## 実際の出力（Colab の L4 で、EEVEE を 120 コマ）

```text
START ぬいぐるみの 1〜120 コマ（EEVEE を Drive に描く試し）: frames 1-120 in 2 chunk(s); 120 frame(s) to render
done 1-60: 60 frame(s) in 0:02:34 (2.57 s a frame with Blender's start), 60 left, about 0:02:34 to go
done 61-120: 60 frame(s) in 0:02:16 (2.27 s a frame with Blender's start), 0 left, about 0:00:00 to go
ALL DONE: 120 frame(s) rendered now, 0 chunk(s) done before; 2.42 s a frame; output in /content/drive/MyDrive/colab_render/out/nui_test_eevee
VIDEO making nui_test_eevee.mp4 from 120 frame(s) at 60 fps
VIDEO written /content/drive/MyDrive/colab_render/out/nui_test_eevee/nui_test_eevee.mp4 (4.9 MB, 6 s)
```

## 必要なもの

- **Google Colab**（GPU のランタイム）。コンピューティング ユニットを使うので、Colab Pro などの有料の枠があると安心です。
- **Google Drive**：描いたコマと MP4 の置き場です。1080p の PNG は 1 枚 2〜3MB なので、数千コマなら数 GB〜20GB ほど要ります。
- Blender（Linux 版）と NVIDIA の部品は、ノートブックが公式の配布元から自動で取ってきます。
- 手元で道具を使うなら、Python 3（標準のライブラリだけ）と Blender。手元で MP4 も作るなら ffmpeg。手元の道具は Mac で確かめています。

## 注意

- コンピューティング ユニットはお金です。描く前に、1 コマの秒数 × コマ数 × 1 時間あたりのユニットで見積もってください。長い描画なら、Colab でも数コマ描いて測ると確かです。
- ブラウザのタブは開いたままにして、PC はスリープさせないでください。
- 1 本の動画を手元と Colab で分けて描くときは、コマを交互にせず、ショットの切れ目で分けてください。絵がわずかに違うため、交互だとちらつきになりえます。Blender の版もそろえてください。
- 準備のセル（「3. Blender を入れる」）は、ふつう 20〜60 秒で終わります。何分もかかるランタイムは調子が悪いことがあるので、取り直すのをおすすめします（240 秒を超えると、ノートブックが注意を出します）。
- 2 台目のランタイムを足すと、そのあいだユニットは 2 台分かかります。
- ノートブックの見出しと表示は日本語です。

## 制作について

企画・ディレクション：**たぬ**　／　開発：**Claude Code（Claude Opus 5.5・推論レベル MAX）**

Mac で何時間もかかる描画を Colab に任せるために作りました。作者の作例で T4・A100・L4 の速さを測ってから、Drive に描く流れを組み立てています。スクリプト・ノートブック・図は Claude が書き、手元の Mac で通してから、Colab で Cycles と EEVEE の両方を通しました（Colab の操作は作者）。Blender を並べる `workers`・メモリの見張り・区切りの途中から続ける `resume` は、Claude Fable 5.2（推論レベル HIGH）が書きました。

## 更新履歴

- **2026-12-11**：説明を、初めて見る人に向けて書き直しました。
- **2026-12-04**：2 台目のランタイムを後から足して、区切りを分け合えるようにしました。
- **2026-12-02**：区切りの途中で落ちても続きのコマから描く `resume` と、準備の遅いランタイムへの注意を足しました。
- **2026-11-27**：1 台の GPU に Blender を並べる `workers`、メモリの見張り `ram_limit`、1 分ごとの記録 `watch.txt` を足しました。
- **2026-11-22**：公開

## クレジット・ライセンス

- このリポジトリのスクリプト・ノートブック・文章・図は [GPL-3.0-or-later](LICENSE) です（© 2026 たぬ）。Blender の Python API を使うスクリプトを含むため、Blender と同じ GPL にしています。
- Blender と NVIDIA のドライバーの部品は、このリポジトリには入っていません。ノートブックが、使う人の Colab の中で、それぞれの公式の配布元から取ってきます。
- このツールで描いた絵や動画に、このライセンスは掛かりません。
- Google Colab と Google Drive は Google LLC の、Blender は Blender Foundation の商標です。
- GPL の対象は、このリポジトリのコードと文章です。「Claude」の名前や商標の使用を許諾するものではありません。

## English

A Claude Code skill and Colab notebooks that render Blender frames (EEVEE or Cycles) on Google Colab's NVIDIA GPUs, write them to Google Drive chunk by chunk, resume where a run stopped, make an MP4, and release the runtime when done. Made with **Claude Code × Claude Opus 5.5 (MAX)**.

- **Try it**: open the [EEVEE demo](https://colab.research.google.com/github/tanuu5/claude-colab-render/blob/main/notebooks/demo_eevee.ipynb) or the [Cycles demo](https://colab.research.google.com/github/tanuu5/claude-colab-render/blob/main/notebooks/demo_cycles.ipynb) in Colab, pick a GPU runtime (L4 recommended), Run all, and allow Drive access. The demo scene is built inside the notebook; 120 frames and an MP4 land in `My Drive/colab_render/out/`. The EEVEE demo has been run on Colab; the Cycles demo so far only on a Mac.
- **Results** (against one Mac, Blender 5.1.2; another model would shift the ratios): the L4 was the fastest and the cheapest per frame. On a scene with fur it ran Cycles at 1.40–1.75× the Mac's speed and EEVEE at 2.2× when rendered as one animation (`-a`). Depending on the scene, that ranged from about the same speed (light scenes, or frames that wait on the CPU) to 4–6× (refraction and motion blur). The T4 was slower than the Mac; the A100 was slower than the L4 at about four times the compute units.
- **Your own scene**: check it with `scripts/blend_check.py`, zip it with `scripts/make_bundle.py`, describe the job in a JSON file (see `assets/job_bundle_example.json`), and build the notebook with `scripts/make_notebook.py`.
- **Several Blenders on one GPU** (`"workers": 2` in the job): for scenes whose frames wait on the CPU. Two Blenders on one L4 went 1.49× as fast as one. Watch the runtime's RAM: Colab ends a runtime that runs out of it without a word.
- **Tried on a Mac only so far, not yet on Colab**: resuming inside a chunk after a crash (`"resume": true`), a second runtime joining the same job, and the memory guard (`ram_limit`).
- The notebooks' text and messages are in Japanese.
- License: GPL-3.0-or-later (© 2026 たぬ). Blender and NVIDIA's driver files are downloaded by your own runtime from their official sources; nothing of theirs is redistributed here.
