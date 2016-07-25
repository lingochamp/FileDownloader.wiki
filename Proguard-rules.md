For FileDownloader, no need any special rules, but because FileDownloader-lib uses okhttp, you need to add below `proguard-rules` to your project:

```
# filedownloader uses okhttp3-lib, so need add below proguard rules.
-dontwarn okhttp3.*
-dontwarn okio.**
```