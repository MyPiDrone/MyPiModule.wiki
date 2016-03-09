The Raspberry PI2 consumes between 1A and 2A according to the WiFi is enabled or not and MAVproxy module (<a href="https://github.com/MyPiDrone/MyPiModule"><strong>MyPiModule</strong></a>) will therefore help preserve the battery and control various functions of RPI2 (AP Wifi, Video Wifibroadcast, shutdown, reboot etc.) from the radio (Taranis x9d opentx in our project)

The main functions of MyPiModule (MAVProxy module):

<strong>my_battery_check</strong> function:
<ul>
	<li>Preserve the minimum battery voltage if the drone is in STANDBY mode and if the engines are not armed. Under these conditions with a weak battery module executes the stop Raspberry PI 2 (init 0)</li>
</ul>
<strong>my_rc_check</strong> function:
<ul>
	<li>Run a shutdown of RPI2 from the radio:
<ul>
	<li>Conditions: STANDBY + DISARMED</li>
	<li>On the radio: LOW YAW (RC4) and ROLL HIGH (RC1)</li>
</ul>
</li>
	<li>Perform a reboot of RPI2 from the radio:
<ul>
	<li>Conditions: STANDBY + DISARMED</li>
	<li>On the radio: LOW YAW (RC4) and ROLL LOW (RC1)</li>
</ul>
</li>
	<li>enable / disable the wireless network from the radio wlan0:
<ul>
	<li>RC8 LOW (the low level is also used in flight for SINGLE MODE OFF) or RC8 MIDDLE (the neutral is also used in flight for SINGLE MODE ON): <strong>ifdown wlan0</strong></li>
	<li>RC8 HIGH: <strong>ifup wlan0</strong></li>
</ul>
</li>
	<li>enable / disable the video on wifibroadcast wlan1 from the radio:
<ul>
	<li>RC6 LOW (also used to tilt the camera left): <strong>Video wifibroadcast ON</strong></li>
	<li>RC6 HIGH (also used to tilt the camera to right): <strong>Video wifibroadcast OFF</strong></li>
</ul>
</li>
</ul>

<hr />

<strong>Logs: /var/log/mavproxy_MyPiModule.log</strong>

<hr />

&nbsp;

<strong>Parameters for functions and telemetry:</strong>
(Change in <strong>/.mavinit.scr</strong> or <strong>/root/.mavinit.scr</strong> if necessary).
<ul>
	<li><strong>mydelayinit</strong>: : 30 seconds delay to reboot or shutdown to allow cancel.</li>
	<li><strong>myminremain </strong>: 10% (low battery remaining mark).</li>
	<li><strong>myminvolt </strong>: 10V (battery low voltage mark).</li>
	<li><strong>mytimebat </strong>: 5sec interval data mesurement of the battery voltage.</li>
	<li><strong>mytimerc </strong>: 5sec interval data mesurement of the radio channels.</li>
	<li><strong>myrcvideo </strong>: channel to control video on / off, default 6.</li>
	<li><strong>myrcwlan0 </strong>: channel to control the AP wifi on / off, default 8.</li>
	<li><strong>myrcyaw</strong> and <strong>myrcroll </strong>: the two channels to control the shutdown or reboot, default 4 and 1.</li>
</ul>

<hr />

<strong>Console mode functions:</strong>
<ul>
	<li><strong>mybat </strong>: battery status</li>
	<li><strong>myshut</strong> : execute a shutdown (to cancel shutdown execute a new request in time delay of 30 secondes)</li>
	<li><strong>myreboot</strong> : execute a reboot (to cancel reboot execute a new request in time delay of 30 secondes)</li>
</ul>
Shutdown and reboot may be canceled : execute a new command before delay (30sec) to do that .

The STATUSTEXT progress message is displayed on the screen 2 on the telemetry radio.

A YAW MAX 3 seconds (ARMED) also cancels all requests for shutdown or reboot in progress.

<hr />

<strong>Here the module test procedure:</strong>
<ol>
	<li>Install MAVproxy with <strong>git clone <a href="https://github.com/Dronecode/MAVProxy">https://github.com/Dronecode/MAVProxy.git</a></strong></li>
	<li>Create your <strong>MAVProxy Module/modules/mavproxy_MyPiModule.py</strong> module available here: <strong>git clone <a href="https://github.com/MyPiDrone/MyPiModule">https://github.com/MyPiDrone/MyPiModule</a></strong></li>
	<li>Execute <strong>python setup.py build install</strong></li>
	<li>Execute ArduPilot:</li>
	<li><strong>/usr/bin/ArduCopter-quad -A /dev/ttyAMA0 -C udp:127.0.0.1:14550</strong></li>
	<li>Execute MAVProxy (in console mode remove --deamon) <strong>/usr/local/bin/mavproxy.py –master=udp:127.0.0.1:14550 –quadcopter –out=/dev/ttyUSB0,57600 –default-modules=’MyPiModule’ –daemon</strong>
You can also load the module when MAVProxy is already started with the command <strong>module load MyPiModul</strong>e or <strong>module reload MyPiModule</strong></li>
</ol>
You can add this self-loading in file /.mavinit.scr or /root/.mavinit.scr by adding the line <strong>module load MyPiModul</strong>e

MAVproxy load ten modules and <strong>--default-modules='MyPiModule'</strong> option allows load only the list of desired modules (comma separator) to consume less CPU on RPI2 and therefore less battery.
<ol start="6">
	<li>Observe the behavior in the log file: <strong>tail -f /var/log/mavproxy_MyPiModule.log</strong></li>
</ol>
example :

<hr />
<p style="font-size: xx-small;">2016-02-27 08:41:19 INFO Armed: False MyState: 3 Mythrottle 0 MyVolt 11617 MyCurrent 150 MyRemaining 97 MyRC2Raw 0 MyRC3Raw 0 : Reboot ByRadio
<br>
2016-02-27 08:41:19 INFO Armed: False MyState: 3 Mythrottle 0 MyVolt 11617 MyCurrent 150 MyRemaining 97 Reboot ByRadio after 30sec
<br>
2016-02-27 08:41:19 INFO Armed: False MyState: 3 Mythrottle 0 MyVolt 11617 MyCurrent 150 MyRemaining 97 MySeverity 1 MyStatusText Reboot ByRadio after 30sec at 08h41m19s
<br>
2016-02-27 08:41:20 INFO Armed: False MyState: 3 Mythrottle 0 MyVolt 11617 MyCurrent 150 MyRemaining 97 MySeverity 6 MyStatusText SIMPLE mode on
<br>
2016-02-27 08:41:23 INFO Armed: False MyState: 3 Mythrottle 0 MyVolt 11574 MyCurrent 164 MyRemaining 97 LowVolt &gt;10000 or LowRemain &gt;10 : Good status
<br>
2016-02-27 08:41:24 INFO Armed: False MyState: 3 Mythrottle 0 MyVolt 11579 MyCurrent 147 MyRemaining 97 ifup wlan0 RPI2
2016-02-27 08:41:24 INFO Armed: False MyState: 3 Mythrottle 0 MyVolt 11579 MyCurrent 147 MyRemaining 97 cmd ['ifup', 'wlan0'] sdtout
<br>
2016-02-27 08:41:24 INFO Armed: False MyState: 3 Mythrottle 0 MyVolt 11579 MyCurrent 147 MyRemaining 97 cmd ['ifup', 'wlan0'] stderr ifup: interface wlan0 already configured</p>


<hr />

Radio STATUSTEXT example (menu screen2 telem2.lua) :

<img class="alignnone wp-image-544" src="http://www.mypidrone.com/wp-content/uploads/2016/02/20160228_113522_mypimodule-300x270.jpg" alt="20160228_113522_mypimodule" width="589" height="530" />

