# Tests

`tests/run.sh` builds `tests/test.c` against the DLL and runs it in Wine
(32-bit Wine and, without a display, `xvfb-run`):

```sh
BIN=... SYSROOT=... sh tests/run.sh
```

Wine has a `unicows.dll` of its own, so the script tells Wine to load this
one. The test calls the DLL directly, as Wine reports itself as Windows NT
and libunicows would not use the DLL there. CI runs the build, the import
check of win32-sdk's `tools/check-imports.py` and the tests on every pull
request.
