To find out whether you have successfully installed or uninstalled the module, follow these steps in order:
1. Click the "Output" tab.<br />[[/images/OpenOutputTab.png]]<br /><br />
2. You will see the following similar pattern:<br />[[/images/install-update-uninstall/validate/FindSuccessInLog.png]]<br /><br />
3. [Try to understand what you got](#log-interpretation)

## Log interpretation

> [!TIP]
> Please do not confuse the prefix “MeowFaceVRCFTInterface” and “MeowFaceExtTrackingInterface”, they are different plugins!
> 
> The prefix you need is “MeowFaceVRCFTInterface”!
> 
> And don't install two MeowFace modules, choose something one!

- If you have successfully found the string: `[MeowFaceVRCFTInterface] Information: MeowFace interface is waiting for connection.` - this means that the module has been **successfully installed** and is ready for use.
<br />

- If you found only mentions of the `MeowFaceVRCFTInterface` prefix - then **something is broken**, and you need to read the log to understand the cause.
<br />

- If you can't find anything similar to `MeowFaceVRCFTInterface` at all - then the **module is not installed**.