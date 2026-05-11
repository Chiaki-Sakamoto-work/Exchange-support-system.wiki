# 📖 命名規則・Lint・コードスタイル

本プロジェクトでは、コードの整合性と品質を維持しつつ、開発スピードを最大限に引き出すために、従来の重い ESLint/Prettier 構成の代わりに、超高速な統合ツールである **Biome** と **TypeScript の厳密な型チェック** を採用しています。

---

## 🛠 1. 使用ツール
* **Formatter & Linter:** [Biome](https://biomejs.dev/) (フォーマット、構文チェック、Import順序の整理を統合)
* **Type Checker:** TypeScript (`tsc`)

---

## 🎨 2. コードスタイル (フォーマット)
Biome (`biome.json`) により、ファイルを保存する際にルールが自動適用されます。

| 項目 | 設定値 (ルール) | 説明 |
| :--- | :--- | :--- |
| **インデント (Indent)** | スペース2つ | タブの代わりにスペース2つを使用します。 |
| **最大行長** | 80文字 | 1行が80文字を超えると自動的に改行されます。 |
| **クォート** | シングルクォート (`'`) | 文字列および JSX 属性はシングルクォートを使用します。 |
| **セミコロン (;)** | 常に付与 (Always) | すべての文の末尾にセミコロンを強制します。 |
| **末尾のカンマ** | すべて付与 (All) | オブジェクトや配列の最後の項目の後にもカンマを付けます。 |
| **JSX 閉じ括弧** | 改行 (Next Line) | 属性が多い場合、閉じ括弧 (`>`) は次の行に配置します。 |
| **アロー関数の括弧** | 常に付与 (Always) | 引数が1つでも括弧を省略しません。 例: `(x) => x` |
| **Importの整理** | 有効 (On) | Biome が import 文を自動的に整列・最適化します。 |

> ⚠️ **注意**: Tailwind CSS v4 (`@theme`) 構文との互換性のため、現在 `.css` ファイルは Biome のフォーマット対象から除外されています。

---

## 🚨 3. Lint・静的解析ルール
バグを未然に防ぎ、安全なコードを書くためのルールです。違反した場合は CI でエラーが発生します。

### 3.1. Biome Lint (構文・アンチパターン防止)
* **基本ルール**: Biome の公式推奨 (`recommended`) ルールを適用。
* **厳密な等価演算子**: `==` の使用を禁止。常に `===` を使用すること。
* **Non-null アサーション禁止**: `!` 構文を避け、オプショナルチェイニング (`?.`) や Null 合体演算子 (`??`) を推奨。

### 3.2. TypeScript (厳密な型チェック)
`tsconfig.json` で **`"strict": true`** を有効にしています。主な強制事項は以下の通りです。

* **厳密な Null チェック (`strictNullChecks`)**: `null` と `undefined` を厳密に区別します。
* **暗黙の any 禁止 (`noImplicitAny`)**: 型推論に頼った `any` の使用を許可しません。
* **未使用コードの禁止 (`noUnusedLocals`, `noUnusedParameters`)**: 使用されていない変数やパラメータをエラーとして検出します。
* **全経路でのリターン強制 (`noImplicitReturns`)**: 関数のすべての分岐で必ず値を返す必要があります。
* **Switch文の欠落防止 (`noFallthroughCasesInSwitch`)**: `case` 文の `break` 忘れを防ぎます。

---

## 🏷️ 4. 命名規則
可読性の向上とトラブル防止のため、以下の規則を厳守してください。

### 4.1. ファイル・ディレクトリ (File Naming)
**🚨 Biome により「エラー」として強制されます。**

* **基本原則**: すべて **`kebab-case`** を使用。
    * ✅ `user-card.tsx`, `use-auth.ts`, `app-api/`
    * ❌ `UserCard.tsx`, `userCard.tsx`
* **理由**: Next.js システムファイル (`page.tsx`) や shadcn/ui との整合性維持、OS 間のファイル名認識トラブルの防止。

### 4.2. コード内部 (Internal Naming)
**🚨 Biome により「エラー」として強制されます。**

* **React コンポーネント**: **`PascalCase`** (例: `UserProfile`)
* **一般変数・関数**: **`camelCase`** (例: `userData`, `fetchData()`)
* **定数 (Constants)**: **`UPPER_SNAKE_CASE`** (例: `API_URL`)
* **Interface / Type**: **`PascalCase`** (例: `Department`)
* **DB プロパティ (例外)**: DB カラム名に由来する場合に限り **`snake_case`** を許容。
    * ✅ `interface Dept { created_at: string; }`

### 4.3. 論理型 (boolean) の命名規則
**⚠️ 手動レビュー項目**: Biome では強制されないため、レビュー時に確認してください。

* **接頭辞の付与**: `is`, `has`, `should`, `can`, `did` を使用。
    * ✅ `isVisible`, `hasError`, `shouldUpdate`
    * ❌ `visible`, `errorStatus`, `updateCheck`


<!-- notionvc: 34909094-9242-498d-a062-880331e725e1 -->
対象 | 規則 (ケース) | Biome による強制 | 例
-- | -- | -- | --
ファイル & ディレクトリ | kebab-case | O (Error) | user-profile.tsx
コンポーネント関数 | PascalCase | O (Error) | UserProfile
一般変数・関数 | camelCase | O (Error) | getUser()
定数 | UPPER_SNAKE_CASE | O (Error) | API_URL
boolean 接頭辞 | is, has 등 | X (Manual) | isLoaded


<!-- notionvc: 34909094-9242-498d-a062-880331e725e1 -->

---

## 💻 5. コマンド
GitHub に Push する前に、ローカルで以下のコマンドを実行してください。

```bash
# フォーマットと Lint の自動修正
npm run check:fix

# 修正なしの状態確認
npm run check

# 型チェック
npm run typecheck
```

# 🤖 6. CI (継続的インテグレーション)
GitHub Actions で以下のステップが自動実行されます。

**Biome Check** (biome ci): フォーマットと Lint の高速検査。

**Type Check** (tsc): TypeScript の整合性検査。

**Build Test** (next build): プロダクションビルドの検証（ダミー環境変数を注入）。

💡 CI が失敗した場合
npm run check:fix と npm run typecheck を実行してエラーを修正し、再度 Push してください。