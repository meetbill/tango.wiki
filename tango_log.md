
> https://github.com/godaily/news/blob/aed6c201077fc71df43811c183acd43921bdc9b0/main.go
```
    import "github.com/lunny/log"
    ...
    w := log.NewFileWriter()
    log.Std.SetOutput(w)
    log.Std.SetOutputLevel(log.Lall)
    t := tango.Classic(log.Std)
```
> https://github.com/lunny/tango/blob/2ae1713a23ea3859d52129a46f0fd92fc9145876/logger_test.go
保存到按时间分隔的文件

```
    import "github.com/lunny/log"
    ...
    w := log.NewFileWriter(log.FileOptions{
        Dir:    "./logs/",
        ByType: log.ByDay,
    })
    log.Std.SetOutput(w)
    log.Std.SetOutputLevel(log.Lall)
    t := tango.Classic(log.Std)
```