**Configuring Windows Vista for the use of WUProxy**

***

_Note: You don't need to install the latest Windows Update agent, it will automatically be installed._

1. Gather the certificate of the proxy which can be found in the folder **iexpress_installer**, itself located in the folder **certs** which is at the root of the proxy. **NOTE: You can jump to step 10 if you plan instead to use wupdcerts_installer.exe.**
2. You need to run MMC.
3. Inside of MMC, do Console and Add/Remove Snap-In
4. Select Certificates and press Add.
5. Check Computer account and then leave all the setting as default.\
![Adding Certificates Snap-In in MMC Console](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/mmc_certif.png)
6. Once the Snap-In is opened, go to the tree, expand **Certificates (local computer)**, then Trusted Root Certification Authorities.
7. You can right click on it, and press Import, choose one of the certificates.
![Importing certificate, first page](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/mmc_cimport.png)
8. Press next, and be sure to leave unchecked **Automatically select certificate store.**\
![Importing certificate into the Trusted Root Certification Authorities](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/mmc_cimport2.png)
9. Once it is done, ensure that your certificate appear.\
![Certificate appearing](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/mmc_cimported.png)
10. You now need to setup proxy settings. Open Internet Explorer, go to Tools and Internet Options.
11. Choose tab Connections and then LAN settings.
12. Check Use a proxy server.
13. Go to the Advanced proxy settings, and fill the blanks for HTTP and HTTPS (the port used by the Proxy, if unchanged, is 8087, for the IP, use the IP which hosts the proxy)\
![Configuring proxy](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/proxy_ie.png)
14. Don't forget to apply your changes.
15. In an administrator command prompt, run the following (don't forget to change the IP):
`netsh winhttp set proxy proxy-server="http=192.168.0.65:8087;https=192.168.0.65:8087"`\
![Configuring proxy (netsh)](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/netsh_proxy.png)
16. Once this is done, you can restart your computer.

***

_Some screenshots of Windows Update under Windows Vista._
Windows Update is saying that you haven't searched for updates yet !\
![Windows Update need to search !](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/willsearch.png)\
Windows Update is searching for updates !\
![Windows Update is searching...](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/searching.png)\
Windows Update Agent is now up-to-date !\
![Windows Update Agent up-to-date](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/autoupdate_done.png)\
Windows Update has found a lot of updates !\
![Windows Update - Updates Found !](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/updfound.png)\
Windows Update is downloading updates...\
![Windows Update is downloading updates](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/vista/wudl.png)