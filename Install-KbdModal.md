
# Install my KbdModal windows keyboard driver

# 2019/10/11

## Description
This is my custom windows keyboard driver. I'm the only one who uses it, so you can ignore this page. I'm adding this for my own instruction.

## Install instructions

### Useful links

https://mywindowshub.com/solved-the-value-is-protected-by-secure-boot-policy-and-cannot-be-modified-or-deleted/

https://windowsreport.com/driver-signature-enforcement-windows-10/


### Enable unsigned device drivers

From the desktop:
   * Windows-X, Settings, Recovery, Restart Now
   * Bootup screen will come up, choose an option.
   * Troubleshoot
   * Advanced options
   * UEFI Firmware settings
   * Restart
   * Security
   * Secure Boot, Change configuration, select none
   * reboot, the red unlock sign should show at top of screen





From an administrator cmd prompt:
   * bcdedit.exe /set nointegritychecks on
   * bcdedit.exe -set loadoptions DISABLE_INTEGRITY_CHECKS
   * bcdedit.exe -set TESTSIGNING ON


### Install the driver

From File Explorer:
   * D:\MyLaptop\KbdModal\AAA_driver11
   * aaa_install.bat

