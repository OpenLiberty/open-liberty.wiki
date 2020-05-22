# Naming

In general, all _**NEW**_ Open Liberty artifacts should follow roughly the same naming conventions;

- API - io.openliberty.xxx
- SPI - io.openliberty.xxx.spi
- Internal - io.openliberty.xxx.internal

Where xxx is the short name for the external feature, e.g. jsp

This applies to pretty much everything
- Java packages
- Project names
- OSGi Bundle names
- API/SPI jar names
- Feature names (long)

These guidelines are most important for user visible elements such as API/SPI Java Packages and Jars. There is  flexibility when it comes to internals but it is always good to maintain some consistency.

A brand new feature called `example-1.0` would have a feature file like this;
`com.ibm.websphere.appserver.features/visibility/public/example-1.0/io.openliberty.example-1.0.feature`

An example project for an API bundle & jar might look like this;
```
dev/io.openliberty.example/
   src/io/openliberty/example/Example.java
   bnd.bnd
```

An example SPI;
```
dev/io.openliberty.example.spi/
   src/io/openliberty/example/spi/ExampleSPI.java
   bnd.bnd
```

An implementation bundle;
```
dev/io.openliberty.example.internal/
   src/io/openliberty/example/internal/ExampleImpl.java
   test/io/openliberty/example/internal/test/ExampleTest.java
   bnd.bnd
```

Another implementation bundle;
```
dev/io.openliberty.example.internal.subname/
   src/io/openliberty/example/internal/subname/ExampleImpl.java
   test/io/openliberty/example/internal/subname/test/ExampleTest.java
   bnd.bnd
```

A rebundling of a third party library;
```
dev/io.openliberty.org.acme.widget/
   bnd.bnd
```