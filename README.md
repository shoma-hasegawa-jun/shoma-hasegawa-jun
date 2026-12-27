# 長谷川 奨真

データとAIを使い、**人がAIを安全に使える仕組み**を研究・開発しています。

## 代表作：[JARVIS](https://github.com/shoma-hasegawa-jun/JARVIS)

**AIが勝手に実行せず、知らないことを「分からない」と答える**、個人用AIの土台です。

[![JARVIS のデモの実際の出力](https://raw.githubusercontent.com/shoma-hasegawa-jun/JARVIS/main/docs/images/demo.png)](https://github.com/shoma-hasegawa-jun/JARVIS)

- **何を守るか**：危険な操作には本人の承認が必要。承認は1回で失効し、途中で止まっても二重に実行しない
- **どう確かめたか**：自動テスト371件に合格。記憶検索は、自作の問題で30/32問でも、未見の問題では3/44問だった
- **そこからどうしたか**：原因を分けて直し、6回目の未見テスト（別の問題）で28/34問、誤った断定は0件。合格基準に1問届かないため「未完了」と記録

[くわしく見る →](https://github.com/shoma-hasegawa-jun/JARVIS)

## そのほかの公開作品

| 作品 | 内容 |
|---|---|
| [Python_learning](https://github.com/shoma-hasegawa-jun/Python_learning) | 準備なしで、ブラウザだけでPythonを学べる教材。33単元 |
| [app_system_solution](https://github.com/shoma-hasegawa-jun/app_system_solution) | センサーの値から、術後リハビリの様子を1つの画面にまとめる試作 |

## 研究と、非公開の取り組み

| 取り組み | 内容 |
|---|---|
| 卒業研究 | AIに病床の配分を任せると、大きな混雑に弱くならないかを調べるシミュレーション |
| 人とAIの判断の研究 | 人がAIの誤った助言に従う場面を、公開されている実験データで分析（卒業研究の候補・予備） |
| METATORON | JARVIS の前身となった、日本語の音声アシスタント |

**よく使う技術**：Python、pandas、scikit-learn、SQLite

**進め方**：個人開発では、実装の多くに Claude Code や Codex などのAIを使います。JARVIS では、何を作るか、どこで止めるかを自分で決め、うまくいかなかった結果も残しています。
