## `public class GitHubEndpoint extends Endpoint`
Sets the GitHub endpoint for the app.
The tag_name of the release will be used as the newer version and the first APK file in that release will be the assets. If the update type is UpdateType.INCREMENTAL, tag_name must be an integer. If the update type is UpdateType.DECIMAL_INCREMENTAL, tag_name must be a valid number. The release info and learn more link would not be shown unless the boolean values for them are set in the corresponding UpdateDialog.

## Usage
**GitHub Repository**

An example GitHub repository can be found [here](https://github.com/aau-test/public-combined/releases).

**Within the Application**
```Java
GitHubEndpoint gitHubEndpoint = new GitHubEndpoint("aau-test/public-combined", true);

AutoAppUpdater.Builder builder = new AutoAppUpdater.Builder(context, fragmentManager, "com.pcchin.sampleapp.ContentProvider");
builder.setCurrentVersion("1.0.0");
builder.addEndpoint(gitHubEndpoint);
AutoAppUpdater updater = builder.build();
```

## Constructors

### `public GitHubEndpoint(String repoPath)`
Default constructor with the repo path.
The API path is assumed to be https://api.github.com and no OAuth2 token will be used. No pre releases will be included in the version check.

 * **Parameters:** `repoPath` — The path for the repository in the form of user/repo.

### `public GitHubEndpoint(String repoPath, boolean isPrerelease)`
Default constructor with the repo path and whether to include pre-releases specified.
The API path is assumed to be https://api.github.com and no OAuth2 token will be used.

 * **Parameters:**
   * `repoPath` — The path for the repository in the form of user/repo.
   * `isPrerelease` — Whether to include pre releases in the version check.

### `public GitHubEndpoint(String repoPath, boolean isPrerelease, String oAuthToken)`
Default constructor with the repo path and whether to include pre-releases specified.
 * **Parameters:**
   * `repoPath` — The path for the repository in the form of user/repo.
   * `isPrerelease` — Whether to include pre releases in the version check.
   * `oAuthToken` — The oAuth2 token to access the repo (Only use this if you can ensure that your token would not be leaked), can be null.

### `public GitHubEndpoint(String repoPath, boolean isPrerelease, String oAuthToken, String apiPath)`
Default constructor with the repo path and whether to include pre-releases specified.
 * **Parameters:**
   * `repoPath` — The path for the repository in the form of user/repo.
   * `isPrerelease` — Whether to include pre releases in the version check.
   * `oAuthToken` — The oAuth2 token to access the repo (Only use this if you can ensure that your token would not be leaked), can be null.
   * `apiPath` — The path to access the API (Include https:// and without / at the end).

## Custom Functions

### `@Override public Request<?> getRequest()`
Get the request needed to get the latest APK. If the version list includes pre releases, a JsonArrayRequest would be returned. Otherwise, a JsonObjectRequest would be returned.

### `@NonNull private JsonArrayRequest getPreReleaseRequest()`
Gets the pre releases from /repos/.../releases.

### `private void parseReleaseList(@NonNull JSONArray response) throws JSONException, NumberFormatException, IllegalStateException`
Parses the releases list to get the latest pre release.
and if there are no releases, the function would throw an IllegalStateException.

 * **Parameters:** `response` — The response received from the request.

### `@NonNull private JsonObjectRequest getStableRequest()`
Gets the latest stable release from /repos/.../releases/latest.

### `private void parseRelease(@NonNull JSONObject response) throws JSONException, NumberFormatException, IllegalStateException`
Parses a specific release to get the version and download info.
 * **Parameters:** `response` — The JSON object for a specific GitHub release.

### `@NonNull private Map<String, String> getGitHubHeaders()`
Gets the GitHub headers needed for the requests.

### `public void setUserAgent(String userAgent)`
Sets the user agent for the request. Defaults to Endpoint.USER_AGENT.
 * **Parameters:** `userAgent` — The user agent used to send the request.