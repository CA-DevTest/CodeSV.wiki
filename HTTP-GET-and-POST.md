**Prerequisite**
* [httpclient-4.5.1.jar](http://central.maven.org/maven2/org/apache/httpcomponents/httpclient/4.5.1/httpclient-4.5.1.jar)
* [httpcore-4.4.4.jar](http://central.maven.org/maven2/org/apache/httpcomponents/httpcore/4.4.4/httpcore-4.4.4.jar)
* [commons-logging-1.2.jar](http://central.maven.org/maven2/commons-logging/commons-logging/1.2/commons-logging-1.2.jar)
* [gson-2.6.2.jar](https://repo1.maven.org/maven2/com/google/code/gson/gson/2.6.2/gson-2.6.2.jar)

### GET METHOD

This service is configured to respond to GET requests that are defined using the `forGet(String url)` method with the following:

* **Custom status code**  
    Defined by the CUSTOM_STATUS_CODE variable.  
    **Value**: 258 in this example

* **Predefined String response body**  
    Defined by the RESPONSE_BODY_GET variable
<br>

**Create GET request**:
```java
  private static final String URL = "http://www.ca.com/portfolio";

  private static String RESPONSE_BODY_GET = "Response body from virtualized service.";
  private static int CUSTOM_STATUS_CODE = 258;

  @Rule
  public VirtualServerRule vs = new VirtualServerRule();

  @Test
  public void testSimpleHttpGetWithResponseCodeAndStringBody() throws IOException {
    forGet(URL).doReturn(
        aMessage(CUSTOM_STATUS_CODE)
            .withStringBody(RESPONSE_BODY_GET)
    );

    HttpGet httpGet = new HttpGet(URL);
    HttpClient httpClient = HttpClientBuilder.create().build();
    HttpResponse httpResponse = httpClient.execute(httpGet);

    assertEquals(CUSTOM_STATUS_CODE, httpResponse.getStatusLine().getStatusCode());

    BufferedReader reader = new BufferedReader(
        new InputStreamReader(httpResponse.getEntity().getContent()));
    String inputLine;
    StringBuffer response = new StringBuffer();

    while ((inputLine = reader.readLine()) != null) {
      response.append(inputLine);
    }
    reader.close();

    assertEquals(response.toString(), RESPONSE_BODY_GET);
  }
  
```
<br>

### POST METHOD

This service is configured to respond to POST requests as defined using the `forPost(String url)` method. This message has the following arguments:

* **Predefined String response body**  
    Defined by RESPONSE_BODY_POST variable.  
    **Note:** This variable includes two parameters which will be replaced by the following post request arguments in the 
    response:  
    * ${argument.id}  
      **Value**: 5
    * ${argument.filter}  
      **Value**: ALL
<br>

**Create POST request**:

```java
private static final String URL = "http://www.ca.com/portfolio";
 
private static String RESPONSE_BODY_POST =
    "Response for id ${argument.id} with configured filter for ${argument.filter}.";
private static int CUSTOM_STATUS_CODE = 258;
 
@Rule
public VirtualServerRule vs = new VirtualServerRule();
 
 
@Test
  public void testSimpleHttpPost() throws IOException {
    forPost(URL).doReturn(
        okMessage()
            .withStringBody(RESPONSE_BODY_POST)
            .withContentType(HttpConstants.PLAIN_TEXT)
            .enableMagicStrings()
    );

    HttpPost httpPost = new HttpPost(URL);
    List parameters = new ArrayList(2);
    parameters.add(new BasicNameValuePair("id", "5"));
    parameters.add(new BasicNameValuePair("filter", "ALL"));
    httpPost.setEntity(new UrlEncodedFormEntity(parameters));

    HttpClient httpClient = HttpClientBuilder.create().build();
    HttpResponse httpResponse = httpClient.execute(httpPost);

    BufferedReader reader = new BufferedReader(
        new InputStreamReader(httpResponse.getEntity().getContent()));
    String inputLine;
    StringBuffer response = new StringBuffer();

    while ((inputLine = reader.readLine()) != null) {
      response.append(inputLine);
    }
    reader.close();

    assertTrue(response.toString().contains("Response for id 5"));
    assertTrue(response.toString().contains("filter for ALL."));
  }
 
```

**For a complete example see:**
[GETandPostExample](https://github.com/CA-DevTest/CodeSV/blob/master/codesv-examples/virtualized-http-examples/src/test/java/com/ca/codesv/example/GetAndPostExample.java)