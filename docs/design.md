# How it works

* Strings are converted with the ANSI code page, or the OEM code page for
  the file functions after `SetFileApisToOEM`, and the console's code pages
  for the console functions. `MultiByteToWideChar` and
  `WideCharToMultiByte` handle UTF-7 and UTF-8 themselves, as Windows 95
  does not.
* Window procedures: a W window procedure is given to the system as an A
  one, a small thunk that converts each message (text, characters,
  `CREATESTRUCT`, edit, list box and combo box messages, DBCS characters)
  before calling it. `SendMessageW` and the like convert the other way for
  A windows. `GetWindowLongW` and `IsWindowUnicode` see through the thunks.
* The structures with strings (`OPENFILENAME`, `CHOOSEFONT`, `PRINTER_INFO_2`,
  `RASENTRY`, `NETRESOURCE`, ...) are copied field by field. Their hook
  procedures get the caller's W structure, and the messages that carry
  structures (`CDM_GETFILEPATH`, `WM_CHOOSEFONT_GETLOGFONT`,
  `FINDMSGSTRING`, ...) are converted.
* Some functions are implemented here rather than converted: the `lstr`
  functions, `wsprintfW`, `FormatMessageW`, `LoadStringW`, `CharUpperW` and
  the character classes (with their own case tables), `IsTextUnicode`, the
  resource update functions (`BeginUpdateResource` and the rest, which
  Windows 9x does not have, also as A functions) and `VerQueryValueW`.
* `GetProcAddress` gives the W functions of this DLL when a program looks
  them up in a system DLL at run time.
