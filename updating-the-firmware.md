# Updating the Firmware

Updating the firmware for the older Mac Pro units can prove especially challenging as the process requires a remote server that no longer exists.  Working around that requires a little manual editing.

To begin, download the firmware for your Mac Pro 1,1.  You can get it from [Apple's support page] (https://support.apple.com/downloads/mac%2520pro).  The firmware is also included in this repo.  Cloning the project to your computer will provide those files.

The following instructions were originally found on the MacRumors forum.  you can review the original thread [here](https://forums.macrumors.com/threads/mac-pro-1-1-firmware-upgrade-issues.2174741/)

The firmware update tool itself was originally presented in a [thread on the netkas.org forum] (http://forum.netkas.org/index.php/topic,1094.0.html).

## Step 1 - Determine the firmware revision

This first step is quite simple - copy the firmware update file and the correct upgrade tool .zip file to your Mac Pro desktop.  The tool you will need depends on the current firmware version, which you can get from Finder under About This Mac.  Click on the "System Report" button and the firmware revision will be shown.

If your firmware revision is MP11.005D.B00, you will need to use the firmware update tool `Mac Pro 2006-2007 Firmware Tool (005D-B00).zip`  Other versions should have success with the 'MacPro2006-2007FirmwareTool.zip' file.  The difference has to do with the original tool failing to recognize the "B00" firmware because of extended date codes.  Specifically, The "B000" firmware had date codes applied after it.  Two known codes are 0709141354 and 0708280936.  That is, if you have a "B00" firmware, it's very likely either MP11.005D.B00.0709141354 or MP11.005D.B00.0708280936.  The B00-sepcific firmware tool will recognize these two date codes.

It *is* possible that other date codes exist for the B00 firmware revision.  If so, the tool can be updated using a hex editor to include those date codes as well.  The trouble, however, is figuring out what those date codes are.  There is a tool called [GeekBench] (geekbench.com) which can provide that date code.  However, only older versions (3 or less) will run on Lion or older versions of OSX.  Unfortunately, those versions require server support from GeekBench which has been discontinued.  In other words, the software will run, but it won't generate the necessary report.

In short, if your B00 has a different date code than one of the two listed previously, you're on your own to figure out how to find it.  If you do figure it out, please contact me and let me know so I can update the wiki.

[The netkas thread here] (http://forum.netkas.org/index.php/topic,1094.180.html) above goes into detail on how to modify the tool for additional date codes.

## Step 2 - Copy the Firmware

Once you've identified the necessary firmware, copy it to your MacOS desktop, along with the proper upgrade tool ZIP file.  Extract the zip file to your desktop.

## Step 3 - Mount the Firmware Image

You can mount the firmware image by simply double clicking the DMG file.  You can run the package within, but you should be told "This computer does not need this update".

## Step 4 - Run the Upgrade Tool

Double click on the upgrade tool.  This will open a dialog that allows you to upgrade to a 2007 Mac Pro or downgrade to a 2006 Mac Pro, depending on the revision you have.  If you are upgrading, click the button.  This will attempt to download the necessary files from a server that no longer exists.  It will generate error 5530.  However, it will also create a ram disk.  The ram disk is necessary to work around this error.

## Step 5 - Open a Terminal

Open a terminal from Finder -> Applications -> Utilities -> Terminal.  Then navigate to the desktop by typing "cd Desktop" and pressing Enter.

## Step 5 - Copy Files to Ram Disk

Open the Ram Disk and copy the 

