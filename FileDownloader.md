> Automatically resume breakpoint by last downloaded file if possible default.

> FileDownloader will stop task but retain download status in DB by invoking `Filedownloader#pause`

> Maybe in the [code](https://github.com/lingochamp/FileDownloader/blob/master/library/src/main/java/com/liulishuo/filedownloader/FileDownloader.java) format would be more readable.

| function | description
| --- | ---
| init(Context) |  Just cache `Context` in Main-Process and FileDownloader-Process.
| init(Context, OkHttpClientCustomMaker) |  Cache `Context` in Main-Process and FileDownloader-Process, and init the OkHttpClient in FileDownloader-Process when FileDownloader-Process is launching.
| init(Context, OkHttpClientCustomMaker, maxNetworkThreadCount:int) |  Cache `Context` in Main-Process and FileDownloader-Process, and init the OkHttpClient and init the network thread pool with provided maxNetworkThreadCount in FileDownloader-Process when FileDownloader-Process is launching.
| create(url:String) | Create a download task
| start(listener:FileDownloadListener, isSerial:boolean) | Start the download queue by the same listener(maybe do not need callback each task's `FileDownloadListener#progress` in this case, then set `setCallbackProgressTimes(0)` is effective optimization)
| pause(listener:FileDownloadListener) | Pause the download queue by the same listener
| pauseAll(void) | Pause all task
| pause(downloadId) | Pause the download task by the downloadId
| clear(downloadId, targetFilePath) | clear the data with the task id in the filedownloader database
| getSoFar(downloadId) | Get downloaded so far bytes by the downloadId
| getTotal(downloadId) | Get file total bytes by the downloadId
| bindService(void) | Bind & start `:filedownloader` process manually(Do not need, will bind & start automatically by Download Engine if real need)
| unBindService(void) | Unbind & stop `:filedownloader` process manually
| unBindServiceIfIdle(void) | If there is no active task in the `:filedownloader` progress currently , then unbind & stop `:filedownloader` process
| isServiceConnected(void) | Whether started and connected to the `:filedownloader` progress(ps: Please refer to [Tasks Manager demo](https://github.com/lingochamp/FileDownloader/blob/master/demo/src/main/java/com/liulishuo/filedownloader/demo/TasksManagerDemoActivity.java))
| getStatusIgnoreCompleted(downloadId) | Get the downloading status without cover the completed status(If completed you will receive `INVALID`)
| getStatus(id:int, path:String) | Get the downloading status
| getStatus(url:String, path:String) | Get the downloading status
| setGlobalPost2UIInterval(intervalMillisecond:int) | For Avoid Missing Screen Frames. Each intervalMillisecond post 1 message to ui thread at most. if the value is less than 0, each callback will always post a message to ui thread immediately, may will cause missing screen frames and produce great pressure on the ui thread Looper. Default: 10ms
| setGlobalHandleSubPackageSize(packageSize:int) | For Avoid Missing Screen Frames. {packageSize}: The number of FileDownloadListener's callback contained in each message. value completely dependent on the intervalMillisecond of setGlobalPost2UIInterval, describe will handle up to {packageSize} callbacks on the each message posted to ui thread. Default: 5
| enableAvoidDropFrame(void) | Avoid missing screen frames, but this leads to all callbacks of FileDownloadListener do not be invoked at once when it has already achieved.
| disableAvoidDropFrame(void) | Disable avoid missing screen frames, let all callbacks of FileDownloadListener be invoked at once when it achieve.
| isEnabledAvoidDropFrame(void) | Has already enabled Avoid Missing Screen Frames. Default: true
| startForeground(id:int, notification:Notification) | Configure FileDownloadService to Foreground mode，for ensure the FileDownloadService would keep alive when user removed the App from the recent apps
| stopForeground(removeNotification:boolean) | Cancel Foreground mode in FileDownloadService
| setTaskCompleted(url:String, path:String, totalBytes:long) | Used to telling the FileDownloader Engine that the task with the url and the path has already completed downloading by other ways(not by the FileDownloader Engine).
| setTaskCompleted(taskAtomList:List<FileDownloadTaskAtom>) | Used to telling the FileDownloader Engine that a bulk of tasks have already downloaded by other ways(not by the FileDownloader Engine).
| setMaxNetworkThreadCount(count:int) | Set the max network thread count, what is the number of simultaneous downloads in FileDownloader.