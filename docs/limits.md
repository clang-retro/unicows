# Limits

* Text that the ANSI code page cannot show is lost on the way to the A
  functions, as with Microsoft's DLL.
* `mmioOpenW` with an I/O procedure given in its `MMIOINFO` passes it on
  unchanged; procedures installed with `mmioInstallIOProcW` get W names.
* The notifications of MCI windows (`MCIWNDM_NOTIFYMEDIA`) reach the parent
  with A strings.
* `OleUIPromptUserW` converts the string argument of the standard templates
  only.
