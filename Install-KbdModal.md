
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
