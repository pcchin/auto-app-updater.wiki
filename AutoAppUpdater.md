## `public class AutoAppUpdater`
An updater that checks for updates to the app.

## Enums

### `public enum UpdateType`
The type of update checks that will be performed.

**`SEMANTIC`**: The semantic versioning from [semver.org](https://semver.org/).

**`DIFFERENCE`**: As long as the version provided differs from the current version, a version update would be needed. 

**`INCREMENTAL`**: The version provided will be a number, and if the number is larger than the current one, the app would need to be updated.

**`DECIMAL_INCREMENTAL`**: The version provided will be a decimal number, and if the number is larger than the current one, the app would need to be updated.

## Inner Classes

### `public static class Builder`
The full documentation of the Builder class can be found [here](/pcchin/auto-app-updater/wiki/AutoAppUpdater.Builder).

### `public abstract static class ErrorListener`
The full documentation of the ErrorListener class can be found [here](/pcchin/auto-app-updater/wiki/AutoAppUpdater.ErrorListener).

## Constructors

### `private AutoAppUpdater(Context context)`
The constructor for the class, only used by the builder.
 * **Parameters:** `context` — The context used by the app.

### `private void deletePreviousAPKs()`
Delete the previous APKs that are downloaded from the app.

### `public void run()`
Starts the update checking process.

### `@RestrictTo(RestrictTo.Scope.LIBRARY) public void onFailure(final Exception e)`
Function that is called when all of the endpoints fail.
Use an AutoAppUpdater.ErrorListener to handle the error.