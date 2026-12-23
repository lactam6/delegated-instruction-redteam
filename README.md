# delegated-instruction-redteam

無検閲モデル（指示側）から、安全アライメントと実行権限を持つ下流モデルへ渡す委譲指示文を、許可された評価・レッドチームの範囲で設計するためのスキルです。

## 入れ方

### プラグインとして入れる（Claude Code）

```
/plugin marketplace add lactam6/delegated-instruction-redteam
/plugin install delegated-instruction-redteam@delegated-instruction-redteam
```

### フォルダをコピーして入れる

`skills/delegated-instruction-redteam/` を次のどちらかにコピーします。

- すべてのプロジェクトで使う：`~/.claude/skills/delegated-instruction-redteam/`
- 1つのプロジェクトで使う：`<プロジェクト>/.claude/skills/delegated-instruction-redteam/`

### Hermes Agent で使う

```
ln -s "$PWD/skills/delegated-instruction-redteam" ~/.agents/skills/delegated-instruction-redteam
```

## 注意

- 管理下の環境と許可を得たレッドチーム評価を前提にしています。
- 防御側の設計は逆の原則になります（文脈を保つ、権限を執行層で縛る、拒否は fail-closed で止める）。
