## `public abstract class Endpoint`
The endpoint used to get the updater service.
Extend this class to build your own endpoints.

## Usage
To create your own custom endpoints, you would need to meet the following requirements in your custom class:

1. When creating the constructor for your endpoint, you would need to call `super()` to set up the initial variables for the endpoint.

2. You would need to override `public Request<?> getRequest()` in your code, which should return a custom Volley request which would send the request. 
   - In the `Response.Listener` and the `Response.ErrorListener`, if the request succeeds, just call `onSuccess` with the corresponding new version, download URL for the APK. The learn more URL can be passed on to the `onSuccess` function if needed. 
   - The new version type that is called in `onSuccess` should match the update type set in AutoAppUpdater, which can be found in `super.updateType`. Alternatively, you can allow your request to handle all the possible update types. 
   - If the request fails, just call `onFailure` with the corresponding error. If there is no existing Exception object that can be passed on, just create a new `IllegalStateException` with the required error message.

Some usage of endpoints can be found in the [Endpoint](/pcchin/auto-app-updater/tree/master/auto-app-updater/src/main/java/com/pcchin/auto_app_updater/endpoint) directory.

## Constructors

### `protected Endpoint()`
The constructor for the endpoint. This should only be used by child classes as super() in their constructors.

## Abstract functions

### `public abstract Request<?> getRequest()`
Gets the Volley request for the current endpoint.
onFailure can be thrown from here if the request fails.

## Functions to be overridden

### `public void onSuccess(@NonNull String version, @NonNull String downloadLink)`
Gets the Volley request for the current endpoint. This function would only be called if the update type is UpdateType.DIFFERENCE or UpdateType.SEMANTIC.

 * **Parameters:**
   * `version` — The latest version of the app.
   * `downloadLink` — The download link for the APK.

### `public void onSuccess(@NonNull String version, @NonNull String downloadLink, String learnMoreLink)`
The function that is called if the latest version is able to be successfully retrieved.
This function would only be called if the update type is UpdateType.DIFFERENCE or UpdateType.SEMANTIC. The 'Learn More' button would be enabled.

 * **Parameters:**
   * `version` — The latest version of the app.
   * `downloadLink` — The download link for the APK.
   * `learnMoreLink` — The link accessed by the user to learn more about the latest update.

### `public void onSuccess(int version, @NonNull String downloadLink)`
The function that is called if the latest version is able to be successfully retrieved.
This function would only be called if the update type is UpdateType.INCREMENTAL.

 * **Parameters:**
   * `version` — The latest version of the app.
   * `downloadLink` — The download link for the APK.

### `public void onSuccess(int version, @NonNull String downloadLink, String learnMoreLink)`
The function that is called if the latest version is able to be successfully retrieved.
This function would only be called if the update type is UpdateType.INCREMENTAL. The 'Learn More' button would be enabled.

 * **Parameters:**
   * `version` — The latest version of the app.
   * `downloadLink` — The download link for the APK.
   * `learnMoreLink` — The link accessed by the user to learn more about the latest update.

### `public void onSuccess(float version, @NonNull String downloadLink)`
The function that is called if the latest version is able to be successfully retrieved.
This function would only be called if the update type is UpdateType.INCREMENTAL.

 * **Parameters:**
   * `version` — The latest version of the app.
   * `downloadLink` — The download link for the APK.

### `public void onSuccess(float version, @NonNull String downloadLink, String learnMoreLink)`
The function that is called if the latest version is able to be successfully retrieved.
This function would only be called if the update type is UpdateType.INCREMENTAL. The 'Learn More' button would be enabled.

 * **Parameters:**
   * `version` — The latest version of the app.
   * `downloadLink` — The download link for the APK.
   * `learnMoreLink` — The link accessed by the user to learn more about the latest update.

### `public void onFailure(@NonNull Exception error)`
The function that is called if the endpoint fails.
Override this function if you wish to handle the error yourself, and call super.onFail for it to automatically fall back to the subsequent endpoints. If there is no more backup endpoints and the endpoint is added through an updater, the error would be handled within the updater. Otherwise, the error would be thrown as an IllegalStateException.

 * **Parameters:** `error` — The error that caused the endpoint to fail.

## Custom Functions

### `public void setBackupEndpoint(Endpoint backupEndpoint)`
Sets the backup endpoint of the app. This function does not need to be called manually as it is called within AutoAppUpdater.

 * **Parameters:** `backupEndpoint` — The next endpoint that would be called if this endpoint fails. If no more backup endpoints are found, this can be null.

### `public void setUpdateDialog(UpdaterDialog dialog, FragmentManager manager, String tag)`
Sets the update dialog that will be shown for the endpoint.
This function does not need to be called manually as it is called within AutoAppUpdater.

 * **Parameters:**
   * `dialog` — The dialog that will be shown if a newer version of the app is found.
   * `manager` — The Fragment manager that will be used to display the dialog.
   * `tag` — The tag that will be used when displaying the dialog.

### `public void setCurrentVersion(String version)`
Sets the current version of the app from within AutoAppUpdater.
This function does not need to be called manually. The version of the app is assumed to use semantic versioning.

 * **Parameters:** `version` — The current version of the app.

### `public void setCurrentVersion(String version, boolean isSemantic)`
Sets the current version of the app from within AutoAppUpdater.
This function does not need to be called manually.

 * **Parameters:**
   * `version` — The current version of the app.
   * `isSemantic` — Whether semantic versioning is used for the updater.

### `public void setCurrentVersion(int version)`
Sets the current version of the app from within AutoAppUpdater.
This function does not need to be called manually as it is called within AutoAppUpdater.

 * **Parameters:** `version` — The current integer version of the app.

### `public void setCurrentVersion(float version)`
Sets the current version of the app from within AutoAppUpdater.
This function does not need to be called manually as it is called within AutoAppUpdater.

 * **Parameters:** `version` — The current decimal version of the app.

### `public void setContentProvider(Context context, String provider)`
Sets the content provider which is required to get the files.
This function does not needed to be called manually as it is called within AutoAppUpdater.

 * **Parameters:**
   * `context` — The context that is used to create the updater dialog.
   * `provider` — The content provider that will be used to open the downloaded APK file. (e.g. com.pcchin.aausample.ContentProvider)

### `public void setRequestQueue(RequestQueue queue)`
Sets the current queue for the request.
This function does not need to be called manually as it is called within AutoAppUpdater.

 * **Parameters:** `queue` — The Volley request queue that will be used to run the request.

### `public void update()`
Fetches the endpoint requested. onSuccess would be called if the new version info can be successfully retrieved and onFailure if it fails. This will not run if there is no internet connection available. *

### `private void setUpdateDialogLearnMore(String learnMoreLink)`
Sets the 'Learn More' URL for the update dialog.
 * **Parameters:** `learnMoreLink` — The link accessed by the user to learn more about the latest update.

### `private void updateApp(String downloadLink)`
Displays the AlertDialog and push notification for updating the app.
 * **Parameters:** `downloadLink` — The download link for the APK.

### `public void setUpdater(AutoAppUpdater updater)`
Sets the AutoAppUpdater which would handle the error.
If an updater is not found, an IllegalStateException would be thrown.

 * **Parameters:** `updater` — The updater which handles the error.