# ALL _**NEW**_ Open Liberty artifacts MUST follow the same naming conventions

- API - io.openliberty.xxx
- SPI - io.openliberty.xxx.spi
- Internal - io.openliberty.xxx.internal

Where xxx is the short name for the external feature, e.g. jsp

Within reason, this applies to everything. e.g.
- Java packages
- Project names
- OSGi Bundle names
- API/SPI jar names
- Feature names (long)

These guidelines are most important for user visible elements such as API/SPI Java Packages and Jars. There is  flexibility when it comes to internals but it is important to maintain consistency. It is difficult to cover all the possible variations but here some examples.

# Examples

A brand new feature called `example-1.0` would have a feature file like this;
`com.ibm.websphere.appserver.features/visibility/public/example-1.0/io.openliberty.example-1.0.feature`

An example project for an API bundle & jar might look like this;
```
dev/io.openliberty.example/
   src/io/openliberty/example/Example.java
```

Notice that for the first version of a feature, the version number is _optionally_ left out of the project/bundle names. For a second version of that feature (`example-2.0`), the number should be included;
```
dev/io.openliberty.example.2.0/
   src/io/openliberty/example/Example.java
```

An example SPI;
```
dev/io.openliberty.example.spi/
   src/io/openliberty/example/spi/ExampleSPI.java
```

An implementation bundle;
```
dev/io.openliberty.example.internal/
   src/io/openliberty/example/internal/ExampleImpl.java
   test/io/openliberty/example/internal/test/ExampleTest.java
```

Another implementation bundle;
```
dev/io.openliberty.example.internal.subname/
   src/io/openliberty/example/internal/subname/ExampleImpl.java
   test/io/openliberty/example/internal/subname/test/ExampleTest.java
```

A rebundling of a third party library;
```
dev/io.openliberty.org.acme.widget/
```

A rebundling of a external specification jar;
```
dev/io.openliberty.org.eclipse.microprofile.newspec.2.0/
```