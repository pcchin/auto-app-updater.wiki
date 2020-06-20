## `public class AutoAppUpdater`
An updater that checks for updates to the app.

## Enums

### `public enum UpdateType`
The type of update checks that will be performed.

**`SEMANTIC`**: The semantic versioning from [semver.org](https://semver.org/).

**`DIFFERENCE`**: As long as the version provided differs from the current version, a version update would be needed. 

**`INCREMENTAL`**: The version provided will be a number, and if the number is larger than the current one, the app would need to be updated.

**`DECIMAL_INCREMENTAL`**: The version provided will be a decimal number, and if the number is larger than the current one, the app would need to be updated.

# Update from here

### `public abstract static class ErrorListener`

### `public abstract void onFailure(Exception e)`

 * **Parameters:** `e` — The exception that is thrown by the endpoint. * <p>

### `private AutoAppUpdater(Context context)`

 * **Parameters:** `context` — The context used by the app. * <p>

### `private void deletePreviousAPKs()`

### `public void run()`

### `@RestrictTo(RestrictTo.Scope.LIBRARY) public void onFailure(final Exception e)`

Use an AutoAppUpdater.ErrorListener to handle the error. *