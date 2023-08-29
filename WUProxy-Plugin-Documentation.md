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

**Configuration instructions for different operating systems:**

[Configuration for Windows 2000](/ExplodingBottle/JMagicProxy/wiki/WUProxy-Windows-2000)\
[Configuration for Windows XP](/ExplodingBottle/JMagicProxy/wiki/WUProxy-Windows-XP)\
[Configuration for Windows Vista](/ExplodingBottle/JMagicProxy/wiki/WUProxy-Windows-Vista)

You can also configure your operating system to work with Microsoft Update:\
[Configuration for Microsoft Update](/ExplodingBottle/JMagicProxy/wiki/WUProxy-Microsoft-Update)
