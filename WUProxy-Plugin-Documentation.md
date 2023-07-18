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

**Note: The proxy itself must be installed in your host, not in the machine which needs to have a working Windows Update ! The machine on which JMagicProxy is set up must have a decent HTTPS support to access Windows Update servers.**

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

***

**Configuration instructions for different operating systems:**

[Configuration for Windows 2000](/ExplodingBottle/JMagicProxy/wiki/WUProxy-Windows-2000)\
[Configuration for Windows XP](/ExplodingBottle/JMagicProxy/wiki/WUProxy-Windows-XP)

You can also configure your operating system to work with Microsoft Update:\
[Configuration for Microsoft Update](/ExplodingBottle/JMagicProxy/wiki/WUProxy-Microsoft-Update)
