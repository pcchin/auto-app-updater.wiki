## `public class JSONArrayEndpoint extends Endpoint`
The endpoint which returns a JSON array.
It is assumed that each object in the array would contain the same attributes. Only the first object of the array would be taken into account. If an empty array is returned, onFailure would be called.

## Usage
**Response from the server**
```JSON
[ 
  {
    "id": 1,
    "name": "Sample App",
    "version": "0.8.8",
    "download-url": "https://example.com/example-0.8.8.apk"
  },
  {
    "id": 2,
    "name": "Sample App",
    "version": "0.8.7-alpha.4",
    "download-url": "https://example.com/example-0.8.7-aplha.4.apk"
  },
]

```

**Within the application**
```Java
JSONArrayEndpoint jsonEndpoint = new JSONArrayEndpoint("https://example.com", "version", "download-url");

AutoAppUpdater.Builder builder = new AutoAppUpdater.Builder(context, fragmentManager, "com.pcchin.sampleapp.ContentProvider");
builder.setCurrentVersion("0.6.0");
builder.addEndpoint(jsonEndpoint);
AutoAppUpdater updater = builder.build();
```

## Constructors

### `public JSONArrayEndpoint(String requestUrl, String versionAttribute, String downloadUrlAttribute)`
Default constructor with the request type specified.
The 'Learn More' button would not be shown. The request method is assumed to be a GET request.

 * **Parameters:**
   * `requestUrl` — The request URL.
   * `versionAttribute` — The attribute which points to the version.
   * `downloadUrlAttribute` — The attribute which points to the download URL.

### `public JSONArrayEndpoint(String requestUrl, String versionAttribute, String downloadUrlAttribute, String learnMoreAttribute)`
Default constructor with the request type specified.
The 'Learn More' button would be shown. The request method is assumed to be a GET request.

 * **Parameters:**
   * `requestUrl` — The request URL.
   * `versionAttribute` — The attribute which points to the version.
   * `downloadUrlAttribute` — The attribute which points to the download URL.
   * `learnMoreAttribute` — The attribute pointing to the Learn More URL.

### `public JSONArrayEndpoint(String requestUrl, String versionAttribute, String downloadUrlAttribute, String learnMoreAttribute, String releaseInfoAttribute)`
Default constructor with the request type specified.
The 'Learn More' button would be shown.

 * **Parameters:**
   * `requestUrl` — The request URL.
   * `versionAttribute` — The attribute which points to the version.
   * `downloadUrlAttribute` — The attribute which points to the download URL.
   * `learnMoreAttribute` — The attribute pointing to the Learn More URL.
   * `releaseInfoAttribute` — The attribute pointing to the release info.

### `public JSONArrayEndpoint(int method, String requestUrl, String versionAttribute, String downloadUrlAttribute, String learnMoreAttribute, String releaseInfoAttribute, Map<String, String> headers)`
Default constructor with the request type and headers specified.
The user agent should not be specified in the headers here and instead should be set in setUserAgent. The 'Learn More' button would not be shown if learnMoreAttribute is null.

 * **Parameters:**
   * `method` — The REST method used to sent the request.
   * `requestUrl` — The request URL.
   * `versionAttribute` — The attribute which points to the version.
   * `downloadUrlAttribute` — The attribute which points to the download URL.
   * `learnMoreAttribute` — The attribute pointing to the Learn More URL.
   * `releaseInfoAttribute` — The attribute pointing to the release info.
   * `headers` — The headers that are used when sending the request.

## Custom functions

### `@Override public Request<?> getRequest()`
Gets the JsonArrayRequest required to run the app.

### `private void parseResponse(@NonNull JSONArray response) throws JSONException`
Parses the JSON Array response.

 * **Parameters:** `response` — The response received from the Volley request.

### `public void setUserAgent(String userAgent)`
Sets the user agent for the request. Defaults to Endpoint.USER_AGENT.
 * **Parameters:** `userAgent` — The user agent used to send the request.