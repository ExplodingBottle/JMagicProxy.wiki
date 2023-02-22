**Configuring Microsoft Update to work under Windows XP**

***

_WARNING: This manipulation doesn't work under Windows 2000 !_\
This page explains how to enable Microsoft Update.

1. Go find the tool _mu_optin.vbs_ at the root of your proxy (tool only available in the WU-Release). Place it on the target machine.
2. On the target machine, ensure that automatic updates are enabled else you won't be able to use wuauclt.\
![Automatic Updates Settings](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/mu/winupd_options.png)
3. With a command prompt, run the command _cscript_ followed by the path of the utility. (I placed it at the root: `cscript C:\mu_optin.vbs`)
![Running cscript](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/mu/cscript.png)
4. Now, you must run the command `wuauclt /detectnow` and wait a bit. You can check the logs to wait until the installation is done.
![Running wuauclt](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/mu/detectnow.png)
5. At this point, Microsoft Update is ready to be used. You can access it through https://fe2.update.microsoft.com/microsoftupdate/v6/ \
The Microsoft Update components should also be installed. You can disable again Automatic Updates if you want to.

***

Image of Microsoft Update through the client UI:\
![MU through UI](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/mu/mu_ui.png)\
Image of Microsoft Update through the website:\
![MU through the website](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/mu/mu_web.png)