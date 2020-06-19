## `public class JSONObjectEndpoint extends Endpoint`
The endpoint which returns a JSON object.

## Usage
**Response from the server**
```JSON
{
    "id": 1,
    "name": "Sample App",
    "version": "0.8.7-alpha.4",
    "download-url": "https://example.com/example.apk"
}
```

**Within the application**
```Java
JSONObjectEndpoint jsonEndpoint = new JSONObjectEndpoint("https://example.com", "version", "download-url");

AutoAppUpdater.Builder builder = new AutoAppUpdater.Builder(context, fragmentManager, "com.pcchin.sampleapp.ContentProvider");
builder.setCurrentVersion("1.0.0");
builder.addEndpoint(jsonEndpoint);
AutoAppUpdater updater = builder.build();
```

## Constructors

### `public JSONObjectEndpoint(String requestUrl, String versionAttribute, String downloadUrlAttribute)`
Default constructor with the request type specified. The 'Learn More' button would not be shown.

 * **Parameters:**
   * `requestUrl` — The request URL.
   * `versionAttribute` — The attribute which points to the version.
   * `downloadUrlAttribute` — The attribute which points to the download URL.

### `public JSONObjectEndpoint(String requestUrl, String versionAttribute, String downloadUrlAttribute, String learnMoreAttribute)`
Default constructor with the request type specified. The 'Learn More' button would be shown.

 * **Parameters:**
   * `requestUrl` — The request URL.
   * `versionAttribute` — The attribute which points to the version.
   * `downloadUrlAttribute` — The attribute which points to the download URL.
   * `learnMoreAttribute` — The attribute pointing to the Learn More URL.

### `public JSONObjectEndpoint(String requestUrl, String versionAttribute, String downloadUrlAttribute, String learnMoreAttribute, String releaseInfoAttribute)`
Default constructor with the request type specified. The 'Learn More' button would be shown.

 * **Parameters:**
   * `requestUrl` — The request URL.
   * `versionAttribute` — The attribute which points to the version.
   * `downloadUrlAttribute` — The attribute which points to the download URL.
   * `learnMoreAttribute` — The attribute pointing to the Learn More URL.
   * `releaseInfoAttribute` — The attribute pointing to the release info.

### `public JSONObjectEndpoint(String requestUrl, String versionAttribute, String downloadUrlAttribute, String learnMoreAttribute, String releaseInfoAttribute, Map<String, String> headers)`
Default constructor with the request type and headers specified.
The user agent should not be specified in the headers here and instead should be set in `setUserAgent`. The 'Learn More' button would not be shown if learnMoreAttribute is null.

 * **Parameters:**
   * `requestUrl` — The request URL.
   * `versionAttribute` — The attribute which points to the version.
   * `downloadUrlAttribute` — The attribute which points to the download URL.
   * `learnMoreAttribute` — The attribute pointing to the Learn More URL.
   * `releaseInfoAttribute` — The attribute pointing to the release info.
   * `headers` — The headers that will be sent in the GET request. The user agent needs to be set separately.

## Custom functions

### `@Override public Request<?> getRequest()`
Gets the JsonObjectRequest required to run the app.

### `private void parseResponse(@NonNull JSONObject response) throws JSONException`
Parses the JSON Object response.
 * **Parameters:** `response` — The response received from the Volley request.

### `public void setUserAgent(String userAgent)`
Sets the user agent for the request. Defaults to Endpoint.USER_AGENT.
 * **Parameters:** `userAgent` — The user agent used for the request.