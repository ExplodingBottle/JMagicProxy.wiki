# Windows Update error 0x800B0001

This error is caused because a file or a HTTPS connection uses a certificate that is:
1. Not located in the Trusted Root Certification Authorities of the computer
2. Not signed by Microsoft.

## Solution 1: Checking if the certificate is correctly installed.
> 1. Run **mmc.exe**.
> 2. Inside of MMC, do **Console and Add/Remove Snap-in**.
> 3. Press the **Add** button inside of the Add/Remove Snap-in window.
> 4. Inside of the Add Standalone Snap-in window, select **Certificates** and click on **Add**.
> 5. Inside of Certificates snap-in, be sure to check **Computer account**, then leave every settings as default and complete.\
> ![Checking the certificates](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/xp/mmc_certs.png)
> 6. Once the Snap-In is added, go to the tree, expand Certificates (Local Computer), then Trusted Root Certification Authorities.
> 7. Click on the Certificates element in the tree, under Trusted Root Certification Authorities.
> 8. Scroll down until you see the certificate **"update.microsoft.com"** issued by **update.microsoft.com** (self-signed certificate).
> ## Do you see the certificate ? If yes, jump to solution 2, if no, please follow again the specific steps for your system.

## Solution 2: Downgrading the Windows Update version.
**IMPORTANT: Please only use the links present in this troubleshooting page as they are download links for specific versions of the agent. All these links point to a Microsoft official website, you can check them by yourself.**
> ### Instructions for Windows Vista and later.
> 1. Download the agent version for your machine.
> > [[Windows Update Agent V3.0 - Windows Vista]](http://download.windowsupdate.com/windowsupdate/redist/standalone/7.6.7600.320/windowsupdateagent-7.6-x86.exe)\
> > [[Windows Update Agent V3.0 (X64) - Windows Vista]](http://download.windowsupdate.com/windowsupdate/redist/standalone/7.6.7600.320/windowsupdateagent-7.6-x64.exe)\
> > [[Windows Update Agent V3.0 (IA64) - Windows Vista]](http://download.windowsupdate.com/windowsupdate/redist/standalone/7.6.7600.320/windowsupdateagent-7.6-ia64.exe)
> 2. Run it with the /uninstall command.\
> ![Uninstalling the Windows Update Agent](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/troubleshooting/0x800B0001/vista_wuuninstall.png)\
> ![Windows Update Agent uninstalled](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/troubleshooting/0x800B0001/vista_uninstalled.png)
> 3. Once it is done uninstalling, when you will exit it will probably ask you to restart. If it does, it means that you have most likely fixed the issue.\
> ![Windows Update asking for a restart](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/troubleshooting/0x800B0001/vista_restart.png)
> ## After the restart, if you search for updates, it should tell that it will update the agent. If it does, you have fixed the issue, if it does not, please submit an issue [here](https://github.com/ExplodingBottle/JMagicProxy/issues).

> ### Instructions for Windows XP and earlier.
> 1. Download the agent version for your machine.
> > [[Windows Update Agent V3.0 - Windows XP]](http://download.windowsupdate.com/windowsupdate/redist/standalone/7.4.7600.226/windowsupdateagent30-x86.exe)\
> > [[Windows Update Agent V3.0 (X64) - Windows XP]](http://download.windowsupdate.com/windowsupdate/redist/standalone/7.4.7600.226/windowsupdateagent30-x64.exe)\
> > [[Windows Update Agent V3.0 (IA64) - Windows XP]](http://download.windowsupdate.com/windowsupdate/redist/standalone/7.4.7600.226/windowsupdateagent30-ia64.exe)
> 2. Run it with the /wuforce command.\
> ![Forcibly downgrading the Windows Update Agent](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/troubleshooting/0x800B0001/xp_wuforce.png)\
> ![Windows Update Agent downgraded](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/troubleshooting/0x800B0001/wuforce_done.png)
> ## Check if you can search for updates. If you can, you have fixed the issue, else please submit an issue [here](https://github.com/ExplodingBottle/JMagicProxy/issues).