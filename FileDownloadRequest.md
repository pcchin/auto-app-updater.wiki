## `public class FileDownloadRequest extends Request<byte[]>`
Request format used by Volley to download a binary file.

## Usage examples
```Java
RequestQueue queue = Volley.newRequestQueue(context);
FileDownloadRequest request = new FileDownloadRequest("", (Response.Listener<byte[]>) response -> {
        // Handle response here
    }, error -> {
        // Handle error here  
    }, new HashMap<>());
queue.add(request);
```

### `public FileDownloadRequest(String mUrl, Response.Listener<byte[]> listener, Response.ErrorListener errorListener, Map<String, String> params)`
Returns the headers for the request.
 * **Parameters:**
   * `mUrl` — The URL that will be used to download the file.
   * `listener` — The listener that will be called when the file finishes downloading.
   * `errorListener` — The listener that will be called when an error occurs when the file is downloading.
   * `params` — The headers that will be sent together with the request.

### `@Override protected Map<String, String> getParams()`
Returns the headers for the request.

### `@Override protected void deliverResponse(byte[] response)`
Delivers the response.
 * **Parameters:** `response` — The listener which handles the completed request.

### `@Override protected Response<byte[]> parseNetworkResponse(@NonNull NetworkResponse response)`
Pass on the response data.
 * **Parameters:** `response` — The response data that is not yet parsed.