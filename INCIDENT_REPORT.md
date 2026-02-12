# Incident Report: Payment Commission Bug

## Bug Discovery
- Found using: git bisect start
- Problematic commit: 8a024d335bbf850fa7f2cc42af9050029285aab4
- Author: gbq38u

## Root Cause
The bug was introduced in the "Optimize commission calculation" commit where:
1. Commission calculation was changed to return rate instead of amount
2.  возвращаем rate, а не сумму

## Fix Applied
- Reverted commit: 9b3c9b6
- Fix commit: bb507dc
- Verification: посмотрел файл

## Stash Usage
- Stashed work: Незакоммиченные изменения по фиче progressive commission  перед дальнейшими операциями с историей.
- Stash command used:  `git stash push -m "WIP: Progressive commission feature"`
- Recovery successful: Yes (восстановлено через `git stash pop`)

## Reflog Recovery
- Lost commit:  Коммит с изменениями, потерянный после `reset` (нужно было вернуть изменения в ветку)
- Recovery command: git cherry-pick
- Restored SHA: 1416ff0

## Lessons Learned
-`git stash` удобно временно убирать незакоммиченные правки перед risky-операциями (rebase/reset) и потом возвращать их.
- `git reflog` позволяет найти “потерянные” коммиты после переписывания истории и восстановить их через `cherry-pick`.
- После `rebase -i` история переписывается, поэтому для уже запушенной ветки нужен `git push --force-with-lease`.
