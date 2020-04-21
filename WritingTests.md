## Writing tests

#### Project setup

To start developing tests with maven create a project and add `cyclone-cli` as a dependency.

```xml
<dependency>
    <groupId>org.cempaka.cyclone</groupId>
    <artifactId>cyclone-cli</artifactId>
    <version>0.3</version>
</dependency>
```

This is adding couple of cyclone classes that are required for the tests to be run properly on daemon. Because
`cyclone-cli` is fully dependency free you can add your custom dependencies also.

Add `apache-httpclient` to your pom.

```xml
<dependency>
    <groupId>org.apache.httpcomponents</groupId>
    <artifactId>httpclient</artifactId>
    <version>4.5.7</version>
</dependency>
```

#### Test clasess

We can start writing our tests now. Cyclone is pretty similar to any test framework. Multiple tests can be grouped
into test classes. All of your test classes should be named to match following regex pattern: `.*[Tt]est.*`.

Let's create first one with the initialized http client.

```java
public class HttpClientTest
{
    private HttpClient httpClient = HttpClients.createDefault();
}
```

Let's add our first test method to the class. Every test method has to be annotated with the `@Thunderbolt` 
annotation. All other methods won't be executed as tests.

```java
public class HttpClientTest
{
    private HttpClient httpClient = HttpClients.createDefault();

    @Thunderbolt
    public void get() throws IOException
    {
        try (final CloseableHttpResponse response = httpClient.execute(new HttpGet("http://google.pl"))) {
            final int statusCode = response.getStatusLine().getStatusCode();
        }
    }
}
```

#### Bundling tests

To run the tests we have to create a uber-jar package. Let's use `maven-shade-plugin` for this. The `org.cempaka
.cyclone.cli.CycloneCli` class should be set as a main class as it is the entry point for running the tests.

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>2.3</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                    <configuration>
                        <transformers>
                            <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                            <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                <mainClass>org.cempaka.cyclone.cli.CycloneCli</mainClass>
                            </transformer>
                        </transformers>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

Build the package.

```bash
mvn clean package
```

#### Running tests

Run the tests using command line.

```bash
java -jar target/cyclone-tutorial-1.0-SNAPSHOT.jar -c HttpClientTest
```

`CycloneCli` provides couple of useful options for running your tests from command line.

```
-c : test classes names to run, separated by commas
-n : number of loops to execute
-t : number of threads to use
```

Following command will run 10 http requests to google sending 2 requests concurrently.

```bash
java -jar target/cyclone-tutorial-1.0-SNAPSHOT.jar -c HttpClientTest -n 10 -t 2
```

#### Custom parameters

Let's say we want to parametrize our test so we could easily load test different hostnames without the need of
 development. You can do this by adding `@Parameter` annotation for the class field.
 
```java
public class HttpClientTest
{
    @Parameter(name = "hostname")
    private String hostname;
    
    private HttpClient httpClient = HttpClients.createDefault();

    @Thunderbolt
    public void get() throws IOException
    {
        try (final CloseableHttpResponse response = httpClient.execute(new HttpGet("http://" + hostname))) {
            final int statusCode = response.getStatusLine().getStatusCode();
        }
    }
}
```

Do not forget to call `mvn package` before running the test. 

You can specify the value of each parameter when running the test. Multiple parameters are separated by commas.

```bash
java -jar target/cyclone-tutorial-1.0-SNAPSHOT.jar -c HttpClientTest -p hostname=google.com
```

#### Setup and tear down

In most cases the performance tests rely on objects that need some initialization. You can initialize and clean up
resources by using `@BeforeStorm` and `@AfterStorm` annotations. These methods will be run before and after running
all tests.
 
```java
@AfterStorm
public void tearDown() throws IOException
{
    httpClient.close();
}
```

#### Suppressing failures and exceptions

Very often application or database under stress may be failing. It's sometimes a good option to suppress exceptions
thrown by the client and proceed with requests. Let's say we want to ignore all socket timeouts that will be thrown
from the http client.

```java
@Thunderbolt
@SuppressThrowables(SocketTimeoutException.class)
public void get() throws IOException
{
    try (final CloseableHttpResponse response = httpClient.execute(new HttpGet("http://" + hostname))) {
        final int statusCode = response.getStatusLine().getStatusCode();
    }
}
```

#### Throttling

To limit the number of requests that are evaluated we can annotate test method with `@Throttle` annotation. Between
the executions additional sleeps will be added to prevent overloading the system under test. You can specify the
maximum limit of requests per second that will be executed.

```java
@Throttle(1)
@Thunderbolt
@SuppressThrowables(SocketTimeoutException.class)
public void get() throws IOException
{
    try (final CloseableHttpResponse response = httpClient.execute(new HttpGet("http://" + hostname))) {
        final int statusCode = response.getStatusLine().getStatusCode();
    }
}
```
