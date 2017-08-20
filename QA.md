- **Get Tasks List?** "unbind" Activity? Manage Tasks?: Please ref [here](https://github.com/lingochamp/FileDownloader/issues/103#issuecomment-209173124)
- **Set frequence of the `FileDownloadListener#progress` callback**: Please ref [here](https://github.com/lingochamp/FileDownloader/issues/336#issuecomment-250646374)、[中文-1](https://github.com/lingochamp/FileDownloader/issues/246#issuecomment-237133750)、[中文-2](https://github.com/lingochamp/FileDownloader/issues/246#issuecomment-237135248)、[中文-3](https://github.com/lingochamp/FileDownloader/issues/246#issuecomment-237138109)
- **Start downloading automatically when network reconnected** from disconnected state: Please ref [here](https://github.com/lingochamp/FileDownloader/issues/396#issuecomment-260530992)
- How to import FileDownloader to the **eclipse**?: Please ref [here](https://github.com/lingochamp/FileDownloader/blob/develop/art/filedownloader-eclipse.jpg)
- **Dynamic Url for the same task?** : please follow this issue: [#224](https://github.com/lingochamp/FileDownloader/issues/246)
- **getSoFar and getTotal not work correctly?**: Please ref [here](https://github.com/lingochamp/FileDownloader/issues/579#issuecomment-303930347)
- **Long delay before download starts?**: Please ref [here](https://github.com/lingochamp/FileDownloader/issues/557#issuecomment-307994798)

---

#### 1.假如 下载进程在下载过程中被异常kill了，程序会默认自动恢复进程吗，还是需要手动写某些代码才能开启

会自动重启的。更多的可以参看: [这里](https://github.com/lingochamp/FileDownloader/issues/347#issuecomment-252404000)，还有[这里](https://github.com/lingochamp/FileDownloader/blob/master/README-zh.md#iii-低内存情况)

#### 2.在启动下载的时候，怎么判断下载服务已经启动，我想加个优化，假如下载服务未启动，则先启动下载服务再下载

在启动下载的时候，如果下载服务没有启动。默认会进入等待队列，然后自动启动服务，服务启动后，会自动开始任务。

- 获取服务连接状态可以是: `FileDownloader#isServiceConnected`
- 进行一些与服务连接有关的调用，可以通过以下方法辅助: `FileDownloader#insureServiceBind`、`FileDownloader#insureServiceBindAsync`、`FileDownloader#bindService(Runnable)`.

#### 3. 不执行下载就无法获取sofar和total？(获取到的值都为0?)

参考[这里](https://github.com/lingochamp/FileDownloader/issues/572#issuecomment-303915958)

#### 4. 不支持https?

支持的，具体可以参看[这里](https://github.com/lingochamp/FileDownloader/issues/437#issuecomment-270825192)