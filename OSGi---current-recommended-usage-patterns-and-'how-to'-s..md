

## Getting hold of mandatory static references

For mandatory static references the preferred way to inject is to use constructor injection:
```private final ExecutorService executorService;
@Activate
public NettyFrameworkImpl(@Reference ExecutorService executorService) {
    this.executorService = executorService;
}
```
