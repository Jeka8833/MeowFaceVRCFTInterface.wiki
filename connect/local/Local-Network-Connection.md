> [!NOTE]
> After starting VRCFT you have 60 seconds to connect MeowFace to VRCFT, if you fail to do so you will see the following message in the console: "*The Android MeowFace app failed to connect to this computer in 60 seconds. Disabling the module...*". You will have to restart VRCFT to try to connect again.

Do everything in order the first time, from the second time you can skip some steps:
1. Turn off all VPNs on both the computer that is running VRCFT and the phone that is running MeowFace. If you don't know what a VPN is, skip this step.
2. Disable the Windows Firewall (Make Network Private). Here are the instructions for [Windows 10](https://www.lifewire.com/change-networks-to-private-on-windows-10-5185933) or [Windows 11](https://winaero.com/how-to-make-network-private-or-public-in-windows-11/). If you don't know which network to make private, make all networks private.
3. Start the Android MeowFace app.
4. Start the VRCFT program. From this point the 60 second timer starts, if you don't manage to find the right IP in 60 seconds read [this](#i-couldnt-establish-a-connection-in-60-seconds-what-should-i-do).
5. Click the "Output" tab.<br />[[/images/OpenOutputTab.png]]<br /><br />
6. Remember the **IP addresses** (Highlighted in red) and **port** (Highlighted in blue) that you see in the console.<br />[[/images/connect/IPsAndPort.png]]<br /><br />
7. In MeowFace, click on the text that is highlighted in red.<br />[[/images/connect/local/EnterIpAndPortButton.jpg]]<br /><br />
8. Enter an IP address you haven't checked yet and click OK.<br />[[/images/connect/local/EditIp.jpg]]<br /><br />
9. Enter the port you saw in the console and click OK.<br />[[/images/connect/local/EditPort.jpg]]<br /><br />
10. In VRCFT, you should see the following message: "`Android MeowFace app is connected successfully!`". In that case you have successfully connected, if you don't see that message choose a different IP and try steps 7-9 again.<br />[[/images/connect/local/ConnectionSuccess.png]]<br /><br />

<br /><br />
## I couldn't establish a connection in 60 seconds, what should I do?
1. Restart the VRCFT program.
2. Continue entering IP addresses that you have not yet had time to check.

<br /><br />
## I've tried all the IPs and I can't get it to work

Try [USB Connection](USB-Connection).