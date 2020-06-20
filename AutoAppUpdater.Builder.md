## `public static class Builder`
The builder class for creating the AutoAppUpdater.
The order of method calls should be setUpdateType -> setCurrentVersion -> setUpdateDialog (Optional) -> setDownloader (Optional) -> addEndpoint / addEndpoints. The full lifecycle can be found [here](/pcchin/auto-app-updater/wiki/Setting-Up).

## Usage
The usage for this class can be found at its parent class, [AutoAppUpdater](/pcchin/auto-app-updater/wiki/AutoAppUpdater).

## Constructors

### `public Builder(@NonNull Context context, @NonNull FragmentManager manager, String contentProvider)`
The default constructor for the builder.
The default values for variables are set here.

 * **Parameters:**
   * `context` — The context that will be used by the updater.
   * `manager` — The Fragment manager that will be used to display the update dialog.
   * `contentProvider` — The content provider that will be used to open the downloaded APK file. (e.g. com.pcchin.aausample.ContentProvider)

### `public Builder(@NonNull Context context, @NonNull FragmentManager manager, String tag, String contentProvider)`
The default constructor for the builder.
The default values for variables are set here.

 * **Parameters:**
   * `context` — The context that will be used by the updater.
   * `manager` — The Fragment manager that will be used to display the update dialog.
   * `tag` — The tag that will be used to display the update dialog.
   * `contentProvider` — The content provider that will be used to open the downloaded APK file. (e.g. com.pcchin.aausample.ContentProvider)

## Getters and Setters

### `public Builder setUpdateType(UpdateType type)`
Sets the update type of the updater.
If a type is not set, it is assumed to be UpdateType.DIFFERENCE.

 * **Parameters:** `type` — The update type that will be used.

### `public Builder setUpdateInterval(int interval)`
Sets the update interval of the updater.
The update interval will not be checked if it is run within that period. If the update interval is not set, it is assumed to be 86400 seconds. (One day)

 * **Parameters:** `interval` — The update interval for the app (In seconds).

### `public Builder setCurrentVersion(@NonNull String version)`
Sets the current version of the app.
This should be used in conjunction with UpdateType.DIFFERENCE / UpdateType. and should be used after setUpdateType is called.

 * **Parameters:** `version` — The current version (as a String) of the app.

### `public Builder setCurrentVersion(int version)`
Sets the current version of the app.
This should be used in conjunction with UpdateType.INCREMENTAL and should be used after setUpdateType is called.

 * **Parameters:** `version` — The current version (as an integer) of the app.

### `public Builder setCurrentVersion(float version)`
Sets the current version of the app.
This should be used in conjunction with UpdateType.DECIMAL_INCREMENTAL and should be used after setUpdateType is called.

 * **Parameters:** `version` — The current version (as a float) of the app.

### `public Builder addEndpoint(@NonNull Endpoint endpoint)`
Adds an endpoint to the app.
This should be used after setCurrentVersion is called.

 * **Parameters:** `endpoint` — The update endpoint to be added.

### `public Builder addEndpointList(@NonNull List<Endpoint> endpoints)`
Sets the endpoints for the app, takes in a list containing multiple endpoints.
The endpoints at the start of the list will be executed first.

 * **Parameters:** `endpoints` — A list of update endpoints that will be added.

### `public Builder addEndpointList(@NonNull Endpoint[] endpoints)`
Sets the endpoints for the app, takes in a list containing multiple endpoints.
The endpoints at the start of the list will be executed first.

 * **Parameters:** `endpoints` — An array of update endpoints that will be added.

### `public Builder addEndpoints(@NonNull Endpoint... endpoints)`
Sets the endpoints for the app, takes in multiple arguments.
The endpoints at the start of the arguments list will be executed first.

 * **Parameters:** `endpoints` — The update endpoints that will be added.

### `public Builder setUpdateDialog(@NonNull UpdaterDialog dialog)`
Sets the update dialog for the updater, defaults to UpdaterDialog without any additional arguments.
This should be called before addEndpoint or addEndpoints call as they rely on this dialog.

 * **Parameters:** `dialog` — The dialog that will be shown when a newer version is found.

     If you wish to use a custom dialog, you would need to extend UpdaterDialog to do so.

### `public Builder setDownloader(APKDownloader downloader)`
Sets the downloader that will be used in the update dialog to download the APK.

 * **Parameters:** `downloader` — The APK downloader that will be downloading the APK.

### `public Builder setErrorListener(ErrorListener errorListener)`
Sets the error listener which deals with the error thrown by the endpoint.
 * **Parameters:** `errorListener` — The error listener that handles the error.

### `private void setEndpointProperties(@NonNull Endpoint endpoint)`
Sets the properties of the endpoint before passing them on to the app updater.
 * **Parameters:** `endpoint` — The endpoint that will be added to the app updater.

## Custom functions

### `private void checkEndpointRequirements()`
Check whether the requirements are met for the endpoint.

### `public AutoAppUpdater build()`
Creates the Auto App Updater based on the parameters given.