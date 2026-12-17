---
description: コミット済みの内容を GitHub に送り、GitHub Pages で公開する（初回はリポジトリを作る）
---

コミット済みの内容を GitHub に送り（push）、GitHub Pages で公開します。次の順に、1つずつ進めてください。各コマンドの前に、何をするか（何を・どこへ）を1行で説明してください。

1. `git status` を実行する。コミットしていない変更があれば、ここで止まり「先に /save をしてください」と伝える。
2. `gh auth status` を実行する。ログインしていなければ、止まって「スライドの演習A ③（gh auth login）を自分のターミナルで」と伝える（`gh auth login` は実行しない）。
3. `git remote -v` を実行し、`origin` があるか確かめる。
4. **`origin` がない（初めて）とき**：
   - 「このフォルダの名前で、**公開（public）**のリポジトリを GitHub に作る。中のファイルは誰でも見られる」と説明してから、
   - `gh repo create <このフォルダの名前> --public --source=. --remote=origin --push` を実行する。
   - 同じ名前のリポジトリがあって失敗したら、止まって人に名前を決めてもらう（勝手に別の名前にしない）。
5. **`origin` がある（2回目から）とき**：`git push` を実行する。
6. Pages の状態を `gh api "repos/{owner}/{repo}/pages"` で確かめる。まだない（404）ときだけ、次で有効にする：
   `gh api -X POST "repos/{owner}/{repo}/pages" -f "source[branch]=main" -f "source[path]=/"`
   失敗したら止まって、`gh browse --settings` で設定画面を開けば、手で設定できると伝える（Settings → Pages → Deploy from a branch → main・/(root) → Save）。
7. 公開 URL を `gh api "repos/{owner}/{repo}/pages" --jq .html_url` で表示する。「反映まで数分かかることがある。Live Preview で入れたデータは、公開 URL では出てこない（ブラウザの保存場所がサイトごとに別だから）」と伝えて終わる。
