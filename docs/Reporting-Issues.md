# Reporting issues

Report issues in the [Galaxy A13 4G community](https://t.me/SamsungGalaxyA135), or open an issue on [GitHub](https://github.com/Akiro9982/android_device_samsung_a13/issues). Write the build date, what happened and how to reproduce it, and attach logs.

Enable USB debugging in Developer options, reproduce the issue, then run:
```
adb logcat -b all -v threadtime -d > logcat.txt
adb bugreport bugreport.zip
```
