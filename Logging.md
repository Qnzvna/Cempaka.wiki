## Plugins

For providing better writing and debugging test experience couple of additional plugins could be added to tests.

### Logging

Add `cyclone-slf4j` dependency.
```xml
<dependency>
    <groupId>org.cempaka.cyclone</groupId>
    <artifactId>cyclone-slf4j</artifactId>
    <version>${cyclone.version}</version>
</dependency>
```

Use the slf4j logger inside your tests.

```java
private final static Logger LOG = LoggerFactory.getLogger(HttpClientTest.class);
LOG.info("My log message");
```

View the logs on the test execution detail page.

[[images/wiki7.png]]