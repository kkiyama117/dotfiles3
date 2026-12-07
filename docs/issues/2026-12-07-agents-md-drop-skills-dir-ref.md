# AGENTS.md: drop the `.agents/skills` folder reference

**Date:** 2026-12-07
**Status:** closed

## Context

- `AGENTS.md` の「AI Agent skills」節に
  `And you can use AI agents skill in `.agents/skills` folder.` という 1 行があった
- `/data/dotfiles3/.agents/skills` は存在しない（2026-12-07 に確認）。
  リポジトリ内の他の文書もこのパスを参照していない

## Problem

- 存在しないディレクトリを案内しており、エージェントの誤誘導になる

## Acceptance criteria

- `AGENTS.md` からこの 1 行が削除されている
- 同節の他のルール（ローカル docs 優先、判断できない衝突はユーザーに確認）は変更しない

## Resolution

- 1 行を削除した。相互参照ファイル（`09-review.md`, `00-document-management.md`）には
  該当記述がないため、同期の変更はない
