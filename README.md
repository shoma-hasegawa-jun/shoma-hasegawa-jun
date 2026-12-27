# 長谷川 奨真

データとAIを使い、**人がAIを安全に使える仕組み**を研究・開発しています。

## 代表作：[METATORON](https://github.com/shoma-hasegawa-jun/METATORON)

**声で頼めて、大事な操作の前には必ず許可を求める**、日本語の音声アシスタントです。個人用AI「JARVIS」を、声で使う形に一から作り直しました。

[![METATORON の音声の画面](https://raw.githubusercontent.com/shoma-hasegawa-jun/METATORON/main/docs/images/voice.png)](https://github.com/shoma-hasegawa-jun/METATORON)

- **動くもの**：名前を呼ぶと始まる会話、自分のメモを踏まえた返事、PC操作の一部（部分実装）
- **守ること**：保存などの操作は、声で「許可」と答えるまで実行しない。答えがなければ拒否として扱う
- **どう確かめたか**：自動テスト510件に合格。自分で監査し、安全装置が壊れると素通りする穴を見つけて直した
- **残る課題**：返事の声が出るまで中央値10.2秒で、目標の2.5秒に届いていない

[くわしく見る →](https://github.com/shoma-hasegawa-jun/METATORON)

## 分岐元：[JARVIS](https://github.com/shoma-hasegawa-jun/JARVIS)

METATORON と並行して、承認、記録、記憶検索の仕組みを作り込んでいる元の JARVIS です。記憶検索は、自作の問題で30/32問でも、未見の問題では3/44問でした。原因を分けて直し、6回目の未見テスト（別の問題）で28/34問、誤った断定は0件。合格基準に1問届かないため「未完了」と記録しています。

## そのほかの公開作品

| 作品 | 内容 |
|---|---|
| [Python_learning](https://github.com/shoma-hasegawa-jun/Python_learning) | 準備なしで、ブラウザだけでPythonを学べる教材。33単元 |
| [app_system_solution](https://github.com/shoma-hasegawa-jun/app_system_solution) | センサーの値から、術後リハビリの様子を1つの画面にまとめる試作 |

## 研究（非公開）

| 研究 | 内容 |
|---|---|
| 卒業研究 | AIに病床の配分を任せると、大きな混雑に弱くならないかを調べるシミュレーション |
| 人とAIの判断の研究 | 人がAIの誤った助言に従う場面を、公開されている実験データで分析（卒業研究の候補・予備） |

**よく使う技術**：Python、pandas、scikit-learn、SQLite

**進め方**：個人開発では、実装の多くに Claude Code や Codex などのAIを使います。何を作るか、どこで止めるかは自分で決め、うまくいかなかった結果も残しています。
