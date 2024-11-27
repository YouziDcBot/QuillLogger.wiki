### Configuration / 設定

To configure QuillLogger, you can create a configuration object with various options. Below is an example configuration:

```typescript
const q = new QuillLog({
    format: "[{{prefix.gray}}] {{level}} {{date.gray:HH:mm:ss}}: {{msg}}",
    level: {
        Log: {
            color: "white",
            use: 'log',
            format: "[{{prefix.blue.underline.bold}}] {{date.gray.underline.bold:MM/DD HH:mm:ss}} {{msg.white}}",
            prefix: "LOG-INFO",
        },
        Info: {
            color: "white",
            use: 'info',
            format: "[{{prefix.blue.underline.bold}}] {{date.gray.underline.bold:MM/DD HH:mm:ss}} {{msg.white}}",
            prefix: "INFO",
            files: { 
                name: "info {{date:YYYY-MM-DD}}.log",
                logDirectory: "./logs/info"
            }
        },
        Error: {
            color: 'red',
            use: 'error',
            prefix: '[ERROR]',
            format: "{{prefix.bold}} {{date:HH:mm:ss}} {{msg}}"
        },
        Debug: {
            color: 'cyan',
            use: 'debug',
            prefix: '[DEBUG]',
            format: "{{prefix.bold}} {{date:HH:mm:ss}} {{msg}}"
        }
    },
    files: { 
        logDirectory: "./logs",
        logName: "{{date:YYYY-MM-DD}}.log",
        bufferSize: 100,
        flushInterval: 1000,
        maxFileSize: 1000,
        retentionDays: 10
    }
});
```

#### Configuration Options / 設定選項

- `format`: The format of the log messages. / 日誌消息的格式。
- `level`: An object defining different log levels and their configurations. / 定義不同日誌級別及其配置的對象。
    - `color`: The color of the log message. / 日誌消息的顏色。
    - `use`: The console method to use (e.g., `log`, `info`, `error`, `debug`). / 使用的控制台方法（例如，`log`，`info`，`error`，`debug`）。
    - `format`: The format of the log message for this level. / 此級別的日誌消息格式。
    - `prefix`: The prefix for the log message. / 日誌消息的前綴。
    - `files`: Configuration for file logging. / 文件日誌的配置。
        - `name`: The name format for the log files. / 日誌文件的名稱格式。
        - `logDirectory`: The directory where log files will be stored. / 存儲日誌文件的目錄。
- `files`: General file logging configuration. / 一般文件日誌配置。
    - `logDirectory`: The directory where log files will be stored. / 存儲日誌文件的目錄。
    - `logName`: The name format for the log files. / 日誌文件的名稱格式。
    - `bufferSize`: The size of the buffer before flushing to the file. / 刷新到文件之前的緩衝區大小。
    - `flushInterval`: The interval (in milliseconds) to flush the buffer to the file. / 刷新緩衝區到文件的間隔時間（毫秒）。
    - `maxFileSize`: The maximum size (in KB) of a log file before it is rotated. / 日誌文件在旋轉之前的最大大小（KB）。
    - `retentionDays`: The number of days to retain log files before they are deleted. / 日誌文件在刪除之前的保留天數。
