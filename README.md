# judgment gate — a thirty-second demo

This repo exists to let you watch one pull request go red for a reason that is not a test failure: **the change contradicts a decision someone already recorded.**

Three clicks:

1. **Use this template** (top right) → create your own copy.
2. Open the **Actions** tab. `gate` is already running on the first commit.
3. Read the red job's summary: it names the judgment that collided, its scope, and the similarity.

No install, no store to prepare, no tokens. The workflow points at the demo store bundled inside the `intent-memory` wheel (`root: demo`), so it works in your copy from the first second.

<img src="https://leongaooo.github.io/intent-memory/gate-red-run.png" alt="Run summary: collision job reports intent-memory review_existing, similarity 0.333 against 订单列表默认每页 50 条; fresh job reports record_new_evidence" width="696">

This is from [the run this repo already made](https://github.com/leongaooo/intent-memory-gate-demo/actions/runs/51740775137); the four-job version runs in [every later run](https://github.com/leongaooo/intent-memory-gate-demo/actions/runs/51747225627).

## What the six jobs do

| job | statement it checks | what you should see |
|---|---|---|
| `collision` | `订单列表每页 20 条，和系统默认保持一致` | **fails**, `next-action: review_existing`, hits `订单列表默认每页 50 条` |
| `fresh` | `日志保留 30 天，超期自动清理` | passes, `next-action: record_new_evidence` |
| `pointer` | `结算页金额保留两位小数，四舍五入` | passes — and it is the only job that writes `@v0`, so the moving pointer gets exercised for real instead of being trusted |
| `nostore` | `订单列表每页 20 条，和系统默认保持一致`, with no `root` given | passes with `next-action: no_store`. This repo has no `.intent` committed, so this is your first run: the step says what is missing and how to make one, instead of going red for a setup reason |
| `printed` | same colliding line | **fails** — and this job is `intent check --workflow`'s output pasted in verbatim, only `root` changed to `demo`. It exists because "the snippet works" should be a run, not a sentence |
| `contributed` | `把摄取表的空业务键行直接删除` | **fails** — and the store behind it (`contributed-store/`) is not mine: it is the fourth preset contributed from outside (PR #13, data analyst), three judgments built into a real store. Contributed data does not stop at a README line; it can stop a change |

The rule being tested in the first job — the demo store's “orders list defaults to 50 per page” — is a stand-in for the kind of line a real repo carries: *we tried 20, it broke something, 50 is the number*. The collision job is what happens when a later PR quietly moves it back.

## Point it at your own judgments

Replace `root: demo` with a store committed in your repo:

```bash
mkdir -p .intent && cp -R ~/.intent-memory/data .intent/data
```

```yaml
- uses: leongaooo/intent-memory@v0
  with:
    root: .intent
    text: 你想加的那句话
    project: your-project
```

Then edit `.github/workflows/gate.yml` → **Run workflow** with any statement you like. `fail-on: never` reports without failing while you are still tuning; `fail-on: strict` fails when the store is missing, for repos where a committed store is a hard rule.

**Ask before you push, without a runner.** The same check runs locally, read-only:

```bash
pipx run --spec intent-memory intent gate --demo --text "订单列表每页 20 条"   # bundled demo store
pipx run --spec intent-memory intent gate --text "你想加的那句话" --project your-project   # your own store in INTENT_HOME
```

It prints red or green, the judgment it hit, and the similarity — the same path this workflow takes. Add `--report break.md` and it fills in the report template when the gate stays green on a line that should have gone red.

## What this does not do

- It is not a semantic prover. The check is word-level similarity plus query coverage; a reworded version of a settled judgment can slip past. `fail-on: review_existing` means *a human looks again*, not *automatic veto*.
- It reads the store, never writes it. Nothing is recorded by running this.

## If it stays green when it should have gone red

That is the report worth the most. Open one on the main repo — two minutes, no account gymnastics:

**[gate report](https://github.com/leongaooo/intent-memory/issues/new?template=gate-report.yml)** — paste the run link, say what you expected. Fixed the same day.

---

Docs: [docs/action.md](https://github.com/leongaooo/intent-memory/blob/main/docs/action.md) · Marketplace: [intent-memory judgment gate](https://github.com/marketplace/actions/intent-memory-judgment-gate) · Main repo: [leongaooo/intent-memory](https://github.com/leongaooo/intent-memory)

### 中文一句话

点 **Use this template** → 进 Actions → 看那个红掉的 job，summary 里写着它撞上了哪条判断。想换自己的库，把 `root: demo` 改成 `.intent`。
