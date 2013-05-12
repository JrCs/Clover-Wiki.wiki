###Kernel And Kext Patches

######At this section on [config.plist], you can setup "Automatic Binary Patches" that Clover will apply to the kext "on-the-fly" and ending with the necessity to manually "bin patch" the kext at every update or reinstallation...

######There are predefined patches and also, you can make "custom" patches via [KextsToPatch]...

######Some of this patches can be enabled or disabled via [GUI] under [Binaries Patching] menu.

######<b><span style="color:red">This is only for "Binary Patch", for now, there's no possibility to make changes to XML files, for example, add your Vendor and DeviceID to the Info.plist file.</span></b>

######The following settings are available;

#
Patch                                    | Description
-----------------------------------------|---------------------------------------------------------
Debug                                    | Enable *Kext Patching* debug.
KernelCpu                                | Enable *Kernel Patch* for unsupported Intel CPU.
ATIConnectorsController                  | Inject *ATI Connectors* to the host controller.
ATIConnectorsData                        | Inject *ATI Connectors* to the host controller.
ATIConnectorsPatch                       | Patch and Inject *ATI Connectors* to the host controller.
AsusAICPUPM                              | Patch AppleIntelCPUPowerManagament.kext for ASUS Native PM.
AppleRTC                                 | Patch AppleRTC.kext
[KextsToPatch]                           | Allow custom kext patching.

#
* * *
####KernelAndKextPatches Sample
* * *
<pre>&lt;key&gt;KernelAndKextPatches&lt;/key&gt;
	&lt;dict&gt;
		&lt;key&gt;Debug&lt;/key&gt;
		&lt;string&gt;No&lt;/string&gt;
		&lt;key&gt;KernelCpu&lt;/key&gt;
		&lt;string&gt;No&lt;/string&gt;
		&lt;key&gt;ATIConnectorsController&lt;/key&gt;
		&lt;string&gt;6000&lt;/string&gt;
		&lt;key&gt;ATIConnectorsData&lt;/key&gt;
		&lt;string&gt;000400000403000000010000210302040400000014020000000100000000040310000000100000000001000000000001&lt;/string&gt;
		&lt;key&gt;ATIConnectorsPatch&lt;/key&gt;
		&lt;string&gt;040000001402000000010000000004040004000004030000000100001102010500000000000000000000000000000000&lt;/string&gt;
		&lt;key&gt;AsusAICPUPM&lt;/key&gt;
		&lt;string&gt;No&lt;/string&gt;
		&lt;key&gt;AppleRTC&lt;/key&gt;
		&lt;string&gt;Yes&lt;/string&gt;
		&lt;key&gt;KextsToPatch&lt;/key&gt;
		&lt;dict&gt;
			&lt;key&gt;0&lt;/key&gt;
			&lt;dict&gt;
				&lt;key&gt;Name&lt;/key&gt;
				&lt;string&gt;VoodooHDA&lt;/string&gt;
				&lt;key&gt;Find&lt;/key&gt;
				&lt;data&gt;SGVhZHBob25lcwA=&lt;/data&gt;
				&lt;key&gt;Replace&lt;/key&gt;
				&lt;data&gt;VGVsZXBob25lcwA=&lt;/data&gt;
			&lt;/dict&gt;
			&lt;key&gt;1&lt;/key&gt;
			&lt;dict&gt;
				&lt;key&gt;Name&lt;/key&gt;
				&lt;string&gt;AppleHDAController&lt;/string&gt;
				&lt;key&gt;Find&lt;/key&gt;
				&lt;data&gt;TA==&lt;/data&gt;
				&lt;key&gt;Replace&lt;/key&gt;
				&lt;data&gt;TA==&lt;/data&gt;
			&lt;/dict&gt;
			&lt;key&gt;2&lt;/key&gt;
			&lt;dict&gt;
				&lt;key&gt;Name&lt;/key&gt;
				&lt;string&gt;IOBlockStorage&lt;/string&gt;
				&lt;key&gt;Find&lt;/key&gt;
				&lt;data&gt;TA==&lt;/data&gt;
				&lt;key&gt;Replace&lt;/key&gt;
				&lt;data&gt;TA==&lt;/data&gt;
			&lt;/dict&gt;
			&lt;key&gt;3&lt;/key&gt;
			&lt;dict&gt;
				&lt;key&gt;Name&lt;/key&gt;
				&lt;string&gt;AppleAHCIPort&lt;/string&gt;
				&lt;key&gt;Find&lt;/key&gt;
				&lt;data&gt;RXh0ZXJuYWw=&lt;/data&gt;
				&lt;key&gt;Replace&lt;/key&gt;
				&lt;data&gt;SW50ZXJuYWw=&lt;/data&gt;
			&lt;/dict&gt;
		&lt;/dict&gt;
	&lt;/dict&gt;</pre>

 