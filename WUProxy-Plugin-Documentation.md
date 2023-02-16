### _WUProxy is the plugin which allows Windows XP and Windows 2000 to connect to the new Windows Update endpoint without having troubles with SHA-256._

***

**Important note: The WUPlugin is contained in every release but is enabled only in the WU release. It will be harder to configure it under a normal release, so if you plan to use the WUPlugin, please use the WU Release instead of the Default Release**

To determine if you are using the Default release or the WU release, here are images for the comparison.\
Default-Release:\
![Default Release](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/def_release_arch.png)\
WU-Release:\
![Default Release](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/wu_release_arch.png)

***

**Configuration keys:**\
In the configuration, one key is used by this plugin.
- **proxy.plugin.wuproxy.redirectjs**: Determine where to find the redirect.js file. This file will replace the one contained in the Windows Update website in order to prevent loop redirection.

***

**Setup instructions:**\
_These instructions only applies under the WU-Release. If you chose the Default-Release you have to do configure it correctly first._

**Common instructions:**\
_Because Windows 2000 and Windows XP uses old algorithms, you have to allow Java to use them as they were disabled for security reasons._
1. Navigate to the folder where your Java runtime is installed (Something like **C:\Program Files\Java\jre1.8.0_xxx**)
2. Once you found this folder, navigate to **lib** and then **security**.
3. Do a backup of the file **java.security** (You can call it something like **java.security.bak**)
4. Open **java.security** with a text editor _**in administrator mode**_
5. Go find the line `jdk.tls.disabledAlgorithms=...........`
6. Replace it so it is exactly only `jdk.tls.disabledAlgorithms=`

At the end, it should look like that:\
![End of the configuration of java.security](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/jdk_tls_disabledAlgorithms.png)

**Under Windows 2000:**
1. Ensure that the Service Pack 3 is installed. If it is not, you can download it here:\
[[French SP3]](https://download.microsoft.com/download/win2000platform/sp/sp3/nt5/fr/w2ksp3.exe)\
[[English SP3]](https://download.microsoft.com/download/win2000platform/sp/sp3/nt5/en-us/w2ksp3.exe)\
![Windows 2000 SP3 Installation](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/w2k_sp3.png)
2. Ensure that the Windows Update Client V3.0 is installed. If it is not, you can download it here:\
[[Windows Update Agent V3.0]](http://go.microsoft.com/fwlink/?linkid=91237)\
![Windows Update Agent V3.0 Installation](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/w2k_wua30.png)
3. You must extract the Microsoft Root Certificate Authority. To do this, go download muv3wuredir.cab, which is available here:\
[[muv3wuredir.cab]](https://fe2.update.microsoft.com/v8/windowsupdate/redir/muv3wuredir.cab)
4. Right click on it, and go to _Properties_.
5. Go to the _Digital signatures_ tab.
6. Select the Microsoft Update SHA-1 Certificate and press _Details_.
7. It will now display details about the digital signature, press _View certificate_.
8. Go to the _Certification path_ tab, select _Microsoft Root Certificate Authority_ and press _View certificate_.
9. Go to the _Details_ tab and press _Copy into file..._
10. From here you can save it where you want, the best is to save it in a Network Share so Windows 2000 can access it. (I named it msrca.cer)\
Here is the summary of the certificate extraction steps:\
![Certificate Extraction Steps](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/muv3_certexport.png)
11. You must gather the extracted certificate and the one coming from the proxy (you can find it in the folder **iexpress_installer**, itself located in the folder **certs** which is at the root of the proxy)
12. Once you have both of them, you need to put them onto the Windows 2000 machine.
13. You need to run MMC.
14. Inside of MMC, do Console and Add/Remove Snap-In
15. Inside of the window, press Add, choose Certificates and then Add again.
16. Check Computer account and then leave all the setting as default.\
![Adding Certificates Snap-In in MMC Console](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/mmc_certs_computer.png)
17. Once the Snap-In is opened, go to the tree, expand **Certificates (local computer)**, then Trusted Root Certification Authorities.
18. You can right click on it, and press Import, choose one of the certificates.
![Importing certificate, first page](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/inked_import_proxycert.jpg)
19. Press next, and be sure to leave unchecked **Automatically select certificate store.**\
![Importing certificate into the Trusted Root Certification Authorities](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/truststore.png)
20. Once it is done, ensure that your certificate appear.\
![Certificate appearing](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/cert_import_success.png)
21. Repeat the steps from 18 until 20 for the other certificate.
22. You now need to setup proxy settings. Go to the Control Panel and select Internet Settings.
23. Choose tab Connections and then LAN settings.
24. Check Use a proxy server.
25. Go to the Advanced proxy settings, and fill the blanks for HTTP and HTTPS (the port used by the Proxy, if unchanged, is 8087, for the IP, use the IP which hosts the proxy)\
![Configuring proxy](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/proxy_setup.png)
26. Don't forget to apply your changes.
27. Open regedit.
28. Navigate to HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings\Connections and open the binary value called DefaultConnectionSettings. Copy its content.\
![Copying content of the local account settings](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/copy_proxy_settings.png)
29. Now navigate to HKLM\Software\Microsoft\Windows\CurrentVersion\Internet Settings
30. If not existing, you will have to create the Connections key.
31. Now create the binary value WinHttpSettings, and paste the content copied earlier.\
![Copying content to the system settings](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/proxy_settings_copied.png)
32. Once this is done, you need to restart Windows 2000.
33. You can finally launch the proxy by using the starttool.bat file.\
![starttool.bat](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/proxy_start.png)
34. After the proxy is launched, you should have something like that:\
![starttool.bat](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/proxy_started.png)
35. You can finally launch Windows Update in Windows 2000. It should work like a charm !

***

_Some screenshots of Windows Update under Windows 2000_

Windows Update is welcoming you, asking you to install the updates !\
![Windows Update Welcome](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/wu_welcome.png)\
Windows Update is saying that you must install mandatory updates before updating Windows...\
![Windows Update Mandatory Updates](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/wu_lastupd.png)\
Windows Update is saying that updates were detected in background ! This is incredible in 2023 !\
![Windows Update Tray Icon](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/wu_upd_avail.png)\
Windows Update lets you choose the different updates from the website.\
![Windows Update Website](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/wu_web_upd_fnd.png)\
Windows Update is downloading all the requested updates.\
![Windows Update Downloading](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/wu_dl_updates.png)\