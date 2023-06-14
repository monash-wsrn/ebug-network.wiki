== Wide-angle camera connected to the R-Pi camera connector ==

<code>ls -al /dev/video*</code> output:
<pre>
crw-rw---- 1 root video 81,  0 Mar 20 14:33 /dev/video10
crw-rw---- 1 root video 81,  2 Mar 20 14:33 /dev/video11
crw-rw---- 1 root video 81,  4 Mar 20 14:33 /dev/video12
crw-rw---- 1 root video 81,  1 Mar 20 14:33 /dev/video13
crw-rw---- 1 root video 81,  3 Mar 20 14:33 /dev/video14
crw-rw---- 1 root video 81,  6 Mar 20 14:33 /dev/video15
crw-rw---- 1 root video 81,  7 Mar 20 14:33 /dev/video16
crw-rw---- 1 root video 81,  5 Mar 20 14:33 /dev/video18
crw-rw---- 1 root video 81,  8 Mar 20 14:33 /dev/video20
crw-rw---- 1 root video 81, 10 Mar 20 14:33 /dev/video21
crw-rw---- 1 root video 81, 11 Mar 20 14:33 /dev/video22
crw-rw---- 1 root video 81, 12 Mar 20 14:33 /dev/video23
crw-rw---- 1 root video 81,  9 Mar 20 14:33 /dev/video31
</pre>
This command gives us camera information  <code>sudo v4l2-ctl -d /dev/video11 -D</code>. 
<pre>
Driver Info:
	Driver name      : bcm2835-codec
	Card type        : bcm2835-codec-isp
	Bus info         : platform:bcm2835-codec
	Driver version   : 5.15.98
	Capabilities     : 0x84204000
		Video Memory-to-Memory Multiplanar
		Streaming
		Extended Pix Format
		Device Capabilities
	Device Caps      : 0x04204000
		Video Memory-to-Memory Multiplanar
		Streaming
		Extended Pix Format
Media Driver Info:
	Driver name      : bcm2835-codec
	Model            : bcm2835-codec
	Serial           : 0000
	Bus info         : platform:bcm2835-codec
	Media version    : 5.15.98
	Hardware revision: 0x00000001 (1)
	Driver version   : 5.15.98
Interface Info:
	ID               : 0x03000028
	Type             : V4L Video
Entity Info:
	ID               : 0x0000001d (29)
	Name             : bcm2835-codec-isp-source
	Function         : V4L2 I/O
	Pad 0x0100001e   : 0: Source
	  Link 0x02000024: to remote pad 0x1000020 of entity 'bcm2835-codec-isp-proc' (Video Scaler): Data, Enabled, Immutable

</pre>