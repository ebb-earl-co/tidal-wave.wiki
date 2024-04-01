The TIDAL Android app contains an oversight that has not been patched for many versions: that is (at least, up until version `package:com.aspiro.tidal versionCode:1144` at the time of writing), the [`okhttp` library](https://square.github.io/okhttp/), which is a common library used in Android applications, writes to a `cache` directory. This is normal and expected behavior to later debug applications communicating with HTTP requests, however in TIDAL's implementation, they leave the key to the kingdom in this directory.

Using `bash` and [`adb`](https://developer.android.com/tools/adb), extracting this key that is used with `tidal-wave` or any other program, is as simple as:
```bash
adb shell 'grep -r "Authorization: Bearer" /sdcard/Android/data/com.aspiro.tidal' | head -n 1 | grep -oP "Bearer \K(.*?)$"
```

The below is a one-stop-shop Bash script for:
1. Finding the `adb` executable
2. Finding the device ID (with `adb`) of the connected Android device
3. Getting the new value for the string after "Bearer "
4. Base64-decode the existing `android-tidal.token` file
5. Use `jq` to replace the new bearer authorization string with the previous one
6. Base64-encode the new JSON value
7. Write the value from 6. to /tmp/android-tidal.token
8. Move /tmp/android-tidal.token back to ./android-tidal.token

```bash
#!/bin/bash
ADB=$(command -v adb)
ADB_DEVICE_ID=$(${ADB} devices 2>&1 | tail -n +2 | tr -d "\r\n" | cut -d$'\t' -f 1)
NEW_BEARER=$(
	${ADB} -s "${ADB_DEVICE_ID}" shell grep -r 'Bearer ' /sdcard/Android/data/com.aspiro.tidal/cache/okhttp/ \
	| head -n 1 \
	| sed -nr 's/^.*(Bearer )()/\2/p'
)
NEW_JSON=$(
	base64 -d < android-tidal.token \
	| jq --arg new_bearer "${NEW_BEARER}" '.access_token |= $new_bearer' \
	| jq -r '.session_id |= ""'
)
base64 -w0 <<< ${NEW_JSON} > /tmp/android-tidal.token && \
	mv /tmp/android-tidal.token android-tidal.token
```