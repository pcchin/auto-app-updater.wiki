## `public class APKDownloader`
The wrapper class that pass along the required arguments to the APKDownloadWorker.

### `public APKDownloader(Context context, String contentProvider)`
Creates a request to download the request path.
The default download path is set to be UpdaterFunctions.getInternalDownloadDir + "/.download.apk". It is assumed that no special headers is required to get the file.

 * **Parameters:**
   * `context` — The context needed to start the installer.
   * `contentProvider` — The content provider needed to open the APK file.

### `public void start()`
Starts the APKDownloadWorker that is used to download and install the APK.

### `@NonNull private Data getInputData()`
Gets the input data that will be passed on to the download worker.

### `public void onSuccess()`
Function that is called if the worker is able to run successfully.
Override this function if you wish to handle it manually.

### `public void onFailure(@NonNull Exception e)`
Function that is called if the worker is unable to run successfully.
Override this function if you wish to handle it manually.

 * **Parameters:** `e` — The exception that causes the failure to occur.

### `public void setNotifTitle(String notifTitle)`
Sets the title of the notification that will be displayed when the worker is running, defaults to the app name.

 * **Parameters:** `notifTitle` — The title of the notification.

### `public void setNotifMsg(String notifMsg)`
Sets the message of the notification that will be displayed when the worker is running, defaults to the message.

 * **Parameters:** `notifMsg` — The message of the notification.

### `public void setNotifIcon(int notifIcon)`
Sets the notification icon that will be shown when the worker is running.
If this function is not called, a placeholder icon would be shown in the notification.

 * **Parameters:** `notifIcon` — The icon that would be shown in the notification.

### `@RequiresApi(Build.VERSION_CODES.O) public void setNotifChannel(String notifChannel)`
Sets the notification channel that is used to display the notification for the worker, defaults to 'Update App'.

 * **Parameters:** `notifChannel` — The notification channel that will be used by the worker to display the notification.

### `public void setDownloadUrl(String downloadUrl)`
Sets the URL for the APK file that will be downloaded.
 * **Parameters:** `downloadUrl` — The URL that will be used to download the APK file.

### `public void setDownloadParams(Map<String, String> downloadParams)`
Sets the headers used in the download request.
 * **Parameters:** `downloadParams` — The headers used in the download request.

### `public void setMaxRetryCount(int maxRetryCount)`
Sets the maximum amount of times the downloader will retry before failing.
 * **Parameters:** `maxRetryCount` — The maximum retry attempts that will be tried by the downloader.