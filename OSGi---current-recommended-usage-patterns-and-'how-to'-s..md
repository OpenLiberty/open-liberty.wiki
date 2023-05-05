

## Mandatory static references

For mandatory static references the preferred way to inject is to use constructor injection:
```private final ExecutorService executorService;
@Activate
public NettyFrameworkImpl(@Reference ExecutorService executorService) {
    this.executorService = executorService;
}
```
[Slack](https://ibm-cloud.slack.com/archives/C31BU3STD/p1637257095052200?thread_ts=1637254447.043600&cid=C31BU3STD)

## Service Components

Use a `@Component` rather than a .bnd file entry and there is no need
to have the service.vendor field

[slack](https://ibm-cloud.slack.com/archives/C31DW78RG/p1633010438267800)


## Configurable Components

[See](https://docs.osgi.org/specification/osgi.cmpn/8.0.0/service.component.html#service.component-target.property)

If your component is configurable then the target filter for the reference can be configured with configuration admin.  For example if you gave your reference a name @Reference(name="example1") and your component PID is mypid then in the server.xml it could be configured like:
```<mypid example1.target="(some.property=select.this.one)" />``` 
[Slack](https://ibm-cloud.slack.com/archives/C6K9D2D6J/p1646837821492749?thread_ts=1646836825.538019&cid=C6K9D2D6J)


## Lazy Service Instantiation
[Slack](https://ibm-cloud.slack.com/archives/C31DW78RG/p1643735924380799?thread_ts=1643731974.021859&cid=C31DW78RG)
The most simple is always to get directly injected with the service object implementation with a simple @Reference.  Only after you prove that such a simple reference contributes to a performance issue should you consider using AtomicServiceReference to try to have lazy service instantiation.

## Inheritance and References

Keep Java types for references as simple as possible:
[Slack](https://ibm-cloud.slack.com/archives/C31DW78RG/p1592915490055600?thread_ts=1592913966.053400&cid=C31DW78RG)

##  Use service events to count the available services to be event based instead of polling.

[Slack](https://ibm-cloud.slack.com/archives/C31GEJTQD/p1662994191572449)
[Code](https://github.com/KeenanMcCarthy/open-liberty/commit/0fb8368ca827334b3404ef9a939c85f0350f48f9)

## Extra packages
[Slack](https://ibm-cloud.slack.com/archives/C30NGTBFS/p1658845815739269?thread_ts=1658844052.171179&cid=C30NGTBFS)
Liberty does not let Equinox calculate the system packages.  Instead it has all these system-packages properties files that list the packages. See dev/com.ibm.ws.kernel.boot/resources/OSGI-OPT/websphere/system-packages_1.6.0.properties  If you are having issues related to this you could always set org.osgi.framework.system.packages.extra to the java.* packages in your environment in the bootstrap.properties file.

## Clean Start
[Slack](https://ibm-cloud.slack.com/archives/C31DW78RG/p1651003545736559)[Issue](https://github.com/OpenLiberty/open-liberty/issues/20931)
Setting the osgi spec'ed property org.osgi.framework.storage.clean=onFirstInit in the bootstrap.properties.  

## Debug Metatype Issues
[Slack](https://ibm-cloud.slack.com/archives/C31HKDGP4/p1584979210009900?thread_ts=1584978716.008600&cid=C31HKDGP4)
```
OSGI debug options to resolve weird case where the bundle metatype is not found
org.eclipse.osgi/debug=true
org.eclipse.osgi/debug/bundleFile=true
org.eclipse.osgi/debug/cachedmanifest=true

bootstrap.properties is used to have these by setting osgi.debug=<the above>
```
