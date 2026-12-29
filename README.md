# blood-golden

Golden file testing library for Blood (`0.0.22`) with zero external Blood dependencies.

## Features

- **`golden.assert_golden(dir, name, actual)`** — compares `actual` against `<dir>/<name>` in normal `buck2 test` runs and fails with a readable unified diff and update hint on mismatch.
- **In-place golden updates** — run `UPDATE_GOLDENS=1 buck2 run <test_target>` (or `UPDATE_GOLDENS=true`) to create missing directories/files or update changed goldens directly in your source tree via `BLOOD_PACKAGE_ROOT` (exported automatically by `rules-blood`).
- **Mtime-safe writes** — skips writing when a golden file is already byte-identical, preserving existing timestamps and inodes.
- **Zero external dependencies** — built purely on Blood's standard library (`std.sys.Fs`, `std.sys.Env`, `std.test.Asserts`, `std.path`, `std.bytes`), including a self-contained line-level unified diff formatter.

## Setup (Buck2)

1. Pin `blood_golden` alongside `rules_blood` in `.buckconfig`:

   ```ini
   [cells]
   blood_golden = blood_golden

   [external_cells]
   blood_golden = git

   [external_cell_blood_golden]
   git_origin = https://github.com/ravi-upadhyay-pi/blood-golden.git
   commit_hash = <commit>
   ```

2. Add `@blood_golden//:golden` to your `blood_test` `deps` and stage your golden directory via `data`:

   ```starlark
   blood_test(
       name = "test",
       srcs = glob(["src/*_tests.blood"]),
       caps = ["Env", "Fs"],
       data = glob(["golden/**"]),
       deps = [
           ":lib",
           "@blood_golden//:golden",
       ],
   )
   ```

3. Call `golden.assert_golden` inside your tests:

   ```blood
   test "help output matches golden" {
       provide { std.sys.Host } {
           golden.assert_golden("golden", "help.golden", render_help())
       }
   }
   ```

## Updating goldens

```sh
# Verify goldens match (normal test run)
buck2 test //:test

# Create or update goldens in place
UPDATE_GOLDENS=1 buck2 run //:test
```
