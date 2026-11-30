# Using the DLL

Link a Unicode program with libunicows (see the
[win32-sdk](https://github.com/clang-retro/win32-sdk) README) and ship
`unicows.dll` with it. On Windows NT, libunicows uses the system's W
functions and the DLL is not loaded.
