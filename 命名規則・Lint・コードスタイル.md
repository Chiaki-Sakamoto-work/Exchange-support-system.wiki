# コードスタイルガイド

![Biome](https://img.shields.io/badge/Formatter%20%2F%20Linter-Biome-60A5FA)
![TypeScript](https://img.shields.io/badge/Type%20Check-TypeScript-3178C6)
![Docker](https://img.shields.io/badge/Local%20Check-Docker-2496ED)

フロントエンド開発で守るルールと、Push前の確認コマンドだけをまとめます。

## Push前チェック

ローカル確認はDockerコンテナで実行します。

まずコンテナに入ります。

```bash
docker exec -it exchange_support_system_app /bin/sh
```

コンテナ内で次を実行します。

| 順番 | コマンド | 目的 |
| :--: | :-- | :-- |
| 1 | `npm run check:fix` | Biomeで自動修正する |
| 2 | `npm run check` | フォーマットとLintを確認する |
| 3 | `npm run typecheck` | TypeScriptの型を確認する |

> Node.jsと依存関係をホスト側に入れている場合だけ、`srcs/client` で
> `npm run check` などを直接実行しても構いません。

## フォーマット

| 項目 | ルール | OK | NG |
| :-- | :-- | :-- | :-- |
| インデント | スペース2つ | `  const user = ...` | タブ |
| 1行の長さ | 80文字以内 | - | - |
| クォート | シングルクォート | `'text'` | `"text"` |
| JSX属性 | シングルクォート | `<Button type='button' />` | `<Button type="button" />` |
| セミコロン | 必ず付ける | `const id = 1;` | `const id = 1` |
| 末尾カンマ | 付ける | `{ name: 'A', }` | `{ name: 'A' }` |
| アロー関数の括弧 | 引数が1つでも付ける | `(x) => x` | `x => x` |
| import順 | Biomeに任せる | `npm run check:fix` | 手作業で並べ替える |
| `.css` | Biome対象外 | - | - |

## 命名規則

| 対象 | ルール | OK | NG |
| :-- | :-- | :-- | :-- |
| **ルーティングディレクトリ (URL)** | `kebab-case` | `event-index/` | `EventIndex/`, `eventIndex/` |
| **Next.js 予約ファイル** | `小文字` (lowercase) | `page.tsx`, `layout.tsx` | `Page.tsx`, `PAGE.tsx` |
| **Reactコンポーネントファイル** | `PascalCase` | `BottomNav.tsx` | `bottom-nav.tsx` |
| **Hooks / Utils ファイル** | `camelCase` | `useAuth.ts` | `UseAuth.ts`, `use-auth.ts` |
| Reactコンポーネント (関数名) | `PascalCase` | `UserProfile` | `userProfile` |
| 変数 | `camelCase` | `userData` | `user_data` |
| 関数 | `camelCase` | `fetchData` | `FetchData` |
| 定数 | `UPPER_SNAKE_CASE` | `API_URL` | `apiUrl` |
| interface / type | `PascalCase` | `Department` | `department` |
| DB由来プロパティ | `snake_case` 許可 | `created_at` | - |
## boolean命名

この項目はBiomeでは強制していません。レビュー時に確認します。

| 状態 | 接頭辞 | OK | NG |
| :-- | :-- | :-- | :-- |
| 表示状態 | `is` | `isVisible` | `visible` |
| 所有・存在 | `has` | `hasError` | `errorStatus` |
| 判断 | `should` | `shouldUpdate` | `updateCheck` |
| 権限・可能性 | `can` | `canSubmit` | `submitEnabled` |
| 完了 | `did` | `didLoad` | `loaded` |

## 禁止事項

| 区分 | 禁止 | 使うもの |
| :-- | :-- | :-- |
| 比較 | `==`, `!=` | `===`, `!==` |
| Null処理 | Non-null assertion (`!`) | `?.`, `??`, 明示的な分岐 |
| 型 | 暗黙の `any` | 明示型、型推論できる初期値 |
| 未使用コード | 未使用の変数・関数・引数 | 削除する |
| `switch` | 意図しないfallthrough | `break`, `return`, 明示コメント |

## CIで確認されること

| チェック | 実行内容 | 判定 |
| :-- | :-- | :-- |
| Biome | `npx @biomejs/biome ci .` | フォーマット、Lint、命名規則を確認 |
| TypeScript | `npm run typecheck` | strictな型チェックを確認 |
| Build | `npm run build` | Next.jsの本番ビルドを確認 |

## CIで確認できないこと

| 項目 | 扱い |
| :-- | :-- |
| boolean接頭辞 | 手動レビュー |
| `.css` のフォーマット | 手動レビュー |
| UIや表示崩れ | 手動確認 |
| テスト | 現在はテストコマンド未設定 |
