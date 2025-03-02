> [!important]
> Head tracking (position and rotation) does not work in the current 5.2.3.0 release of VRCFT. So you don't need to calibrate your head unless you have compiled the latest version of [VRCFT from GitHub](https://github.com/benaclejames/VRCFaceTracking)! And even then, you need a proper avatar that supports [DeskyMode](https://github.com/kusomaigo/DeskyMode).

> [!NOTE]
> It is recommended that you calibrate the module every time you move the phone's camera.

Calibration is important to get good facial tracking results. Do it in this order and you can calibrate the center of your eyes and head:
1. \[Optional\] Open VRChat, and minimize the game, but don't close it. (For example, use the [Alt + Tab](https://en.wikipedia.org/wiki/Alt-Tab) key combinations) 
2. [Open config file](Edit-Config)
3. Find `DoCalibration` for eyes and head.<br />[[/images/config/settings/calibratecenter/DoAutoCalibrationEyeFalse.png]][[/images/config/settings/calibratecenter/DoAutoCalibrationHeadFalse.png]]<br /><br />
4. Set `DoCalibration` to true for eyes and head.<br />[[/images/config/settings/calibratecenter/DoAutoCalibrationEyeTrue.png]][[/images/config/settings/calibratecenter/DoAutoCalibrationHeadTrue.png]]<br /><br />
5. Save file.
6. [Reload config](Reload-Config). After this action, you have 4 seconds before calibration starts. If you notice that you do not have time to perform the steps below, set the `WaitBeforeStartCalibrationSeconds` parameter in the configuration to a higher value and repeat the calibration.
7. Open the minimized game and look at the center of the screen in a comfortable head position. If you don't have a dot in the center of the screen or you haven't run VRChat, you can just look at the center of the screen.<br />[[/images/config/settings/calibratecenter/VRChatCenterMark.png]]<br /><br />
8. Wait ±10 Seconds. 

<br />

## I don't think the calibration happened at all
1. In VRCFT, click the "Output" tab.<br />[[/images/OpenOutputTab.png]]<br /><br />
2. You'll see logs similar to these:<br />[[/images/config/settings/calibratecenter/CenterCalibrationSuccess.png]]<br /><br />
3. If there are no such logs, then either you have not reloaded the config or you are modifying the wrong config file.