### _WUProxy is the plugin which allows Windows XP and Windows 2000 to connect to the new Windows Update endpoint without having troubles with SHA-256._

***

**Important note: The WUPlugin is contained in every release but is enabled only in the WU release. It will be harder to configure it under a normal release, so if you plan to use the WUPlugin, please use the WU Release instead of the Default Release**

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
3. Go to Internet Options,