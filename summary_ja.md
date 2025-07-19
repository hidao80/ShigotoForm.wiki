# ShigotoForm概要書

## このリポジトリの主要な機能・ユースケース一覧

- 履歴書データの入力・編集（氏名、住所、学歴・職歴、免許・資格など）
- 学歴・職歴、免許・資格の行追加・削除
- 入力内容のIndexedDB（ブラウザDB）への保存・復元
- 履歴書データの全削除
- 履歴書データのインポート・エクスポート（JSON形式）
- 履歴書のPDF出力（html2pdf.js利用）
- テーマ（ダーク/ライト）の切り替えと保存
- フォント（ゴシック/明朝）の切り替え
- 氏名ふりがなの自動入力（vanilla-autokana利用）

## 履歴書データの入力・編集（氏名、住所、学歴・職歴、免許・資格など） 機能概要書

---

### 目的・概要

ユーザーがWebフォーム上で履歴書情報（氏名、ふりがな、住所、連絡先、学歴・職歴、免許・資格など）を入力・編集できるようにする機能です。入力内容は画面上で即時反映・編集でき、保存やPDF出力など他機能と連携します。

---

### 入力・出力

- **入力**  
  ユーザーによるフォーム各項目への入力（テキスト、日付、選択、学歴・職歴・免許・資格の追加・削除）

- **出力**  
  入力内容をもとにした履歴書データ（`Resume`型オブジェクト）

---

### 処理フロー

1. 画面ロード時にフォームを初期化し、必要なイベントリスナーを設定
2. ユーザーが各項目を入力・編集
3. 学歴・職歴、免許・資格は「追加」ボタンで行を増やし、各行の削除も可能
4. 入力内容は`saveFromForm()`で`Resume`型に変換して取得
5. 編集済みデータは`loadToForm()`でフォームに再反映可能

---

### ユースケース図

```mermaid
graph
    %% 履歴書データの入力・編集
    A((ユーザー)) --> B(履歴書フォーム入力)
    B --> C(データ保存)
    B --> D(PDF出力)
    B --> E(インポート/エクスポート)
```

---

### 関連クラス・メソッド

- `Resume`, `Career`, License（型定義）  
  Resume.ts
- `saveFromForm()`  
  resume.ts
- `loadToForm(resume: Resume)`  
  resume.ts
- `addHistoryEventListener()`  
  resume.ts
- `addLicenseEventListener()`  
  resume.ts

---

### エラーハンドリング

- 入力値のバリデーションは基本的に未実装
- DOM要素が存在しない場合は何もせず終了
- 例外発生時はcatchせず、ブラウザ標準の挙動に依存

---

### 実装例

````typescript
import { saveFromForm, loadToForm, addHistoryEventListener, addLicenseEventListener } from './resume';

// 初期化
addHistoryEventListener();
addLicenseEventListener();

// 入力内容の取得
const resume = saveFromForm();

// 入力内容の再反映
loadToForm(resume);
````
## 学歴・職歴、免許・資格の行追加・削除 機能概要書

---

### 目的・概要

学歴・職歴、免許・資格の入力欄をユーザーが自由に追加・削除できるようにし、柔軟な履歴書作成を実現する。

---

### 入力・出力

- **入力**  
  追加ボタンのクリック、各行の削除ボタンのクリック

- **出力**  
  DOM上に新しい入力行が追加・削除される

---

### 処理フロー

1. 画面ロード時に各追加ボタンへイベントリスナーを設定
2. 追加ボタン押下で新規入力行（HTML要素）を生成し、該当セクションに追加
3. 各行の削除ボタン押下で該当行をDOMから削除

---

### ユースケース図

```mermaid
graph
    %% 学歴・職歴、免許・資格の行追加・削除
    A((ユーザー)) --> B(学歴・職歴追加)
    A --> C(学歴・職歴削除)
    A --> D(免許・資格追加)
    A --> E(免許・資格削除)
```

---

### 関連クラス・メソッド

- `addHistoryEventListener()`  
- `addLicenseEventListener()`  
- `createCareerRow(item?: Career): HTMLDivElement`  
- `createLicenseRow(item?: License): HTMLDivElement`  
- `attachCareerRowListeners(div: HTMLElement)`  
- `attachLicenseRowListeners(div: HTMLElement)`

---

### エラーハンドリング

- 対象ボタンやコンテナーが存在しない場合は何もせず終了
- 例外処理はとくに実装されていない

---

### 実装例

````typescript
import { addHistoryEventListener, addLicenseEventListener } from './resume';

// 初期化
addHistoryEventListener();
addLicenseEventListener();
````

## 入力内容のIndexedDB（ブラウザDB）への保存・復元 機能概要書

---

### 目的・概要

ユーザーが入力した履歴書データをブラウザのIndexedDBに保存し、再訪時やリロード時に復元できるようにする機能です。データの永続化により、入力途中でも内容が失われません。

---

### 入力・出力

- **入力**  
  `ResumeJson`型の履歴書データ（保存時）  
  なし（復元時）

- **出力**  
  保存：IndexedDBにデータを格納  
  復元：`ResumeJson`型データ（なければundefined）

---

### 処理フロー

1. 保存時  
   - `saveResume(resume: ResumeJson)`を呼び出し、createdAtで一意に保存
2. 復元時  
   - `loadResume()`を呼び出し、最新の履歴書データを取得

---

### ユースケース図

```mermaid
graph
    %% 入力内容のIndexedDBへの保存・復元
    ユーザー --> フォーム入力
    フォーム入力 --> データ保存
    ユーザー --> データ復元
    データ復元 --> フォーム反映
```

---

### 関連クラス・メソッド

- `ResumeDB`（IndexedDB操作クラス）  
- `saveResume(resume: ResumeJson): Promise<void>`  
- `loadResume(): Promise<ResumeJson | undefined>`  
  db.ts

---

### エラーハンドリング

- Dexie（IndexedDB）関連のエラーは呼び出し元でcatchする必要あり
- データが存在しない場合はundefinedを返す

---

### 実装例

````typescript
import { saveResume, loadResume } from './db';

// 保存
await saveResume(resumeJson);

// 復元
const resume = await loadResume();
if (resume) {
  // 復元データをフォーム等に反映
}
````

## 履歴書データの全削除 機能概要書

---

### 目的・概要

保存されているすべての履歴書データ（IndexedDB内）を一括で削除し、ユーザーの個人情報や入力内容を完全に消去できるようにする機能です。

---

### 入力・出力

- **入力**  
  ユーザーによる削除操作（例：削除ボタンのクリック）

- **出力**  
  IndexedDB内の履歴書データがすべて削除される

---

### 処理フロー

1. ユーザーが削除操作を実行
2. `clearResume()`関数を呼び出し、IndexedDBの`resumes`テーブルを全件削除
3. 必要に応じて画面の初期化や通知を行う

---

### ユースケース図

```mermaid
graph
    %% 履歴書データの全削除
    A((ユーザー)) --> B(全削除操作)
    B --> C(DB全削除)
```

---

### 関連クラス・メソッド

- `clearResume(): Promise<void>`  
  db.ts

---

### エラーハンドリング

- Dexie（IndexedDB）関連のエラーは呼び出し元でcatchする必要あり
- 例外発生時はエラーメッセージの表示やリトライ処理を推奨

---

### 実装例

````typescript
import { clearResume } from './db';

try {
  await clearResume();
  alert('全データを削除しました');
} catch (e) {
  alert('削除に失敗しました');
}
````

## 履歴書データのインポート・エクスポート（JSON形式） 機能概要書

---

### 目的・概要

履歴書データをJSONファイルとしてエクスポート（バックアップ）・インポート（復元）できる機能です。  
他端末へのデータ移行やバックアップ、データ共有を目的とします。

---

### 入力・出力

- **入力**  
  インポート：ユーザーが選択したJSONファイル  
  エクスポート：現在のフォーム入力内容

- **出力**  
  インポート：フォームへのデータ反映・DB保存  
  エクスポート：JSONファイルのダウンロード

---

### 処理フロー

1. エクスポート
   1. フォーム内容を`saveFromForm()`で取得
   2. `formResumeToJson()`でJSON形式に変換
   3. Blob生成し、ダウンロードリンクを作成・クリック
2. インポート
   1. ファイル選択ダイアログを表示
   2. 選択ファイルを読み込み、JSONパース
   3. `jsonToFormResume()`でフォーム用データに変換し`loadToForm()`で反映
   4. `saveResume()`でDBにも保存

---

### ユースケース図

```mermaid
graph
    %% 履歴書データのインポート・エクスポート
    A((ユーザー)) --> B(エクスポート)
    A --> C(インポート)
    C --> D("フォーム反映")
    C --> E("DB保存")
```

---

### 関連クラス・メソッド

- `saveFromForm()`  
- `formResumeToJson(form)`  
- `jsonToFormResume(json)`  
- `loadToForm(resume)`  
- `saveResume(resume)`  
- main.ts

---

### エラーハンドリング

- ファイル未選択やJSONパースエラー時は何もせず終了
- 例外処理は最低限。try-catch推奨

---

### 実装例

````typescript
// エクスポート
const data = saveFromForm();
const blob = new Blob([JSON.stringify(formResumeToJson(data), null, 2)], { type: 'application/json' });
const a = document.createElement('a');
a.href = URL.createObjectURL(blob);
a.download = 'resume.json';
a.click();

// インポート
const input = document.createElement('input');
input.type = 'file';
input.accept = '.json,application/json';
input.onchange = async (e: any) => {
  const file = e.target.files[0];
  if (!file) return;
  const text = await file.text();
  const data = JSON.parse(text);
  loadToForm(jsonToFormResume(data));
  await saveResume(data);
};
input.click();
````

## 履歴書のPDF出力（html2pdf.js利用） 機能概要書

---

### 目的・概要

フォーム入力済みの履歴書データを、見た目を整えたPDFファイルとしてダウンロードできるようにする機能です。  
html2pdf.jsを利用し、画面プレビューと同じレイアウトでPDF化します。

---

### 入力・出力

- **入力**  
  履歴書データ（フォーム内容、またはIndexedDBから復元したデータ）

- **出力**  
  履歴書PDFファイル（ユーザーの端末にダウンロード）

---

### 処理フロー

1. 「履歴書PDFダウンロード」ボタン押下でイベント発火
2. 最新の履歴書データを取得し、HTMLプレビューを生成
3. プレビュー部分（.resume-preview）をhtml2pdf.jsでPDF変換
4. ファイル名を自動生成し、PDFをダウンロード

---

### ユースケース図

```mermaid
graph
    %% 履歴書のPDF出力
    A((ユーザー)) --> B(PDF出力ボタン押下)
    B --> C(PDF生成)
    C--> D(PDFダウンロード)
```

---

### 関連クラス・メソッド

- `generateResumeHtml(data: Resume, fontType: 'gothic' | 'mincho')`  
- html2pdf.js（外部ライブラリ）  
- main.ts内の「#download-resume-html」ボタンイベント

---

### エラーハンドリング

- プレビュー要素が存在しない場合は何もせず終了
- PDF生成時の例外はtry-catchで最低限対応

---

### 実装例

````typescript
import { loadResume } from './db';
import { generateResumeHtml } from './resume';

// ボタンイベント例
document.querySelector('#download-resume-html')?.addEventListener('click', async () => {
  const resumeJson = await loadResume();
  if (!resumeJson) return;
  const data = jsonToFormResume(resumeJson);
  const html = generateResumeHtml(data, 'gothic');
  const preview = document.querySelector('#resume-modal-content .resume-preview');
  if (preview) {
    const opt = {
      margin: 0,
      filename: '履歴書.pdf',
      image: { type: 'jpeg', quality: 1.0 },
      html2canvas: { scale: 2 },
      jsPDF: { unit: 'mm', format: 'a4', orientation: 'portrait' }
    };
    try {
      await html2pdf().set(opt).from(preview).save();
    } catch (e) {
      alert('PDF出力に失敗しました');
    }
  }
});
````

## テーマ（ダーク/ライト）の切り替えと保存 機能概要書

---

### 目的・概要

ユーザーがダーク/ライトテーマを切り替えられるようにし、選択状態をlocalStorageに保存して再訪時も反映する。

---

### 入力・出力

- **入力**  
  テーマ切り替えスイッチ（#theme-switch）の操作

- **出力**  
  ページ全体のテーマ変更（data-bs-theme属性）、localStorageへのテーマ状態保存

---

### 処理フロー

1. ページロード時、localStorageからテーマ状態を取得し反映
2. スイッチ操作時、テーマを切り替え、data-bs-theme属性とlocalStorageを更新

---

### ユースケース図

```mermaid
graph
    %% テーマ（ダーク/ライト）の切り替えと保存
    A((ユーザー)) --> B(テーマ切替)
    B --> C(テーマ状態保存)
    B --> D(画面反映)
```

---

### 関連クラス・メソッド

- `addThemeSwitchEventListener()`  
  theme.ts

---

### エラーハンドリング

- #theme-switchが存在しない場合は何もせず終了
- 例外処理はとくに実装なし

---

### 実装例

````typescript
import { addThemeSwitchEventListener } from './theme';
addThemeSwitchEventListener();
````

## フォント（ゴシック/明朝）の切り替え 機能概要書

---

### 目的・概要

履歴書プレビューやPDF出力時に、ユーザーがゴシック体・明朝体を選択できるようにし、見た目の好みや用途に応じたフォントで表示・出力できるようにする。

---

### 入力・出力

- **入力**  
  プレビュー画面やモーダル内のフォント選択セレクトボックス（#font-select）の選択変更

- **出力**  
  プレビュー表示やPDF出力時のフォントがゴシック体または明朝体に切り替わる

---

### 処理フロー

1. プレビューやモーダル表示時、#font-selectの値を取得
2. 選択値に応じて`.resume-preview`要素のクラス（font-gothic / font-mincho）を切り替え
3. PDF出力時も選択中のフォント種別を反映してHTML生成

---

### ユースケース図

```mermaid
graph
    %% フォント（ゴシック/明朝）の切り替え
    A(ユーザー) --> B(フォント選択)
    B --> C(プレビュー反映)
    B --> D(PDF出力反映)
```

---

### 関連クラス・メソッド

- `generateResumeHtml(data: Resume, fontType: 'gothic' | 'mincho')`（src/resume.ts）
- main.ts内の#font-selectイベントリスナー

---

### エラーハンドリング

- #font-selectが存在しない場合は何もせず終了
- 想定外の値の場合はデフォルトでゴシック体

---

### 実装例

````typescript
// プレビュー表示時
const fontSelect = document.getElementById('font-select') as HTMLSelectElement | null;
const fontType = fontSelect?.value === 'mincho' ? 'mincho' : 'gothic';
const html = generateResumeHtml(resume, fontType);

// フォント切替イベント
fontSelect?.addEventListener('change', () => {
  const preview = document.querySelector('.resume-preview') as HTMLElement | null;
  if (preview) {
    preview.classList.remove('font-gothic', 'font-mincho');
    preview.classList.add(fontSelect.value === 'mincho' ? 'font-mincho' : 'font-gothic');
  }
});
````

## 氏名ふりがなの自動入力（vanilla-autokana利用） 機能概要書

---

### 目的・概要

氏名入力時に、ひらがなでの「ふりがな」を自動生成し、ユーザーの入力負担を軽減する機能です。  
外部ライブラリvanilla-autokanaを利用しています。

---

### 入力・出力

- **入力**  
  氏名入力欄（#name-input）への文字入力

- **出力**  
  ふりがな入力欄（#furigana-input）への自動反映

---

### 処理フロー

1. 画面ロード時にAutoKana.bindで氏名欄とふりがな欄を紐付け
2. ユーザーが氏名欄に入力
3. vanilla-autokanaが自動でひらがな変換し、ふりがな欄に反映

---

### ユースケース図

```mermaid
graph
    %% 氏名ふりがなの自動入力
    A((ユーザー)) --> B(氏名入力)
    B --> C(ふりがな自動生成)
    C --> D(ふりがな欄反映)
```

---

### 関連クラス・メソッド

- `AutoKana.bind('#name-input', '#furigana-input')`  
  （main.ts内で呼び出し）

---

### エラーハンドリング

- 対象要素が存在しない場合は何もせず終了
- 変換失敗時もとくに例外処理なし

---

### 実装例

````typescript
import * as AutoKana from 'vanilla-autokana';

AutoKana.bind('#name-input', '#furigana-input');
````
