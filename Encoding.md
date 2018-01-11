**Prerequisite**
* [httpclient-4.5.1.jar](http://central.maven.org/maven2/org/apache/httpcomponents/httpclient/4.5.1/httpclient-4.5.1.jar)
* [httpcore-4.4.4.jar](http://central.maven.org/maven2/org/apache/httpcomponents/httpcore/4.4.4/httpcore-4.4.4.jar)
* [commons-logging-1.2.jar](http://central.maven.org/maven2/commons-logging/commons-logging/1.2/commons-logging-1.2.jar)
* [gson-2.6.2.jar](https://repo1.maven.org/maven2/com/google/code/gson/gson/2.6.2/gson-2.6.2.jar)

### Encoded Request and Response (Compressed Payloads)
CodeSV supports encoded requests and can work with them effortlessly as shown in the example below. The only requirement for working with compressed payloads is to define the header `Content-Enconding` with an algorithm. At the moment supported algorithms are `deflate` and `gzip`. This means that even when a compressed payload is sent in the request, it is still possible to use body matchers e.g. JSONPath as shown in the example below.

The same is also applied to responses. Define the `Content-Enconding` header to return the response with a compressed body.

**Compressed Payloads Example:** 
```java
  private static final String URL = "http://www.ca.com/portfolio";

  private static final String JSON_EXAMPLES_PORTFOLIO = "{"
      + "\"portfolio\": {\n"
      + "   \"id\": \"1\",\n"
      + "   \"year\": \"2017\",\n"
      + "  \"productNamesList\": [\n"
      + "    \"CA Server Automation\",\n"
      + "    \"CA Service Catalog\",\n"
      + "    \"CA Service Desk Manager\",\n"
      + "    \"CA Service Management\",\n"
      + "    \"CA Service Operations Insight\",\n"
      + "    \"CA Service Virtualization\"\n"
      + "  ]\n"
      + "}}";

  @Rule
  public VirtualServerRule vs = new VirtualServerRule();

  @Test
  public void testEncodings() throws IOException {
    HttpFluentInterface.forPost(URL)
        .matchesHeader("Content-Encoding", "deflate")
        .matchesBodyPayload(matchesJsonPath("$.portfolio.id"))
        .doReturn(
            okMessage()
                .withHeader("Content-Encoding", "gzip")
                .withBody(JSON_EXAMPLES_PORTFOLIO.getBytes())
        );

    // We need to disable automatic compression/decompression on client
    HttpClient client = HttpClientBuilder.create().disableContentCompression().build();
    HttpPost request = new HttpPost(URL);

    request.setEntity(new ByteArrayEntity(compressPayload(JSON_EXAMPLES_PORTFOLIO)));
    request.setHeader("Content-Type", "application/json");
    request.setHeader("Content-Encoding", "deflate");

    HttpResponse response = client.execute(request);

    BufferedReader reader = new BufferedReader(
        new InputStreamReader(response.getEntity().getContent()));
    StringBuffer result = new StringBuffer();
    String line;
    while ((line = reader.readLine()) != null) {
      result.append(line);
    }

    String body = result.toString().replaceAll("\\s+", "");

    assertEquals(200, response.getStatusLine().getStatusCode());
    assertNotNull(body);
    assertNotEquals(body, JSON_EXAMPLES_PORTFOLIO);

    // We will execute it one more time and now we will decompress the entity
    response = client.execute(request);

    body = decompressPayload(response);

    assertEquals(JSON_EXAMPLES_PORTFOLIO, body);
  }
```
**For a complete example see:**
[EncodingExample](https://github.com/CA-DevTest/CodeSV/blob/master/codesv-examples/virtualized-http-examples/src/test/java/com/ca/codesv/example/EncodingExample.java)