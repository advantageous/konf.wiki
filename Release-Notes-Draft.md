
We also found out on our own project that we were missing `getBoolean(path)` and `getBooleanList(path)`, so we added them. The `getX` for numbers was modified so that it does parse a string so if the string is a number `"123"` or in the case of float or double `"12.3"`. We did this mainly so we could access environment variables easily. 

We added these helper functions to the JavaScript config.

#### JavaScript functions that we support
* `sysProp(propName)` to read a sysProp as in `fooSize : sysProp("my.foo.size")`
* `sysPropOrDefault(propName, defaultValue)` to read a sysProp or a default
* `isWindowsOS()`, `isMacOS()`, `isUnix()`, `isLinux()`, `isSolaris()` 
* `env()` as in `fooSize : env('MY_FOO_SIZE')` or even `fooSize : sysPropOrDefault("my.foo.size", env('MY_FOO_SIZE'))`
* `uri()` which creates a `java.net.URI` as in `fooURI : uri ("http://localhost:8080/")` 
* `java.time.Duration` is imported as `duration` 
*  `java.lang.System` is imported as `system`  
* `seconds(units)`, `minutes(units)`, `hours(units)`, `days(units)`, `millis(units)` and `milliseconds(units`) define a `Duration` which is useful for configuring timeouts and interval jobs

#### Working with java.lang.Boolean for Java Config.

* `getBoolean(path)` read a boolean
* `getBooleanList(path)` read a list of booleans

#### Documented using Konf to define your own DSL
## Defining your own config DSL with Konf

You can define you own config DSL for your environment. 
We have a [full example that shows you how to create a custom config DSL](https://github.com/advantageous/konf/wiki/Config-Logic---creating-your-own-config-DSL)
for your internal projects. The example uses Mesosphere and Docker PORT 
look ups and it is from a real project. 

#### Defining your own config DSL
```javascript
var config = {

  platform: {

    statsd: "udp://" + getDockerHost() + ":8125",

    servicePort: mesosPortAt(0, 8080),
    adminPort: mesosPortAt(1, 9090),
    ...
```


#### Using different resources when you load config

```java
        config = ConfigLoader.load(
                      "/io/mycompany/foo-classpath.js",
                      "classpath:test-config.js",
                      "classpath://foo.js",
                      "classpath:/bar.js",
                      "file://opt/app/config.js",
                      "file:///opt/app/config2.js",
                      "file:/opt/app/config.js",
                      "http://my.internal.server:9090/foo.js"
                      );

```

#### getMemorySize

We now support getMemorySize(path) and getMemorySizeList(path).

```java

    /**
     * Get a ConfigMemorySize  at location
     *
     * @param path path
     * @return string at location.
     */
    ConfigMemorySize getMemorySize(String path);

    /**
     * Get a ConfigMemorySize  list at location
     *
     * @param path path
     * @return string at location.
     */
    List<ConfigMemorySize > getMemorySizeList(String path);
```

This means we support config like:

```javascript

  diskSpace : " 10 gigabytes",
  diskVolumes : [" 10 gigabytes", "10GB", "10 gigabytes", 10]
```
#### Thanks

If you like our [configuration project](https://github.com/advantageous/konf), please try our 
[Reactive Java project](https://github.com/advantageous/reakt)
or our [Actor based microservices lib](https://github.com/advantageous/qbit).

