# Fork synchronisation

The [daily job](.github/workflows/sync-forks.yml) syncs eligible owned forks with their upstream repositories. It also accepts a manual run on `main`. Archived and disabled forks are excluded. Runs are serialised.

Keep the sync token scoped to the intended repositories. Only totals are printed in public logs. If a sync fails, inspect the affected forks privately and resolve divergence manually. Never force a sync or discard local work.
