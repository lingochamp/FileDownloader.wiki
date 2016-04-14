> If occur a exception, you will get it in `FileDownloadListener#error(BaseDownloadTask, Throwable)`

| Exception | reason
| --- | ---
| `FileDownloadHttpException`| Throw this exception, when the HTTP status code is not 200(HTTP_OK),  and not 206(HTTP_PARTIAL) either. You can find the request-header, the response-header and response-code in this exception.
| `FileDownloadGiveUpRetryException` | Throw this exception, when can't know the size of the download file, and its Transfer-Encoding is not Chunked either; And With this exception, will ignore all retry-chances(`BaseDownloadTask#setAutoRetryTimes`). You can ignore such exception by add `http.lenient=true` to the `filedownloader.properties`, and will download directly as a Chunked-Resource.
| `FileDownloadOutOfSpaceException` | Throw this exception, when the file will be downloaded is too large to store.
| Others | some program Exceptions.