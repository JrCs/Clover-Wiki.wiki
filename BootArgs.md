###Clover's BootArgs

######At this section you can add *"Boot Flags"* and *"Kernel Flags"* to be used by the system...

######Here we will list only Clover's proprietary *"Boot Flags"*, different flags, like for example, *npci=0x2000*, *npci=0x3000*, *darkwake=0*, etc..., should work as expected...

#
Flag                      | Action
--------------------------|------------------------------------------------------------------------
<b>WithKexts</b>          | *Boot OS X loading System Kexts and ignoring kernelcache.*
<b>-v</b>                 | *Verbose Boot.*
<b>-s</b>                 | *Boot OS X into Single User Mode.*
<b>-x</b>                 | *Boot OS X into SafeBoot (Safe Mode).*
<b>MountEFI=yes/diskX</b> | *Mount EFI partition at every boot or from disk X (X = disk number).*
<b>LogLineCount=0</b>     | *Set maximum number of lines for log file, default 0 (no Limit).*
<b>LogLocation=PATH</b>   | *Set the path for the log files to be saved.*
<b>LogEveryBoot=Yes/No</b>| *Save log files at every boot.*

