## `public class GitLabEndpoint extends Endpoint`
Sets the GitLab endpoint for the app.
The tag_name of the release will be used as the newer version and the first APK file in that release will be the assets. If the update type is UpdateType.INCREMENTAL, tag_name must be an integer. If the update type is UpdateType.DECIMAL_INCREMENTAL, tag_name must be a valid number. Only the latest release will be taken into account. This endpoint cannot be used on migrated repositories. The release info and learn more link would not be shown unless the boolean values for them are set in the corresponding UpdateDialog.

## Usage

**Warning:** This endpoint cannot be used on migrated repositories due to how GitLab handles assets for migrations.

**GitLab Repository**

An example repo can be found [here](https://gitlab.com/aau-test/public-combined/-/releases).

**Within the Application**
```Java
GitLabEndpoint gitLabEndpoint = new GitLabEndpoint(19360565);

AutoAppUpdater.Builder builder = new AutoAppUpdater.Builder(context, fragmentManager, "com.pcchin.sampleapp.ContentProvider");
builder.setCurrentVersion("1.0.0");
builder.addEndpoint(gitLabEndpoint);
AutoAppUpdater updater = builder.build();
```

## Enums

### `public enum GitLabAuth`
Methods of authenticating with the GitLab API.

**`NONE`**: No authentication.

**`OAUTH2`**: OAuth2 token.

**`PRIVATE_TOKEN`**: Personal / Project access token.

## Constructors

### `public GitLabEndpoint(int projectId)`
Default constructor with the project ID specified.
The API path is assumed to be https://gitlab.com and no tokens will be used.

 * **Parameters:** `projectId` — The ID for the repository required.

### `public GitLabEndpoint(int projectId, String apiPath)`
Default constructor with the project ID specified.
No tokens will be used.

 * **Parameters:**
   * `projectId` — The ID for the repository required.
   * `apiPath` — The path to access the API (Include https:// and without / at the end).

### `public GitLabEndpoint(int projectId, GitLabAuth authMethod, String authString)`
Default constructor with the project ID specified.
The API path is assumed to be https://gitlab.com.

 * **Parameters:**
   * `projectId` — The ID for the repository required.
   * `authMethod` — The method which is used to authorize the app.
   * `authString` — The access token / oAuth2 token to access the repo. (Only use this if you can ensure that your token would not be leaked)

### `public GitLabEndpoint(int projectId, String apiPath, GitLabAuth authMethod, String authString)`
Default constructor with the project ID specified.
 * **Parameters:**
   * `projectId` — The ID for the repository required.
   * `apiPath` — The path to access the API (Include https:// and without / at the end).
   * `authMethod` — The method which is used to authorize the app.
   * `authString` — The access token / oAuth2 token to access the repo. (Only use this if you can ensure that your token would not be leaked)

### `@Override public Request<?> getRequest()`
Gets all the releases from /api/v4/projects/.../releases.

### `public void parseReleaseList(@NonNull JSONArray response) throws JSONException, NumberFormatException, IllegalStateException`
Parses the release list to get the latest non-draft release.
If a pre-release version is requested but there are no pre-releases, the latest stable version would be used instead.

 * **Parameters:** `response` — The response returned from the GitLab request.

### `@NonNull private Map<String, String> getGitLabHeaders()`
Gets the GitLab headers needed for the requests.

### `public void setUserAgent(String userAgent)`
Sets the user agent for the request. Defaults to Endpoint.USER_AGENT.
 * **Parameters:** `userAgent` — The user agent used to send the request.