# 18 - CI status and next steps (2026-12)

Status note for the `ci` workflow and what to do next.

## Windows temp-dir lock (fixed)

The windows-x64 job failed in `tests/check-cpp-os.py` with `PermissionError: WinError 32`.
`with sqlite3.connect(db)` only ends a transaction and does not close the connection, so
`index.db` stayed open and the test teardown could not delete the directory. The test now uses
`contextlib.closing(sqlite3.connect(...))`. Other tests that call `sqlite3.connect` without
closing (check-secrets, check-baseline-sarif, check-db, check-autofix, check-db-lmcode) have not
failed on Windows so far, but are the first places to look if a similar lock error appears.

## Next

- Watch the next `ci` run on all six native jobs.
- Close SQLite connections in the remaining tests listed above as a precaution.
