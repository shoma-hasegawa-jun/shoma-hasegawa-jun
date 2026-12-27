# 長谷川 奨真

順天堂大学 健康データサイエンス学部 健康データサイエンス学科

データとAIを使い、**人がAIを安全に使える仕組み**を研究・開発しています。

| | |
|---|---|
| **代表作** | [JARVIS](https://github.com/shoma-hasegawa-jun/JARVIS)（承認必須の個人用AI） ／ [METATORON](https://github.com/shoma-hasegawa-jun/METATORON)（その音声版、部分実装） |
| **技術** | Python、SQL、TypeScript、React、NumPy、pandas、scikit-learn、SQLite、Git |

## 代表作 1：[JARVIS](https://github.com/shoma-hasegawa-jun/JARVIS)

**危険な操作は、本人が承認するまで実行しない**、自分のPCの中で動く個人用AIの土台です。

[![JARVIS のデモの出力](https://raw.githubusercontent.com/shoma-hasegawa-jun/JARVIS/main/docs/images/demo.png)](https://github.com/shoma-hasegawa-jun/JARVIS)

- **目的**：無断の実行、二重実行、もっともらしい誤答を、仕組みとテストで防ぐ
- **確かめたこと**：自動テスト371件に合格。記憶検索は、自作の問題で30/32問でも、未見の問題では3/44問だった。原因を分けて直し、6回目の未見テスト（別の問題）で28/34問、誤った断定は0件
- **残る課題**：記憶検索は合格基準に1問届かず、「未完了」と記録している

## 代表作 2：[METATORON](https://github.com/shoma-hasegawa-jun/METATORON)（部分実装）

JARVIS の開発中に分岐し、**声で使う形に一から作り直した** JARVIS です。

[![METATORON の音声の画面](https://raw.githubusercontent.com/shoma-hasegawa-jun/METATORON/main/docs/images/voice.png)](https://github.com/shoma-hasegawa-jun/METATORON)

- **動くもの**：名前を呼ぶと始まる会話、自分のメモを踏まえた返事、PC操作の一部
- **確かめたこと**：自動テスト510件に合格。自分で監査し、安全装置が壊れると素通りする穴を見つけて直した
- **残る課題**：返事の声が出るまで中央値10.2秒で、目標の2.5秒に届いていない。スマートフォンからの操作は未実装

## そのほかの公開作品

| 作品 | 内容 |
|---|---|
| [Python_learning](https://github.com/shoma-hasegawa-jun/Python_learning) | Pythonをこれから学ぶ人のための教材（試作）。ブラウザだけで動く33単元 |
| [app_system_solution](https://github.com/shoma-hasegawa-jun/app_system_solution) | センサーの値から、術後リハビリの様子を1つの画面にまとめる試作 |

## 研究（非公開）

| 研究 | 内容 |
|---|---|
| 卒業研究 | AIに病床の配分を任せると、大きな混雑に弱くならないかを調べるシミュレーション |
| 人とAIの判断の研究 | 人がAIの誤った助言に従う場面を、公開されている実験データで分析（卒業研究の候補・予備） |

**進め方**：個人開発では、実装の多くに Claude Code や Codex などのAIを使います。何を作るか、どこで止めるかは自分で決め、うまくいかなかった結果も残しています。
