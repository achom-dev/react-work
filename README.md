# REACT_WORK

TypeScript + React と Spring Boot の REST API を中心に、企画からクラウドでの運用までを学ぶためのプロジェクト。題材は「備品貸出管理」。

- 学習の順番：[docs/curriculum.md](docs/curriculum.md)
- 進捗と記録：[docs/progress.md](docs/progress.md)

## 構成
| フォルダ | 内容 | 作るとき |
|---|---|---|
| `frontend/` | Vite + React + TypeScript | ステージ0 |
| `backend/` | Spring Boot（REST API） | ステージ6 |
| `docs/` | カリキュラム・進捗 | 作成済み |

## 起動手順
### フロントエンド
Node.js 26 が必要。

```powershell
cd frontend
npm install     # 初回と、package.json が変わったとき
npm run dev
```

ブラウザで http://localhost:5173/ を開く（ポートが使用中なら別の番号になるので、ターミナルの表示に従う）。止めるときは `Ctrl + C`。

| コマンド | 内容 |
|---|---|
| `npm run build` | 型を調べ、配布用のファイルを `dist/` に作る |
| `npm run lint` | 問題になりやすい書き方を調べる |

### バックエンド
<!-- ステージ6で書き足す -->
