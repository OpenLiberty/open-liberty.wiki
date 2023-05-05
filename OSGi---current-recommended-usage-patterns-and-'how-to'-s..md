

## Mandatory static references

For mandatory static references the preferred way to inject is to use constructor injection:
```private final ExecutorService executorService;
@Activate
public NettyFrameworkImpl(@Reference ExecutorService executorService) {
    this.executorService = executorService;
}
```

## Service Components

Use a `@Component` rather than a .bnd file entry and there is no need
to have the service.vendor field

[slack](https://ibm-cloud.slack.com/archives/C31DW78RG/p1633010438267800)


## Configurable Components

[See](https://docs.osgi.org/specification/osgi.cmpn/8.0.0/service.component.html#service.component-target.property)

If your component is configurable then the target filter for the reference can be configured with configuration admin.  For example if you gave your reference a name @Reference(name="example1") and your component PID is mypid then in the server.xml it could be configured like:
```<mypid example1.target="(some.property=select.this.one)" />``` 
[Slack](https://ibm-cloud.slack.com/archives/C6K9D2D6J/p1646837821492749?thread_ts=1646836825.538019&cid=C6K9D2D6J)