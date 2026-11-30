# unicows

[![built with clang-retro](https://clang-retro.github.io/assets/brand/badges/built-with.svg)](https://clang-retro.github.io/)
[![target: Win32](https://clang-retro.github.io/assets/brand/badges/win32.svg)](https://github.com/clang-retro/unicows)

unicows is a free replacement for the Microsoft Layer for Unicode
(`unicows.dll`). It lets Unicode programs operate on Windows 95, 98 and
ME. Each W function changes its strings to the ANSI code page, calls the
A function of Windows 9x, and changes the results back. The DLL exports
all 506 functions of the DLL from Microsoft.

## Quick start

```sh
BIN=~/clang-retro/bin SYSROOT=~/clang-retro/sysroots/win9x-msvcrt sh build.sh
```

Link your program with libunicows and ship `build/unicows.dll` with it.

## Documentation

Refer to [docs/index.md](docs/index.md).

## License

unicows is under the GNU Affero General Public License, version 3 only.
If you ship the DLL, you must offer its source. Refer to
[LICENSE](LICENSE) and [docs/license.md](docs/license.md).
