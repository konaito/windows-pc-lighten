# windows-pc-lighten

重い・膨れたWindows PCを、オープンソースツールとPowerShellスクリプトで軽くするためのGrokスキルです。

家族のPCや古いWindowsマシンのメンテナンス、Claude Codeで自動化したい場合に使います。

## できること

- 現状診断（スタートアップ、ディスク使用量、重いプロセスなど）
- 安全優先の掃除・不要ソフト削除
- 本気デブロート（WinUtil / Win11Debloat など）
- Claude Code向けのPowerShellスクリプト例

## 主要ツール

| ツール | 用途 |
|------|------|
| BleachBit | ゴミ・キャッシュ掃除 |
| WinUtil (Chris Titus) | デブロート・設定変更 |
| Win11Debloat | アプリ削除・プライバシー |
| Autoruns | スタートアップ詳細管理 |
| WinDirStat | ディスク使用量可視化 |
| winget | パッケージ管理 |

## 注意

- 必ずシステム復元ポイントを作ってから始めてください。
- 一気に全部やらず、段階的に進めてください。
- Tiny11などのカスタムISOは日常使いのメインPCでは非推奨です。
- HDDやRAM不足の場合はソフト最適化よりハードウェア更新の方が効きます。

## 使い方

このリポジトリの `SKILL.md` をGrokのスキルとして読み込ませて使用してください。

詳細は `SKILL.md` を参照。
