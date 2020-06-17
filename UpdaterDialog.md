## `public class UpdaterDialog extends DialogFragment`
The dialog that will be shown when a newer version of the app is found, prompting the user to update the app.

## Example usage
```Java
UpdaterDialog dialog = new UpdaterDialog(MainActivity.this, getPackageName() + ".ContentProvider");
dialog.setCurrentVersion("1.0.0");
dialog.setNewVersion("1.1.1");
dialog.setTitle("Update Available");
dialog.setUpdateMessage("Would you like to update your app now?");
dialog.setShowLearnMore(true);
dialog.setShowReleaseInfo(false);
dialog.show(getSupportFragmentManager(), "TAG");
```

## Inner Classes

### `public static class Template`
The message templates that will be replaced with specific values in the message section of the dialog.
 * `RELEASE_INFO`: The release info of the latest version.
 * `DOWNLOAD_URL`: The URL to download the latest version of the app.
 * `LEARN_MORE_URL`: The URL to learn more about the latest version of the app.
 * `CURRENT_VERSION`: The current version of the app.
 * `NEW_VERSION`: The newer version of the app.

## Constructors

### `@RestrictTo(RestrictTo.Scope.LIBRARY) public UpdaterDialog()`
Default constructor, should not be used outside of this library.

### `public UpdaterDialog(Context context, String contentProvider)`
Default constructor.
 * **Parameters:**
   * `context` — The context that is used to create the APK Downloader instance.
   * `contentProvider` — The content provider that will be used to open the APK file.

## Overridden Functions

### `@Override public void onCreate(@Nullable Bundle savedInstanceState)`
Creates the AlertDialog that will be displayed by the app.
 * **Parameters:** `savedInstanceState` — The previously saved app info. * <p>

### `@Override public void onStart()`
Dismiss the dialog if the last one is still showing and the dialog is not rotatable.

### `@NonNull @Override public Dialog onCreateDialog(Bundle savedInstanceState)`
Returns the set dialog.
The dialog should not be overwritten here, but instead in createDialog.
 * **Parameters:** `savedInstanceState` — The previously saved app info.

## Custom Functions

### `public Dialog createDialog()`
Creates the AlertDialog that is used to build the alert.
Override this function to insert your own AlertDialog.

## Getters and Setters

### `public void setRotatable(boolean rotatable)`
Sets whether the fragment is rotatable. The default is set to true.
 * **Parameters:** `rotatable` — Whether the fragment is rotatable.

### `public void setTitle(String title)`
Sets the title for the Updater Dialog. Defaults to 'Update App'.
 * **Parameters:** `title` — The title for the updater dialog.

### `public void setUpdateMessage(String updateMessage)`
Sets the update message for the app. Certain templates can be used.
The possible templates that can be used are found in UpdateDialog.Template.
 * **Parameters:** `updateMessage` — The update message for the app.

### `public void setDownloadUrl(String downloadUrl)`
Sets the URL that is used to download the APK.
 * **Parameters:** `downloadUrl` — The URL used to download the APK.

### `public void setShowReleaseInfo(boolean showReleaseInfo)`
Set whether to show the release info of the app. If the release info is not set, nothing would be displayed as the message.
 * **Parameters:** `showReleaseInfo` — Whether to show the release info of the app.

### `public void setReleaseInfo(String releaseInfo)`
Sets the release info of the app. Even if this is set, it will not be shown unless setShowReleaseInfo is called.
 * **Parameters:** `releaseInfo` — The release info of the app.

### `public void setShowLearnMore(boolean showLearnMore)`
Set whether the 'Learn More' button is displayed. If the URL to 'Learn More' is not set, the URL would redirect to 'about:blank'.
 * **Parameters:** `showLearnMore` — Whether to display the 'Learn More' button.

### `public void setLearnMoreUrl(String url)`
Sets the Learn More URL of the app. Even if this is set, it will not be shown unless setShowLearnMore is called.
 * **Parameters:** `url` — The Learn More URL of the app.

### `public void setCurrentVersion(String currentVersion)`
Sets the current version of the app. This is only used as the value for Template.CURRENT_VERSION.
 * **Parameters:** `currentVersion` — The current version of the app. * <p>

### `public void setNewVersion(String newVersion)`
 * **Parameters:** `newVersion` — The newer version of the app. * <p>
Sets the newer version of the app. This is only used as the value for Template.NEW_VERSION.

### `public void setAuth(String authParam, String authString)`
Sets the authorization required to access the APK that will be downloaded.
 * **Parameters:**
   * `authParam` — The header name of the authorization (eg. Private-Token / Authorization)
   * `authString` — The value that will be sent along with the header name.

### `public void setDownloader(APKDownloader downloader)`
Sets the downloader that will be used to download the APK.
 * **Parameters:** `downloader` — The APK downloader.