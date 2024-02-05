# Frequently Asked Questions

### 1. Volume² does not work in programs that ran as Administrator.

You should run Volume² as Administrator. To do this open Settings - System tab and check **Run as Administrator** and **Run program at Windows startup** change to **As Task**. Restart program.

### 2. How does Volume² adjust the brightness?

Volume² can adjust the brightness. To enable this option you should add hotkeys Brightness+/-/*. Brightness is changed programmatically if it is not possible to use standard Windows API.

### 3. Autorun does not work on Windows 10.

If Volume² runs as Administrator, Windows 10 does not load it. To fix this, you should change Config.ini with the following data(works in [version 1.1.6.411](https://irzyxa.blogspot.com/p/downloads.html) and higher). After that run program and restart system:
> [Main]\
> AutoRun=0\
> ScheduleAutoRun=1

### 4. Where is Config.ini located?

Open program Settings - System tab - Open profile folder.\
Usually, it is: C:\Users\%USER%\AppData\Roaming\Volume2

### 5. Stops working after awhile.

Open program Settings - System tab - enable option Restart the hooks every 500 ms.

### 6. Fn keys

Fn keys can not be assigned as hotkeys, because they do not generate codes that can be hooked.

### 7. Incompatibility

Some programs incompatible with Volume²:
> Logitech SetPoint: Smooth scrolling must be disabled.\
> A4 OscarX7 does not work correctly.
> StrokePlus sometimes works only one of programs.

### 8. Hide Windows default volume OSD
Volume² can help you hide [system volume OSD](https://github.com/irzyxa/Volume2/raw/master/Pictures/Windows_Default_Volume_OSD.png).\
You should configure Hotkeys as showed below:
![](https://github.com/irzyxa/Volume2/raw/master/Pictures/Volume2_Hide_Windows_Volume_OSD.png)

### 9. Silent installation
For silent installation please use an installer from [this page](https://irzyxa.blogspot.com/p/downloads.html) with key **/silent**. Also this key supports the following parameters:
> AutoRun_off - disables autorun option\
> RunProgramSettings_off - disables run program settings after installation\
> RunProgram_off - disables run program after installation

### 10. Startup "as program" vs run "as task". What is the difference?
When you use autorun as program in this case will be used system registry and you can see program in Task Manager, Startup tab (does not work for run as administrator). If you want to use run as administrator and run program on Windows startup you must use Startup as task, in this case Task Scheduler will be used and task will be created for autorun with highest privileges. As task also can be used for common user but in this case task will be created without highest privileges and this equals to startup as program.
So for usual work it is enough to use Startup as program.
For "Run as administrator" there is only one option for using autorun - Startup as task.

### 11. How to make the volume icon and device icon displayed together?
![image](https://user-images.githubusercontent.com/5119360/161046963-f40b934c-1dcb-47b2-b176-c460abf8572b.png)
![VolumeAndDeviceIconsTogether](https://user-images.githubusercontent.com/5119360/161047017-d9742102-4e6d-45d8-8ef6-bb2290451ce9.gif)

### 12. Settings window opens up every time program starts
Sometimes program can be added to autorun twice. To remove it please open Task Manager - Startup and disable one of items Volume2.

![image](https://github.com/irzyxa/Volume2/assets/5119360/c906baee-8110-45f9-b44e-02ada2585b87)

### 13. There is a way to go back to having single-click work in the "Audio device manager" window.

![image](https://github.com/irzyxa/Volume2/assets/5119360/75ba0b3b-1f66-4db0-aedd-da1eb393f74c)

