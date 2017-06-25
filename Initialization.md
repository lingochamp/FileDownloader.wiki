#### I. Install

FileDownloader is installed by adding the following dependency to your build.gradle file:

```groovy
dependencies {
    compile 'com.liulishuo.filedownloader:library:1.5.7'
}
```

#### II. Initialization

If you want to register your own customize components for FileDownloader please invoking `FileDownloader.setupOnApplicationOnCreate(application):InitCustomMaker` on the `Application#onCreate`, otherwise you just need invoke `FileDownloader.setup(Context)` anytime before using FileDownloader.

---

- [不用担心`setup`方法并不会做多余的事，只会缓存相关变量](https://github.com/lingochamp/FileDownloader/issues/482#issuecomment-280831901): DO NOT worry about the work on `setupOnApplicationOnCreate` or `setup` because we just use this method to hold `ApplicationContext` and `InitCustomMaker`