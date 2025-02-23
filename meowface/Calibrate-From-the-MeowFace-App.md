> [!important]
> When calibrating, you should place the camera where it will stand during face tracking. It is also recommended to look at the computer monitor when calibrating, as the calibration values may differ due to the head position.

1. Select **any** parameter you want to calibrate.<br />[[/images/meowface/calibrate/SelectParameter.jpg]]<br /><br />
2. With the face, you try to get the highest possible (comfortable, **no need** to strain your face too much) value of the progress bar for you.<br />[[/images/meowface/calibrate/GetMaxValue.jpg]]<br /><br />
3. Increase the coefficient (It is called `Weight`) until the progress bar is full.<br />[[/images/meowface/calibrate/SetWeight.jpg]]<br /><br />


> [!NOTE]
> 1. Negative `Weight` values will disable the parameter. 
> 2. Always set the `Max` value to 1.
> 3. The `cheekPuff` parameter can require a very large `Weight` value, for the author of the instruction the `Weight` value was about 10.