# Building

It is built with the [clang-retro](https://github.com/clang-retro/dos-sdk)
toolchain and its `win9x-msvcrt` sysroot:

```sh
BIN=~/clang-retro/bin SYSROOT=~/clang-retro/sysroots/win9x-msvcrt sh build.sh
```

`build/unicows.dll` is the DLL. `build/opencow.dll` is the same file, under
the name that libunicows loads when there is no `unicows.dll`.
`build/libunicows-dll.a` links a program to the DLL directly, without
libunicows (which uses the system's own W functions on Windows NT).

The DLL imports only functions that Windows 95 has. Functions that only
later versions have (such as `GetFileAttributesExA` on 95, or the
security and dial-up functions where they are not installed) are found at
run time, and the W function fails with `ERROR_CALL_NOT_IMPLEMENTED` where
they are missing. The DLLs other than kernel32, user32, gdi32 and advapi32
are loaded the first time one of their functions is called.
