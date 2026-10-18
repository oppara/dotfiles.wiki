## tips

### 既存のプロンプトから「古いモデル向けに書かれた不要な指示」を見つけて取り除く

```
/claude-api prompt-audit
```

### ルーティン作成

```
/schedule every day at 8am(JST): claud code にpingメッセージを送る
```

- 名前: daily-ping
- スケジュール: 毎日23:00 UTC = JST 8:00
- モデル: claude-haiku-4-5-20251001
- メッセージ: "This is a scheduled heartbeat/ping check."
- リポジトリ接続: なし
- 次回実行: 2026-09-25T23:05 UTC(≒JST8:00)

スケジュール確認
```
/schedule list
```

## plugins

### find-skills

スキルの検索、インストール用のスキル

```
npx skills add vercel-labs/skills --skill find-skills -g -a claude-code -y
```

- [vercel-labs/skills: The open agent skills tool - npx skills](https://github.com/vercel-labs/skills)


### context7

新しいドキュメントを参照させるためのスキル

```
npx ctx7 setup
```

CLI + Skills をインストールする。

ヘルプ
```
npx ctx7 --help
```

- [upstash/context7: Context7 Platform -- Up-to-date code documentation for LLMs and AI code editors](https://github.com/upstash/context7)


### yomiyasu

人間が読みやすく情報密度の高い日本語へ推敲するためのスキル

```
/plugin marketplace add nanaism/yomiyasu
/plugin install yomiyasu@yomiyasu
```

- [AI-Slopな日本語を構造レベルで読みやすくするSkill『yomiyasu（よみやす）』を作りました](https://zenn.dev/algoartis/articles/0b1c731881b25c)



### ax 

Web ページを取得、確認、抽出するスキル

ax をインストール
```
curl -fsSL https://ax.yusuke.run/install | sh
```

スキルに追加
```
npx skills add yusukebe/ax -g -a claude-code -y
```

- [yusukebe/ax: The AI-era curl](https://github.com/yusukebe/ax)
- [AIを使っているなら全員入れるべきAgent Skill 4選【ChatGPT / Codex / Claude Code】 | セカヤサAIブログ](https://ai.itokoba.com/archives/861/#4-webax)





### grilling

設計を詰めるスキル

```
npx skills add mattpocock/skills --skill grilling -g -a claude-code -y
```

上記、実行し grilling を選択してインストールする。

- [mattpocock/skills: Skills for Real Engineers. Straight from my .agents directory.](https://github.com/mattpocock/skills/tree/main)
- [Claude Codeの設計詰めスキル『grilling』の紹介](https://zenn.dev/sato_frontend/articles/1a85841505b9bb)

### git-guardrails-claude-code

git のガードレール

```
npx skills add mattpocock/skills --skill git-guardrails-claude-code -g -a claude-code -y
```

上記、実行し git-guardrails-claude-code を選択してインストールする。


### eli5

初心者向けに、難しい内容を「大きな図＋少ない文章」で直感的に説明するSkill

```
claude plugin marketplace add anthropics/claude-plugins-community
claude plugin install eli5@claude-community
```
- [【2026年8月版】ELI5とは？Claude CodeからELI5を使ってみた。難しい話を図で理解しよう！｜kazu@生成AI×教育 / 谷 一徳 | AI Academy / AI顧問](https://note.com/kazu_t/n/n34de0b43f0fa)
- [AIに「中学生でもわかるように1枚のHTMLで図解して」が、複雑なコードを読む前の最良の準備運動かも](https://zenn.dev/yesodco/articles/ed0eb2f6b7621a)

### anydoc

多様な形式の文書ファイルをMarkdownに変換するスキル

```
npx skills add firecrawl/anydoc -g -a claude-code -y
```

- [firecrawl/anydoc: Convert Word, PowerPoint, Excel, OpenDocument, RTF, EPUB, CSV, and PDF to clean Markdown. Built in Rust, with Node.js and Python bindings.](https://github.com/firecrawl/anydoc)
- [あらゆる文書をMarkdownにするanydocが良さげかも | kawarimidoll.com](https://kawarimidoll.com/posts/202608191/)

### ponytail

最小限のコードだけ書かせるスキル

```
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail
```

- [DietrichGebert/ponytail: Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.](https://github.com/DietrichGebert/ponytail)
- [AIエージェントに最小限のコードだけ書かせるPonytailが良さげかも | kawarimidoll.com](https://kawarimidoll.com/posts/202606232/)

### genshijin

トークン使用量を減らすスキル

```
claude plugin marketplace add https://github.com/interfacex-co-jp/genshijin.git
claude plugin install genshijin@genshijin
```

- [InterfaceX-co-jp/genshijin: genshijin 原始人 🗿| Claude Code / Codex等AIエージェント 向け超圧縮コミュニケーションスキル。caveman の日本語版をベースに、日本語特有の冗長表現に最適化。](https://github.com/interfacex-co-jp/genshijin)

### dig

深掘りインタビュー

```
claude plugin marketplace add fumiya-kume/claude-code
claude plugin install dig@kuu-marketplace
```

- [claude-code/dig at master · fumiya-kume/claude-code](https://github.com/fumiya-kume/claude-code/tree/master/dig)


### superpowers

1. 要件を対話でヒアリングして仕様を固める
1. 実装計画を提示し、人間の承認を得てから着手する
1. 実装前にテストを書く(TDDの強制)
1. 「完了しました」と言う前にセルフレビューを2回走らせる

```
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

- [obra/superpowers: An agentic skills framework & software development methodology that works.](https://github.com/obra/superpowers)

### aws-drawio-diagram

AWS の構成図を draw.io の形式（.drawio）で描かせる

```
/plugin marketplace add sagochiko/aws-drawio-diagram-skill
/plugin install aws-drawio-diagram@aws-drawio-diagram-skill
```


[sagochiko/aws-drawio-diagram-skill: AWS の構成図を draw.io の形式で描く Claude Code の Skill](https://github.com/sagochiko/aws-drawio-diagram-skill/tree/main)

## agent-skills-nix で管理

## unused plugins

### japanese-tech-writing

日本語の質を上げるスキル

以下、Claude Code にお願いする。

```
下記の2つのスキルをグローバルにインストールしてください。
https://gist.githubusercontent.com/k16shikano/fd287c3133457c4fd8f5601d34aa817d/raw/209db7d6d19bc4727139844c0e8d786542e9ff68/SKILL.md
https://gist.githubusercontent.com/k16shikano/eb2929f13ed19c97188393d297be8432/raw/a3b1e26beced71d582e13314fb6f5b179b023c76/SKILL.md
```
- [japanese-tech-writing/SKILL](https://gist.github.com/k16shikano/fd287c3133457c4fd8f5601d34aa817d)
- [cognitive-rhythm-writing/SKILL.md](https://gist.github.com/k16shikano/eb2929f13ed19c97188393d297be8432)
- [AIを使っているなら全員入れるべきAgent Skill 4選【ChatGPT / Codex / Claude Code】 | セカヤサAIブログ](https://ai.itokoba.com/archives/861/#1-japanese-tech-writingcognitive-rhythm-writing)

### natural-japanese

自然な日本語に直すスキル

```
/plugin marketplace add coji/natural-japanese
/plugin install natural-japanese@natural-japanese
```

or

```
npx skills add coji/natural-japanese -g -a claude-code
```

- [AI臭は語彙よりリズムに出る - 自然な日本語を書くAgent Skillと7モデル×406本の実測](https://zenn.dev/coji/articles/natural-japanese-ai-smell-lint)
- [coji/natural-japanese: 仕事の日本語を、読みやすくわかりやすく書く・直すための Agent Skill です。](https://github.com/coji/natural-japanese/tree/main)

### stop-ai-slop-jp

日本語の文章からAI臭を取り除くためのスキル

```
git clone https://github.com/iKora128/stop-ai-slop-jp ~/.claude/skills/stop-ai-slop-jp
```

- [stop-ai-slop-jp](https://github.com/iKora128/stop-ai-slop-jp)