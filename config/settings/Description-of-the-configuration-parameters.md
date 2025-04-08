> [!NOTE]
> The parameter path will be given in [JSONPath](https://en.wikipedia.org/wiki/JSONPath) format. 

### $.MeowFacePort
> Range: \[0 - 65535\]

Specifies the preferred port to which MeowFace should connect. If the port is busy, the next closest port will be selected.
<br /><br />
### $.SearchMeowFaceTimeoutSeconds
> Range: \[0 - 65535\], Type: Seconds

The time the module will wait for a connection from MeowFace, if no one connects during this time the module will be disabled. If set to 0, the module will wait forever for a connection.
<br /><br />
### $.MeowFaceReadTimeoutMilliseconds
> Range: \[0 - 2147483648\], Type: Milliseconds

The time after which it will be considered that MeowFace is disconnected or there are network problems. If set to 0, the module will wait forever for the next packet.
<br /><br />
### $.ShowAllLogs
> Range: \[true | false\]

If the value is set to `true`, the module will log everything. But it can also create a very large log file. Can only be useful when trying to debug bugs in the module.
<br /><br />
### $.BypassOtherModulesBlock
> Range: \[true | false\]

Allows other modules to attempt to load. This will allow you to mix multiple modules. But the function may not work very well because of the order in which modules are loaded.
<br /><br />
### $.BypassOtherModulesBlockEyePriority
> Range: \[true | false\]

If $.BypassOtherModulesBlock is enabled and the module is loaded first. The $.BypassOtherModulesBlockEyePriority parameter selects how the module will present itself. If this parameter is enabled, the module presents itself as having support for eyes only, otherwise the module presents itself as having support for expression only.
<br /><br />
### $.\*.IsEnabled
> Range: \[true | false\]

Enables or disables individual parts of face/head tracking.
> If you need to disable only a few specific parameters, see [this instruction](Calibrate-from-the-MeowFace-App).

<br />
A more accurate list of what's responsible for what:

| Module                                    | MeowFace                                                                                                                                                                                                                     |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $.EyeMapper.IsEnabled                     | eyeBlink_L, eyeBlink_R, eyeLookDown_R, eyeLookDown_L, eyeLookOut_L, eyeLookOut_R, eyeLookIn_L, eyeLookIn_R, eyeLookUp_L, eyeLookUp_R, eyeSquint_L, eyeSquint_R, eyeWide_L, eyeWide_R                                         |
| $.BrowMapper.IsEnabled                    | browInnerUp_L, browInnerUp_R, browOuterUp_L, browOuterUp_R, browDown_L, browDown_R                                                                                                                                           |
| $.CheekMapper.IsEnabled                   | cheekPuff                                                                                                                                                                                                                    |
| $.JawMapper.IsEnabled                     | jawOpen, jawLeft, jawRight                                                                                                                                                                                                   |
| $.LipAndMouthMapper.IsEnabled             | mouthFrown_L, mouthFrown_R, mouthFunnel, mouthLeft, mouthLowerDown_L, mouthLowerDown_R, mouthPucker, mouthRight, mouthRollLower, mouthRollUpper, mouthShrugUpper, mouthSmile_L, mouthSmile_R, mouthUpperUp_L, mouthUpperUp_R |
| $.NoseMapper.IsEnabled                    | noseSneer_L, noseSneer_R                                                                                                                                                                                                     |
| $.TongueMapper.IsEnabled                  | tongueOut                                                                                                                                                                                                                    |
| $.HeadPositionAndRotationMapper.IsEnabled | headDown, headLeft, headRight, headRollLeft, headRollRight, headUp. *There are also parameters that cannot be seen in MeowFace.*                                                                                             |

### $.EyeMapper.Source.HelpBlinkWithEyeSquint
> Range: \[true | false\]

It helps to close the avatar's eyes when you squint. Uses the `eyeSquint_L` and `eyeSquint_R` parameters to control the `eyeBlink_L` and `eyeBlink_R` parameters.
<br /><br />
### $.EyeMapper.FocusRange.FocusStaticShift
> Range: \[-45.0 - 45.0\], Type: Degree

Rotates your eyes by a specified angle along the X-axis to create the illusion that you are looking at a specific point. This is necessary to compensate for the distance between you and the monitor screen, since after being calibrated to the center, your eyes would be looking straight ahead. A negative angle will cause strabismus.
<br /><br />
### $.CheekMapper.CheekSquintFromMouthSmile
> Range: \[true | false\]

Emulates the `CheekSquintRight` and `CheekSquintLeft` parameters using the `mouthSmile_R` and `mouthSmile_L` parameters.
<br /><br />
### $.LipAndMouthMapper.MouthUpperDeepenFromMouthUpperUp
> Range: \[true | false\]

Emulates the `MouthUpperDeepenRight` and `MouthUpperDeepenLeft` parameters using the `mouthUpperUp_R` and `mouthUpperUp_L` parameters.
<br /><br />
### $.LipAndMouthMapper.MouthDimpleFromMouthSmile
> Range: \[0.0 - 10.0\]

Emulates the `MouthDimpleRight` and `MouthDimpleLeft` parameters using the `mouthSmile_R` and `mouthSmile_L` parameters. Also during emulation, the parameters are multiplied by the set value. If the value is <0 or >10, emulation is disabled.
<br /><br />
### $.LipAndMouthMapper.MouthStretchFromMouthFrown
> Range: \[0.0 - 10.0\]

Emulates the `MouthStretchRight` and `MouthStretchLeft` parameters using the `mouthFrown_R` and `mouthFrown_L` parameters. Also during emulation, the parameters are multiplied by the set value. If the value is <0 or >10, emulation is disabled.
<br /><br />
### $.HeadPositionAndRotationMapper.Source.\*
> Range: \[true | false\]

These options allow you to disable certain axes of character movement.
- X-axis - responsible for left and right movements.
- Y-axis - responsible for up and down movements.
- Z-axis - responsible for forward and backward movements.
<br /><br />
### $.\*.Boost.\*
> Range: It can be a very large number.

Amplifies the values for certain axes, the axis value will be multiplied by the value you set. If the value after multiplication exceeds the permissible VRCFT values, the nearest permissible value will be selected.
<br /><br />
### $.\*.CenterCalibration.DoCalibration
> Range: \[true | false\]

If this value is set to `true`, the [center calibration](Calibrate-Center) procedure will be started after the configuration is loaded/reloaded. This value will automatically be set to `false` when calibration is complete.
<br /><br />
### $.\*.CenterCalibration.AverageSampleCount
> Range: \[1 - 65535\]

Specifies the number of recorded values required to calibrate the center. The more values, the more averaged the calibration will be and the longer it will take. 
<br /><br />
### $.\*.CenterCalibration.Shift.\*
> Range: \[-1.0 - 1.0\]

In most cases you don't need to set these values manually, the values will set automatically if you do [this instruction](Calibrate-Center).

These values are responsible for shifting the center of the axis.
<br /><br />
### $.\*.CenterCalibration.RangeNormalization.\*
> Range: \[true | false\]

Allows you to fix values that are too large or not large enough due to center shift by using two linear functions instead of one linear function.

For those who are not afraid of graphs, it may become clearer:<br />
[[/images/config/settings/description/RangeNormalizationExample.png]]