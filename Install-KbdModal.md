
# Install my KbdModal windows keyboard driver

# 2019/10/11

## Description
This is my custom windows keyboard driver. I'm the only one who uses it, so you can ignore this page. I'm adding this for my own instruction.

## Install instructions

From an administrator cmd prompt:
   * Windows-X, Settings, Recovery, Restart Now
   * bcdedit.exe /set nointegritychecks on
   * bcdedit.exe -set loadoptions DISABLE_INTEGRITY_CHECKS
   * bcdedit.exe -set TESTSIGNING ON

   * 2019/10/10 cprint can do lcd images from .snip files. See testimage.snip and /opt/cprint/image.
   * 2019/06/27 cprint has some minor changes related to json messages.
   * 2019/06/19 PrinterExec has been renamed to cprint. the send command now uses the temp snippet file.
   * 2019/06/18 PrinterExec has metadata better capabilities.
   * 2019/06/17 PrinterExec has metadata capabilities. gcode has been renamed to snippet.

## Download

   https://currax-cprint.s3.amazonaws.com/cprint.deb

## Release Notes

This is the latest tinkerboard /opt/cprint release.
   * 2019/10/10 cprint can do lcd images from .snip files. See testimage.snip and /opt/cprint/image.
   * 2019/06/27 cprint has some minor changes related to json messages.
   * 2019/06/19 PrinterExec has been renamed to cprint. the send command now uses the temp snippet file.
   * 2019/06/18 PrinterExec has metadata better capabilities.
   * 2019/06/17 PrinterExec has metadata capabilities. gcode has been renamed to snippet.
