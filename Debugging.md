## Windows RT device debugging

### Setup

Get the `Remote Tools for Visual Studio` for your Visual Studio version from [Microsoft Visual Studio Downloads](http://go.microsoft.com/fwlink/?linkid=219549) page. There is no additional Visual Studio installation required. 

Now you can use `Remote Debugger` to start debugging session. Run this on your device. Turn off authentication in debugger settings and check `Allow any use to debug` if your device and development machine are not running on the same domain.

In Visual Studios' Debug toolbox select `Remote Machine` in debug device selection dropdown. Start debugging. When prompted to select device, locate your device in your local subnet or configure manual connection. Your device should accept connection and start debugging right away.

_[Source article](http://timheuer.com/blog/archive/2012/10/26/remote-debugging-windows-store-apps-on-surface-arm-devices.aspx) 10.01.2015._