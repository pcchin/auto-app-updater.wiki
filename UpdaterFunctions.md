## `public class UpdaterFunctions`
A utility class for functions that are used in the updater.

### `public static boolean isConnected(@NonNull Context context)`
A static function that checks whether there is currently network connection for the app.
 * **Returns:** true if the device is connected to the internet and false if not.
 * **Parameters:** `context` — The context needed to get the connectivity service.

### `static String getApplicationName(@NonNull Context context)`
Gets the application name of the app from the given context.
 * **Parameters:** `context` — The context of the current application.

### `@NonNull static String getInternalDownloadDir(@NonNull Context context)`
Get the internal download directory of the app.
Falls back to the root directory if no such download directory could be found. The path will always end in '/'.
 * **Parameters:** `context` — The context for the app.

### `static String generateValidFile(String fullPathName)`
Generates a valid file in the required directory.

If a file with the same name exists, a file with incrementing number will be added to the file.
 * **Parameters:** `fullPathName` — The absolute path to the directory of the file including the file name. * <p>

### `@NonNull public static Set<String> getApkStringSet(@NonNull SharedPreferences sharedPref)`
Gets the set of Strings of the downloaded APKs.
Returns a new HashSet if no values are found. 

This is required due to the following restriction: https://medium.com/@anupamchugh/a-nightmare-with-shared-preferences-and-stringset-c53f39f1ef52

 * **Parameters:** `sharedPref` — The shared preferences that the string set is stored in.