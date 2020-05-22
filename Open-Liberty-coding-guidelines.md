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

An example project for an API bundle & jar might look like this;
```
dev/io.openliberty.example/
   src/io/openliberty/example/Example.java
   bnd.bnd
```
...and it's implementation bundle...
```
dev/io.openliberty.example.internal/
   src/io/openliberty/example/internal/ExampleImpl.java
   test/io/openliberty/example/internal/test/ExampleTest.java
   bnd.bnd
```