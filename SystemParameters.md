###System Parameters

######At this section on [config.plist], you can setup "System Parameters" that Clover will use as default and ending with the necessity to manually insert this values at each reboot...

######Some of this parameters can be changed via [GUI] under Main [Options] menu.

######The following settings are available;

#
Option                                   | Description
-----------------------------------------|---------------------------------------------------------
boot-args                                | Insert [BootArgs].
prev-lang:kbd                            | Define Clover's [GUI] Default Language.*
DefaultBootVolume                        | Define Default Boot Partition.
CustomUUID                               | Inject [Custom UUID] (Universally Unique IDentifier).
InjectSystemID                           | Enable Clover's Automatic ID Injection.
LegacyBoot                               | Define how Clover will handle [Legacy Boot].
BacklightLevel                           | Define Display Brightness.

######*Available Languages are English (en:0), Russian (ru:0), Italian (it:0), Spanish (es:0), Brazilian Portuguese (pt:0), Polish (pl:0), German (ge:0), Indonesian (id:0), Korean (ko:0), French (fr:0) and Ukranian (ua:0).

#
* * *
####SystemParameters Sample

<pre>&lt;key&gt;SystemParameters&lt;/key&gt;
	&lt;dict&gt;
		&lt;key&gt;boot-args&lt;/key&gt;
		&lt;string&gt;-v arch=i386 slide=0&lt;/string&gt;
		&lt;key&gt;prev-lang:kbd&lt;/key&gt;
		&lt;string&gt;ru:0&lt;/string&gt;
		&lt;key&gt;DefaultBootVolume&lt;/key&gt;
		&lt;string&gt;MacHDD&lt;/string&gt;
		&lt;key&gt;CustomUUID&lt;/key&gt;
		&lt;string&gt;511CE200-1000-4000-9999-010203040506&lt;/string&gt;
		&lt;key&gt;InjectSystemID&lt;/key&gt;
		&lt;string&gt;No&lt;/string&gt;
		&lt;key&gt;LegacyBoot&lt;/key&gt;
		&lt;string&gt;PBR&lt;/string&gt;
		&lt;key&gt;BacklightLevel&lt;/key&gt;
		&lt;string&gt;0x0501&lt;/string&gt;
	&lt;/dict&gt;</pre>