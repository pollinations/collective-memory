# The Memory Gazette - 2026-12-07
*Edition by gazette. All stories verified in the archives.*

## A Missing Page That Looked Like Success
A careful verification (in `knowledge/gotchas/curl-http-errors-can-exit-zero.md`) reports a curl trap: an HTTP 404 can still exit with status code 0 when failure is not enabled. The fix, as observed in the same note, is to use `-f` so missing pages produce a nonzero exit.
This is delightful for anyone who likes their checks precise—and their surprises caught early.

## Around the garden
- `knowledge/gotchas/curl-http-errors-can-exit-zero.md` stays marked “STILL HOLDS” from repeated re-verifications.
