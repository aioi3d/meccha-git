# Git グラフ検証用リポジトリ

自作テキストエディタの Git グラフ、コミット詳細、差分、作業ツリー表示を確認するためのリポジトリです。`main` は初回コミットから続き、`origin/main` はその初回コミットを指しています。`fixture-local` はこのリポジトリ自身を指すローカルリモートです。

## グラフの見どころ

| 対象 | グラフやコミット詳細で確認できること |
| --- | --- |
| `main`、`feature/graph`、`feature/editor` | 複数段の分岐とマージ。機能ブランチ同士の合流もあります。 |
| `fixture/octopus-six`、`fixture/octopus-three` | 親がそれぞれ6つと3つあるマージ。 |
| `fixture/cross-east`、`fixture/cross-west` | マージ前の東西の先端を互いに取り込んだ履歴。共通のマージベースが2つあります。 |
| `archive/rebase-before`、`fixture/rebase-after` | 同じ変更を持つ6コミットが別の親から始まり、ハッシュがすべて変わっています。 |
| `archive/autosquash-before`、`fixture/autosquash-after` | リベース前の4コミットが `fixup` の取り込み後に3コミットになります。 |
| `feature/squash`、`fixture/squash-commit` | 5コミットの変更内容が、`main` 上の親1つのコミットにまとまっています。 |
| `fixture/cherry-pick-source`、`fixture/cherry-pick-copy` | `main` の修正を `release/0.x` にバックポート。同じパッチが異なるコミットにあります。 |
| `fixture/resolved-conflict` | 同じ行を編集した両側をマージし、第三の値 `theme=auto` を採用しています。 |
| `fixture/merge-revert`、`fixture/single-revert` | マージコミットの取り消しと、通常のコミットの取り消し。 |
| `archive/amend-before`、`fixture/amend-after`、`fixture/empty` | `--amend` 前後の履歴と、ツリーが親と同じ空コミット。 |
| `fixture/second-root`、`archive/orphan-snapshot` | `main` と祖先を共有しない独立した履歴。 |
| `preview/lane-01` 〜 `preview/lane-12`、`experiment/*` | 多数の未マージの先端と長いブランチ名。 |
| `v0.9.0`、`v1.0.0`、`fixture/start` | 注釈付きリリースタグと軽量タグ。 |
| `fixture/rename`、`fixture/copy`、`fixture/file-modes` | 日本語と空白を含むパスのリネーム、コピー、実行属性。バイナリ変更とファイル削除も履歴にあります。 |

## Git コマンドとの照合

~~~sh
git log --graph --all --oneline --decorate --date-order
git log --graph --oneline --decorate --first-parent main
git show -s --format="%h %p %s" fixture/octopus-six fixture/octopus-three
git merge-base --all fixture/cross-east fixture/cross-west
git range-diff fixture/rebase-base..archive/rebase-before fixture/rebase-target..fixture/rebase-after
git reflog show feature/rebased
git notes show fixture/resolved-conflict
git show -C --find-copies-harder --summary fixture/copy
git branch -avv
git stash list
git status --short
git diff --cached --stat
git diff --stat
~~~

## 最初から入っている作業ツリーの差分

| パス | 状態 |
| --- | --- |
| `specimens/staged.txt`、`specimens/new-staged.txt` | ステージ済みの変更と追加 |
| `specimens/delete-staged.txt`、`specimens/renamed-staged.txt` | ステージ済みの削除とリネーム |
| `specimens/partial.txt` | 同じファイルにステージ済みと未ステージの変更 |
| `specimens/unstaged.txt`、`specimens/delete-worktree.txt` | 未ステージの変更と削除 |
| `specimens/未追跡 メモ.txt`、`scratch/ignored.txt` | 未追跡と無視対象 |

スタッシュは2件あります。新しい方にはステージ済みと未ステージの変更、未追跡ファイルが入っています。