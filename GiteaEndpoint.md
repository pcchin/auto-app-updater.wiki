## `public class GiteaEndpoint extends Endpoint`
Sets the Gitea endpoint for the app.
The tag_name of the release will be used as the newer version and the first APK file in that release will be the assets. If the update type is UpdateType.INCREMENTAL, tag_name must be an integer. If the update type is UpdateType.DECIMAL_INCREMENTAL, tag_name must be a valid number. The release info and learn more link would not be shown unless the boolean values for them are set in the corresponding UpdateDialog.

## Usage
**Gitea Repository**

An example repo can be found [here](https://git.pcchin.com/aau-test/public-combined/releases).

**Within the Application**
```Java
GiteaEndpoint giteaEndpoint = new GiteaEndpoint("aau-test/public-combined", true, "https://git.pcchin.com");

AutoAppUpdater.Builder builder = new AutoAppUpdater.Builder(context, fragmentManager, "com.pcchin.sampleapp.ContentProvider");
builder.setCurrentVersion("1.0.0");
builder.addEndpoint(giteaEndpoint);
AutoAppUpdater updater = builder.build();
```

## Enums

### `public enum GiteaAuth`
Methods of authenticating with the Gitea API.

**`NONE`**: No authentication.

**`TOKEN`**: Authorization via an API key token.

**`OAUTH2`**: Access token that is obtained from Gitea's OAuth2 provider.

## Constructors

### `public GiteaEndpoint(String repoPath)`
Default constructor with the repo path.
The API path is assumed to be https://try.gitea.io and no tokens will be used. No pre releases will be included in the version check.
No tokens will be used.
 * **Parameters:** `repoPath` — The path for the repository in the form of user/repo.

### `public GiteaEndpoint(String repoPath, boolean isPreRelease)`
The API path is assumed to be https://try.gitea.io and no tokens will be used.
Default constructor with the repo path and whether to include pre-releases specified.
No tokens will be used.
 * **Parameters:**
   * `repoPath` — The path for the repository in the form of user/repo.
   * `isPreRelease` — Whether to include pre releases in the version check.

### `public GiteaEndpoint(String repoPath, boolean isPreRelease, String apiPath)`
Default constructor with the repo path and whether to include pre-releases specified.
No tokens will be used.
 * **Parameters:**
   * `repoPath` — The path for the repository in the form of user/repo.
   * `isPreRelease` — Whether to include pre releases in the version check.
   * `apiPath` — The path to access the API (Include https:// and without / at the end).

### `public GiteaEndpoint(String repoPath, boolean isPreRelease, String apiPath, GiteaAuth authMethod, String authString)`
Default constructor with the repo path and whether to include pre-releases specified.
 * **Parameters:**
   * `repoPath` — The path for the repository in the form of user/repo.
   * `isPreRelease` — Whether to include pre releases in the version check.
   * `apiPath` — The path to access the API (Include https:// and without / at the end).
   * `authMethod` — The method which is used to authorize the app.
   * `authString` — The access token / oAuth2 token to access the repo. (Only use this if you can ensure that your token would not be leaked)

## Custom Functions

### `@Override public Request<?> getRequest()`
Gets all the releases from /api/v1/repos/.../releases.

### `public void parseReleaseList(@NonNull JSONArray response) throws JSONException`
Parses the release list to get the latest non-draft release.
If a pre-release version is requested but there are no pre-releases, the latest stable version would be used instead.

 * **Parameters:** `response` — The response of releases received from the request.

### `public void parseRelease(@NonNull JSONObject response) throws JSONException, NumberFormatException, IllegalStateException`
Parses a specific release to get the version and download info.
 * **Parameters:** `response` — The specific version of the release requested.

### `@NonNull private Map<String, String> getGiteaHeaders()`
Gets the Gitea headers needed for the requests.

### `public void setUserAgent(String userAgent)`
Sets the user agent for the request. Defaults to Endpoint.USER_AGENT.
 * **Parameters:** `userAgent` — The user agent that is used to sent the request.