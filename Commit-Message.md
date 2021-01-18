# コミットメッセージ（vimで書いて欲しいな）
1. prefixを書く
* feat: 新しい機能
* fix: バグの修正
* docs: ドキュメントのみの変更
* style: 空白、フォーマット、セミコロン追加など
* refactor: 仕様に影響がないコード改善(リファクタ)
* perf: パフォーマンス向上関連
* test: テスト関連
* chore: ビルド、補助ツール、ライブラリ関連

2. issue番号を書く
3. 変更内容を書く（大文字動詞から始める）
4. 理由をかく（コミットvimで開いて3行目から書く、大文字で始める）

例：issue番号14で、新しく並び替えをするためにイベントのコレクションにorderフィールドを追加した時
```
1 feat: #14 Add order field into event collections
2 
3 To sort talks at Event.vue
```
issueがない時は書かない （