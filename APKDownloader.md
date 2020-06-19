## `public class APKDownloader`
The wrapper class that pass along the required arguments to the APKDownloadWorker.

## Example Usage
**AndroidManifest.xml**
```XML
<application>
    <provider
        android:name="androidx.core.content.FileProvider"
        android:authorities="com.pcchin.sampleapp.ContentProvider"
        android:exported="false"
        android:grantUriPermissions="true">
        <meta-data
            android:name="android.support.FILE_PROVIDER_PATHS"
            android:resource="@xml/provider_paths"/>
    </provider>
</application>
```

**app/res/xml/provider_paths.xml**
```XML
<!-- Insert your required paths here based on the path that the APK will be downloaded to,
     but by default the files-path option should be sufficient if the output file path is not set. -->
<paths>
    <files-path name="internal-files" path="."/>
    <cache-path name="cache-files" path="./cache" />
    <external-path name="external-files" path="/" />
    <external-cache-path name="external-cache" path="." />
    <external-media-path name="external-media" path="." />
</paths>
```

**YourClass.java**
```Java
// The content provider is set in AndroidManifest.xml
APKDownloader downloader = new APKDownloader(context, "com.pcchin.sampleapp.ContentProvider") {
    @Override
    public void onSuccess() {
        // Optional override, the APK will still be installed automatically no matter whether this function is called
        new Handler(Looper.getMainLooper()).post(
            () -> Toast.makeTest(context, "It works!", Toast.LENGTH_SHORT).show());
    }

    @Override
    public void onFailure(Exception e) {
        // Optional override, the downloader will print a log statement by default if this function is not called
        new Handler(Looper.getMainLooper()).post(
            () -> Toast.makeTest(context, "An error has occured.", Toast.LENGTH_SHORT).show());
    }
};
downloader.setDownloadUrl('https://example.com/example.apk'); // If you use this with AutoAppUpdater, this will be overridden
downloader.start(); // If you want to run it directly
// If you want to run it through the AutoAppUpdater
AutoAppUpdater updater =  new AutoAppUpdater.Builder(context, fragmentManager, "com.pcchin.sampleapp.ContentProvider")
    .setDownloader(downloader)
    .build();
```

## Constructors

### `public APKDownloader(Context context, String contentProvider)`
Creates a request to download the request path.
The default download path is set to be UpdaterFunctions.getInternalDownloadDir + "/.download.apk". It is assumed that no special headers is required to get the file.

 * **Parameters:**
   * `context` — The context needed to start the installer.
   * `contentProvider` — The content provider needed to open the APK file.

## Functions to be Overridden

### `public void onSuccess()`
Function that is called if the worker is able to run successfully.
Override this function if you wish to handle it manually.

### `public void onFailure(@NonNull Exception e)`
Function that is called if the worker is unable to run successfully.
Override this function if you wish to handle it manually.

 * **Parameters:** `e` — The exception that causes the failure to occur.

## Custom functions

### `public void start()`
Starts the APKDownloadWorker that is used to download and install the APK.

### `@NonNull private Data getInputData()`
Gets the input data that will be passed on to the download worker.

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

### `public void setDownloadPath(String downloadPath)`
Sets the download path for the APK.
 * **Parameters:** `downloadPath` — The download path of the APK.