---
title: justfile の check-version-bumped で --excludes が -- の後ろにあり、テストだけの変更でも version の bump を求める
status: resolved
close_reason: --excludes を -- の前へ移した
category: bug
created: 2026-12-05T00:00:00+09:00
origin: kawaz/bump-semver のセッションから
---

# justfile の check-version-bumped で --excludes が -- の後ろにあり、テストだけの変更でも version の bump を求める

## 現象

justfile:112 が次の形で呼んでいる。

```
bump-semver vcs diff -q main@origin -- "$@" --excludes 'glob:src/**/*_wbtest.mbt' --excludes 'glob:src/**/*_test.mbt'
```

`--` より後ろは PATH フィルタとして扱われるので `--excludes` はフラグにならず、テストだけの変更でも差分ありと判定されて `compare gt` に進む。

## 確認 (2026-12-05、bump-semver v0.48.2、canonical の bump-semver で同じ形を実機比較)

- `--` の後ろに置いた形: `warning: PATH "--excludes" looks like a flag ...` が出て rc=1 (差分あり)
- `--` の前に置いた形: rc=0 (テストだけの変更は差分なし)
- テスト以外も変えた場合は、前に置いた形でも rc=1 (正しく検出される)

bump-semver 側の canonical justfile は `--excludes` を `--` の前へ移した (bump-semver の `docs/issue/archive/2026-10-10-justfile-check-version-bumped-excludes-after-dashdash.md`)。

## 直し方

`--excludes ...` の 2 つを `--` の前へ移す。

## 受け入れ条件

- [x] `just push` で `looks like a flag` の警告が出ない
- [x] テストファイルだけの変更で version の bump を求められない
