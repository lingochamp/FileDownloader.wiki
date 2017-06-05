#### I. Install

FileDownloader is installed by adding the following dependency to your build.gradle file:

```groovy
dependencies {
    compile 'com.liulishuo.filedownloader:library:1.5.1'
}
```

#### II. Initialization

To begin using FileDownloader, have your`Application#onCreate` invoke the `FileDownloader.init(this)` such as:

> If your want to customize `OkHttpClient` for downloading files, @see [DemoApplication](https://github.com/lingochamp/FileDownloader/blob/master/demo/src/main/java/com/liulishuo/filedownloader/demo/DemoApplication.java)

```java
public XXApplication extends Application{

    ...
    @Override
    public void onCreate() {
        super.onCreate();
        /**
         * Just for cache Application's Context, and ':filedownloader' progress will NOT be launched
         * by below code, so please do not worry about performance.
         */
        FileDownloader.init(getApplicationContext());
    }

    ...
}
```

---

- [不用担心`init`方法并不会做多余的事，只会缓存相关变量](https://github.com/lingochamp/FileDownloader/issues/482#issuecomment-280831901): DO NOT worry about the work on `init` because we just use this method to hold `ApplicationContext` and `InitCustomMaker`