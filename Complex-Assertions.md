**Prerequisite**
* [httpclient-4.5.1.jar](http://central.maven.org/maven2/org/apache/httpcomponents/httpclient/4.5.1/httpclient-4.5.1.jar)
* [httpcore-4.4.4.jar](http://central.maven.org/maven2/org/apache/httpcomponents/httpcore/4.4.4/httpcore-4.4.4.jar)
* [commons-logging-1.2.jar](http://central.maven.org/maven2/commons-logging/commons-logging/1.2/commons-logging-1.2.jar)
* [gson-2.6.2.jar](https://repo1.maven.org/maven2/com/google/code/gson/gson/2.6.2/gson-2.6.2.jar)

### Verification of Invocation Count

This service is configured to respond to GET requests that are defined using the `forGet(String url)` method, and test check how many times the virtualized service is invoked.

For more complex asserting, you can also use advanced matchers such as the following:

* moreThan()
* moreThanOrEqualsTo()
* lessThan()
* lessThanOrEqualsTo()
<br>

**Verification of invocation**

```java

public class VerificationExample {

  private static final String URL = "http://www.ca.com/portfolio";

  private static final String JSON_EXAMPLES_PORTFOLIO = "{"
      + "\"portfolio\": {\n"
      + "   \"id\": \"1\",\n"
      + "   \"year\": \"{{argument.year}}\",\n"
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
  public void testInvokedCount() throws Exception {
    forGet(URL)
        .matchesHeader("Accept-Language", contains("us"))
        .doReturn(
            okMessage()
                .withJsonBody(JSON_EXAMPLES_PORTFOLIO)
        ).invoked(2);

    HttpClient client = HttpClientBuilder.create().build();
    HttpGet request = new HttpGet(URL);
    request.addHeader("Accept-Language", "en_us");

    client.execute(request);
    client.execute(request);
  }
}

```
**For a complete example see:**
[VerificationExample](https://github.com/CA-DevTest/CodeSV/blob/master/codesv-examples/virtualized-http-examples/src/test/java/com/ca/codesv/example/VerificationExample.java)