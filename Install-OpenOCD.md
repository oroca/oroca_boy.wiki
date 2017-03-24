## Linux

<br>

1 . Make or Select directory (you want)
-
~~~c
$ mkdir YOUR_DIRECTORY
$ cd YOUR_DIRECTORY
~~~
<br>

2 . Download OpenOCD from [GitHub Release](https://github.com/gnuarmeclipse/openocd/releases)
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


***
<br>

## Windows

[OpenOCD v0.10.0 Downlaod](https://github.com/gnuarmeclipse/openocd/releases/tag/gae-0.10.0-20170124)

실행파일(.exe)로 설치하든, 압축해제 하든 상관 없습니다.
저는 압축해제를 하겠습니다.

압축을 해제해서 자신이 원하는 위치에 옮겨 둡니다.
tools 라는 폴더를 만들어서 보관해도 됩니다.
저의 경우는 그냥 Eclipse 안에 넣어두었습니다.

![Install OpenOCD](https://github.com/oroca/oroca_boy/blob/master/images-wiki/Install_OpenOCD.png?raw=true)

그럼 버전을 확인하기 위해서 CMD 창에 아래와 같이 입력합니다.
~~~c
> cd OpenOCD설치경로\bin
> openocd --version
~~~

![Confirm OpenOCD version](https://github.com/oroca/oroca_boy/blob/master/images-wiki/Confirm_OpenOCD_version.png?raw=true)

그리고, Eclipse에서 사용하기 위해 다음과 같은 설정을 진행합니다.
상단 메뉴의 **[Windows] - [Preferences]** 클릭.
나오는 팝업창에서 아래와 같이 설정해줍니다.

 - 왼쪽메뉴의 **[Run/Debug] - [OpenOCD]** 클릭 
 - Folder : OpenOCD설치경로\bin
 
![Setting OpenOCD in Eclipse](https://github.com/oroca/oroca_boy/blob/master/images-wiki/Setting_OpenOCD_in_Eclipse.png?raw=true)

 - [more detail](http://gnuarmeclipse.github.io/openocd/install/)


