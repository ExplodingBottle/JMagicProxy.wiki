# Windows Update error 0x80072F7D

This error may be caused because a HTTPS connection failed. It seems that this error doesn't occur on Windows Vista because it seems impossible to force the Windows Update agent to use SSL 2.0.

Please check the log of the proxy to see if it contains any **Unsupported SSL v2.0 ClientHello**. If it does, use the solution here, else there is something wrong somewhere else.\
![Proxy Log](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/troubleshooting/0x80072F7D/log_err.png)

## Solution: Disabling SSL 2.0 in Internet Explorer.
> 1. Run **Internet Explorer**.
> 2. Go to **Tools** and click on **Internet Options**.
> 3. Navigate to the **Advanced**
> 4. Ensure that SSL 2.0 is unchecked and that at least SSL 3.0 or TLS 1.0 is checked.\
> ![Unchecking SSL 2.0](https://raw.githubusercontent.com/ExplodingBottle/JMagicProxy/master/wiki_images/troubleshooting/0x80072F7D/sslv2_uncheck.png)
> ## After applying and restarting your computer is it fixed ? If yes, the problem is fixed, if no, please submit an issue [here](https://github.com/ExplodingBottle/JMagicProxy/issues).