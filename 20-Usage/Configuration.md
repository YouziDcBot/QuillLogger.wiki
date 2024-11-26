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

- `format`: The format of the log messages.
- `level`: An object defining different log levels and their configurations.
  - `color`: The color of the log message.
  - `use`: The console method to use (e.g., `log`, `info`, `error`, `debug`).
  - `format`: The format of the log message for this level.
  - `prefix`: The prefix for the log message.
  - `files`: Configuration for file logging.
    - `name`: The name format for the log files.
    - `logDirectory`: The directory where log files will be stored.
- `files`: General file logging configuration.
  - `logDirectory`: The directory where log files will be stored.
  - `logName`: The name format for the log files.
  - `bufferSize`: The size of the buffer before flushing to the file.
  - `flushInterval`: The interval (in milliseconds) to flush the buffer to the file.
  - `maxFileSize`: The maximum size (in KB) of a log file before it is rotated.
  - `retentionDays`: The number of days to retain log files before they are deleted.
