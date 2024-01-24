The TIDAL Android app contains an oversight that has not been patched for many versions: that is (at least, up until version `package:com.aspiro.tidal versionCode:1144` at the time of writing), the [`okhttp` library](https://square.github.io/okhttp/), which is a common library used in Android applications, writes to a `cache` directory. This is normal and expected behavior to later debug applications communicating with HTTP requests, however in TIDAL's implementation, they leave the key to the kingdom in this directory.

Using `bash` and [`adb`](https://developer.android.com/tools/adb), extracting this key that is used with `tidal-wave` or any other program, is as simple as:
```bash
adb shell 'grep -r "Authorization: Bearer" /sdcard/Android/data/com.aspiro.tidal' | head -n 1 | grep -oP "Bearer \K(.*?)$"
```