For light enough, the default connection component isn't supported handle such status code automatically, ref [here](https://github.com/lingochamp/FileDownloader/issues/415#issuecomment-268950004).

But FileDownloader support [CUSTOMIZE COMPONENTS](https://github.com/lingochamp/FileDownloader/wiki/Customizable-Component)，which means you can implement you own connection-component what support handling the 307、302 status, then register it.

## The simplest way

import the component [filedownloader-okhttp3-connection](https://github.com/Jacksgong/filedownloader-okhttp3-connection) to support 302、307、etc Redirect cases

---

- [中文](https://github.com/lingochamp/FileDownloader/issues/582#issuecomment-306368413)