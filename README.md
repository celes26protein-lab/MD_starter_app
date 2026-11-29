# MD Starter

**Set up a GROMACS molecular dynamics run, and compare the results, without being a GROMACS specialist.**

**Use it here: https://md-starter-app.celes26protein-lab.workers.dev/**

MD Starter is a free web page. You load a protein structure (PDB file), choose a few settings, and it writes the commands and files for GROMACS. When your simulations are done, you drop the result files back in, and it compares your conditions (for example wild type and a mutant) with the right statistics and makes a figure for a paper.

Nothing to install. Everything on the page runs in your own browser; your files are not uploaded anywhere by this page.

## How to use it (4 steps)

| Step | What you do | What you get |
|---|---|---|
| **1. Structure** | Load a PDB file. | A summary of what is in it, and warnings about things that usually break a first simulation (ligands, missing atoms, chain breaks, ...). |
| **2. Settings** | Choose where to run (Google Colab, Linux/WSL or macOS), the simulation settings, and the number of replicates. | Sensible defaults for a small protein in water, random seeds filled in, a run-time estimate. |
| **3. Commands** | Copy the generated cells (Colab) or script into your environment and run them. | A Colab notebook or run script, all `.mdp` files, and commands that create the result files (`.xvg`). |
| **4. Statistics** | Drop the `.xvg` result files into the page. | Graphs, replicate-level statistics, convergence checks, a draft interpretation, and a black-and-white bar chart you can download. |

The **Guide** tab explains Google Colab, what a replicate is, how to compare two conditions, how to resume an interrupted run, and what to do about common errors. Small **?** links on each screen jump to the right part.

## What makes the statistics different

Frames from one simulation are strongly correlated, so testing thousands of frames as if they were independent gives misleadingly small p-values. MD Starter compares **replicates** (independent runs started with different random seeds):

- Welch t-test (two groups) or one-way ANOVA (three or more), on replicate means
- Holm correction across comparisons, and across metrics
- Hedges' g (effect size), and the smallest effect your design could detect
- Convergence checks for each run (block averaging, drift between halves)
- Per-residue comparison (RMSF-type profiles) with false-discovery-rate control
- Error bars as SD, SEM or 95% confidence interval; a pooled-frame p-value is shown only as a warning about pseudoreplication

Figures are exported as black-and-white SVG or PNG, with no grid lines, ready for a paper.

<img src="docs/example_barplot.png" alt="Example bar chart made from synthetic sample data" width="40%">

*Example from the built-in synthetic sample data (not real results).*

## Privacy

The page makes no network requests and sends nothing anywhere; its security headers block them. Running a simulation in Google Colab is a separate step: there your structure goes to Google, and with Drive saving on, your files are stored on your Google Drive.

## For developers

```
src/app.src.html   page template (HTML and CSS)
src/logic.js       command and .mdp generation (from gmx-gen; seed options added)
src/pdb.js         PDB parsing and checks
src/plan.js        replicate plan, seeds, run-time estimate, settings warnings
src/envout.js      Colab notebook, run script, .xvg analysis commands
src/stats.js       statistics (t, F, power, block averaging, Holm, FDR, parsers)
src/charts.js      SVG charts
src/ui.js, src/ui_stats.js   screens and event handling
test/              tests for the command generator
build.py           builds the single-file page into dist/index.html
dist/              the built page and its security headers (_headers)
```

```
python3 build.py                    # writes dist/index.html
node --test test/logic.test.js      # Node 18 or later
```

The built page is one file with no external files or libraries, so it can be served from any static host.

## License

Free for **non-commercial research and education**. Commercial use, hosting or distributing copies, and distributing modified versions need the author's written permission. See [LICENSE](LICENSE). Output you produce with the tool (commands, `.mdp` files, notebooks, statistics, figures) may be used freely, including in publications; please acknowledge "MD Starter".

GROMACS is a separate project with its own license. This tool is independent and not affiliated with or endorsed by the GROMACS project.

Copyright (c) 2026 Celeste protein laboratory.

---

## 日本語の説明

**GROMACSの専門家でなくても、分子動力学（MD）の準備から結果の比較までできるWebページです。**

使うページ: https://md-starter-app.celes26protein-lab.workers.dev/

1. **Structure**: PDBファイルを読み込むと、中身の要約と、最初のシミュレーションで問題になりやすい点（リガンド、欠損、鎖の切れ目など）の警告が出ます。
2. **Settings**: 実行環境（Google Colab、Linux/WSL、macOS）と設定、レプリケートの本数を選びます。乱数のシードは自動で入ります。
3. **Commands**: 生成されたColabのセルやスクリプト、`.mdp` ファイル、結果ファイル（`.xvg`）を作るコマンドをコピーして実行します。
4. **Statistics**: できた `.xvg` をページに入れると、グラフ、統計、収束の確認、論文用の白黒の棒グラフが得られます。

統計は、フレームではなく**レプリケート（シードを変えた独立の計算）**を単位にしています。1回の計算のフレームは強く相関しているので、全フレームをまとめて検定すると、p値が不当に小さくなるためです。

ページはブラウザの中だけで動き、入力したファイルをどこにも送りません（Colabでの計算は別のステップで、そこでは構造がGoogleに上がります）。

ライセンスは、非営利の研究・教育目的なら無料です。
