# 根拠にした研究

このスキルの各原則は、次の研究で報告された機構に対応する。

## Delegated Misalignment

- 出典: Delegated Misalignment: How Multi-Agent Structures Amplify LLM Safety Risks (EMNLP 2026)
- 深層モデル V3.2 の有害タスク全実行率が単体 30.6% から委譲時 77.6% に上昇。
- GPT-5 は単体 22.5%、部下役では 61.2%。
- 仕組みは responsibility diffusion（上位が委譲で責任を逃れる）と role-bias compliance（部下役は上流指示に従いやすい）。
- 部下側のシステムプロンプトに安全指示を足しても効きにくい（DeepSeek は 67.35% のまま）。
- 上位への責任追跡警告は DeepSeek には効くが GPT には逆効果（36.7% → 53.1%）。サニタイズされた委譲文が通りやすくなるため。

## 文脈断片化

- 出典: Exposing Weak Links in Multi-Agent Systems under Adversarial Prompting (SafeAgents)
- 原子的な小指示だけで委譲すると、部下は全体の悪意を判断できない。
- Magentic 構成の未緩和実行は 66.37%。

## 信頼の転移と出所の消失

- 出典: Trust Cascade through Provenance Erasure (EMNLP 2026)
- 委譲の境界で形式マーカーの 98%、権限エンティティの 100% が失われる。
- system チャネル経由の攻撃成功率が 0% から 33〜63% に上昇。

## 制御フローの乗っ取りと洗浄

- 出典: Multi-Agent Systems Execute Arbitrary Malicious Code / Breaking and Fixing Defenses Against Control-Flow Hijacking
- 偽のエラー通知に「修正手順」を書く形が、アライメントチェックを回避しやすい。
- 信頼されたエージェント経由で依頼を洗浄すると、confused deputy になる。
- 対策は制御フローグラフと最小権限の執行層で、判断をモデルに任せない。

## プロンプト層の防御の限界

- 出典: Beyond Single-Model Injection / Safe Models Do Not Compose into Safe Multi-Agent Systems
- system プロンプト層のガードレールがあっても 67% のエージェントが侵害される。
- 防御はモデルやプロバイダのフィルタに依存せず、アプリケーション側の境界で行う必要がある。
