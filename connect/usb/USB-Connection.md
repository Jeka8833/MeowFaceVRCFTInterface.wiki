> [!important]
> Warning, in some countries mobile operators charge money for using cellular internet. It is better to disconnect from cellular internet so as not to pay for it (If you know that they may demand money for this).

1. Create a local network between your computer and your phone as shown in [this article](https://www.geeksforgeeks.org/what-is-usb-tethering-and-how-to-enable-it/). Finding the USB Tethering setting may be different from what is shown in the video, google it if you can't find it using these instructions.
2. Connect MeowFace to VRCFT as shown in [this article](Local-Network-Connection).

<br /><br />

## Life Hack for Manual Connection

You can shorten the list of IP addresses that need to be checked. When USB Tethering is enabled, additional IP addresses will appear in the VRCFT logs that need to be entered into MeowFace, IPs that remain the same you just ignore.

Here's the sequence of steps to perform the Life Hack:
1. Start the VRCFT program.
2. Click the "Output" tab.<br />[[/images/OpenOutputTab.png]]<br /><br />
3. Remember the IP addresses you see in the console.<br />[[/images/connect/IPsAndPort.png]]<br /><br />
4. [Enable USB Tethering](https://www.geeksforgeeks.org/what-is-usb-tethering-and-how-to-enable-it/).
5. Restart the VRCFT program.
6. Click the "Output" tab.<br />[[/images/OpenOutputTab.png]]<br /><br />
7. Remember the IP addresses you see in the console.<br />[[/images/connect/usb/UsbIPs.png]]<br /><br />
8. Compare the IP addresses that you have remembered. You will see that there are more IPs (I've highlighted them in green for the example). If there is nothing added to the list, then you have not enabled USB Tethering correctly.<br />[[/images/connect/usb/CompareWithUsbT.png]]<br /><br />
9. Continue with [this instruction](Local-Network-Connection), just note that you now know the IP addresses you should check.
