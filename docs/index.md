# unicows documentation

The DLL exports all 506 functions of the `unicows.dll` from Microsoft.
These functions come from kernel32, user32, gdi32, advapi32, shell32,
comdlg32, winspool, winmm, version, mpr, rasapi32, secur32, oleacc,
oledlg, msvfw32, avicap32 and sensapi. Thus
[libunicows](https://libunicows.sourceforge.net), or the `unicows.lib`
from Microsoft, can load it in place of the DLL from Microsoft.

- [Building](building.md)
- [Using the DLL](using.md)
- [How it works](design.md)
- [Limits](limits.md)
- [Tests](testing.md)
- [License](license.md)
