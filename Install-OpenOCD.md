# Linux

<br>

1 . Make or Select directory (you want)
-
~~~c
$ mkdir YOUR_DIRECTORY
$ cd YOUR_DIRECTORY
~~~
<br>

2 . Download OpenOcd from [GitHub Release](https://github.com/gnuarmeclipse/openocd/releases)
-
~~~c
$ wget https://github.com/gnuarmeclipse/openocd/releases/download/gae-0.10.0-20170124/gnuarmeclipse-openocd-debian64-0.10.0-201701241841.tgz
~~~
<br>

3 . Extract OpenOCD Archive File
-
~~~c
$ sudo tar xvf gnuarmeclipse-openocd-debian64-0.10.0-201510281129-dev.tgz
~~~ 
<br>

4 . Check OpenOCD
-
~~~c
$ openocd/YOUR_VERSION/bin/openocd --version

ex) openocd/0.10.0-201701241841/bin/openocd --version
~~~
<br>

5 . UDEV Setting
-
~~~c
$ sudo cp openocd/YOUR_VERSION/contrib/YOUR_RULES_FILE /etc/udev/rules.d

ex) sudo cp openocd/0.10.0-201701241841/contrib/60-openocd.rules /etc/udev/rules.d/
~~~
[more detail](http://gnuarmeclipse.github.io/openocd/install/)

<br>

6 . Add ST-LINK Rule
-
 - Download ST-LINK v2 Rules File
 - Add it to /etc/udev/rules.d
~~~c
$ sudo tar -xf (ST-LINK v2 Rules Achive FIle) -C /etc/udev/rules.d

ex) sudo tar -xf stlink_udev_rule.tar.tar.bz2 -C /etc/udev/rules.d
~~~
[more detail](http://embedded-things.blogspot.kr/2016/06/st-linkv2-1-driver-on-linux.html)


<br>

7 . Eclipse Setting
-
 - Install OpenOCD Debugging plug-ins
 Refer to [This LInk](http://gnuarmeclipse.github.io/openocd/install/)
 - Setting OpenOCD Path & Excute
 Refer to [This Link](http://gnuarmeclipse.github.io/debug/openocd/)

<br></br>

etc . More Detail
-
[http://gnuarmeclipse.github.io/openocd/](http://gnuarmeclipse.github.io/openocd/)
