###KextsToPatch

######At this section you can add "custom" kext patches to be applied "on-the-fly" by Clover, this means that at the next update or reinstallation, you don't need to manually apply the patches to the kext.

######This settings can be found at your [config.plist] under [KernelAndKextPatches] section.

#   
######Here are some examples;

<b><span style="color:red">X must be replaced for the "ordering number" starting from 0, so, if you have more than one kext patch, first will be 0, second 1, third 2 and so on.</span></b>

#
<b>AppleAHCIPort patch to fix internal disks displayed as external (Orange Icon) by *Slice*</b>

<pre>&lt;key&gt;X&lt;/key&gt;
			&lt;dict&gt;
				&lt;key&gt;Name&lt;/key&gt;
				&lt;string&gt;AppleAHCIPort&lt;/string&gt;
				&lt;key&gt;Find&lt;/key&gt;
				&lt;data&gt;RXh0ZXJuYWw=&lt;/data&gt;
				&lt;key&gt;Replace&lt;/key&gt;
				&lt;data&gt;SW50ZXJuYWw=&lt;/data&gt;
			&lt;/dict&gt;</pre>

<b>IOAHCIBlockStorage patch to prevent freeze on some HDD when booting using kernelcache by *bcc9*</b>

<pre>&lt;key&gt;X&lt;/key&gt;
			&lt;dict&gt;
				&lt;key&gt;Name&lt;/key&gt;
				&lt;string&gt;IOAHCIBlockStorage&lt;/string&gt;
				&lt;key&gt;Find&lt;/key&gt;
				&lt;data&gt;pZAAAA==&lt;/data&gt;
				&lt;key&gt;Replace&lt;/key&gt;
				&lt;data&gt;kJCQkA==&lt;/data&gt;
			&lt;/dict&gt;

<b>IOAHCIBlockStorage patch to enable TRIM support for any SSD by scrax</b>

<pre>&lt;key&gt;X&lt;/key&gt;
			&lt;dict&gt;
				&lt;key&gt;Name&lt;/key&gt;
				&lt;string&gt;IOAHCIBlockStorage&lt;/string&gt;
				&lt;key&gt;Find&lt;/key&gt;
				&lt;data&gt;QVBQTEUgU1NE&lt;/data&gt;
				&lt;key&gt;Replace&lt;/key&gt;
				&lt;data&gt;AAAAAAAAAAAA&lt;/data&gt;
			&lt;/dict&gt;