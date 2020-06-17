## `public class APKDownloadWorker extends Worker`
The foreground worker that downloads and installs the updated APK.

### Example Usage
This class should not be used on its own, but instead through [APKDownloader](https://github.com/pcchin/auto-app-updater/wiki/APKDownloader).

### Input Data
Input data to this Worker should be inserted through setInputData(Data data). The data that should be present includes: 
* CONTENT_PROVIDER (String): The content provider from the app that is used to open the APK file. 
* DOWNLOAD_URL (String): The URL of the APK that will be downloaded. 
* DOWNLOAD_PATH (String): The path that the APK will be downloaded to. 
* HEADER_KEYS (String[]): The keys used for the headers in the request that is used to download the file. 
* HEADER_VALUES (String[]): The values for the keys in HEADER_KEYS. Should be the same length as HEADER_KEYS. 
* MAX_RETRY (int): The maximum amount of tries that the worker will run before giving up, defaults to 5. 
* NOTIF_TITLE (String): The title of the notification that will be shown. 
* NOTIF_ICON (int): The icon that will be used when displaying the notification. 
* NOTIF_CHANNEL (String): The channel that is used to display the notification. 
* NOTIF_MSG (String): The message of the notification that will be shown.

### `public APKDownloadWorker(@NonNull Context context, @NonNull WorkerParameters workerParams)`
Creates the download worker instance.

### `@NonNull @Override public Result doWork()`
Checks that all the required input data is present before running the request.

### `private void populateValues()`
Populate the required values passed from the APK Downloader.

### `private void showNotif()`
Show the notification that will be displayed on top of the screen. The channel ID is also created if it is not present.

### `private boolean inputDataIsNull()`
Checks if whether any of the required input data is not present or incorrect.

### `@NonNull private Result runDownloader()`
Runs the downloader and installer for the APK.

Returns 
* Result.success() if the downloader and installer is able to start successfully, and
* Result.retry() if the download fails due to a network error (ExecutionException), and
* Result.failure() for all other errors.

### `private void createApk(byte[] response) throws IOException`
Creates and install the APK for the app.
 * **Parameters:** `response` — The binary representation of the APK.

### `private void writeApk(byte[] response, @NonNull File outputFile) throws IOException`
Writes the downloaded APK into the file.
 * **Parameters:**
   * `response` — The binary representation of the APK.
   * `outputFile` — The output file for the APK.

### `private void installApp(File outputFile)`
Installs the new app from the given file path. The URIs are different due to https://stackoverflow.com/a/51119606
 * **Parameters:** `outputFile` — The APK file that was just downloaded.

### `private void showToast(final String msg)`
Shows a short toast with the given message.
 * **Parameters:** `msg` — The message that will be displayed in the toast.