# みんなで育てるトークサイコロ

[アプリを開く（GitHub Pages）](https://ryusukekimura.github.io/GitHub-Pages-tutorial/)

お題をみんなで追加する、GitHub Pages 研修用のミニアプリです。ローカルでは `index.html` をダブルクリックして遊べます。

## 研修当日の手順（GitHub Desktop）

1. リポジトリを開き、**Current Branch → New Branch** で自分の名前を含むブランチを作ります。
2. `topics.js` の `TOPICS` の末尾にあるコメントのすぐ上へ、既存の1行をコピーしてお題を追加します。各行の末尾にカンマを付け、`side` は1〜6、`author` は自分の名前にします。
3. `index.html` をダブルクリックし、登録件数と一覧に自分のお題が表示されることを確認します。
4. GitHub Desktop の **Changes** で変更を確認し、Summary を入力して **Commit to [ブランチ名]** を押します。**Push origin** の後、**Create Pull Request** から GitHub で PR を作成します。
5. コンフリクトが起きたら、講師と一緒に該当ファイルを開きます。両方のお題を残し、`<<<<<<<`、`=======`、`>>>>>>>` の行を削除してカンマを確認します。ローカルで表示を確認し、解消内容を Commit / Push します。GitHub の編集画面に **Accept both changes** が表示される場合も、結果を確認してください。

PR をマージした後、GitHub Pages への反映には少し時間がかかる場合があります。
