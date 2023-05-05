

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
