### QuillLogger Wiki

#### Overview / 概述
QuillLogger is a simple console logging program written in TypeScript. It is designed to provide an easy-to-use logging solution for developers, especially for Discord bot projects.

QuillLogger 是一個用 TypeScript 編寫的簡易控制台日誌程式，旨在為開發者提供一個易於使用的日誌解決方案，特別適用於 Discord 機器人項目。

---

#### Getting Started / 安裝與使用
1. Clone the repository: `git clone https://github.com/YouziDcBot/QuillLogger.git`
2. Navigate to the project directory: `cd QuillLogger`
3. Install dependencies: `npm install`

1. 克隆倉庫: `git clone https://github.com/YouziDcBot/QuillLogger.git`
2. 進入項目目錄: `cd QuillLogger`
3. 安裝依賴: `npm install`

---

#### Usage Example / 使用範例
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
q.log("Log", "hello world");


// log

q.log("Log", "This is an informational message.");
q.log("Error", "This is an error message.");
// q.log('Debug', "This will throw an error because 'Debug' is not defined.");

q.log("Log", "這是一條信息消息");
q.log("Error", "這是一條錯誤消息");
// q.log('Debug', "這會拋出錯誤，因為'Debug'沒有定義");
```

---

#### Contributing / 參與貢獻
Contributions are welcome! If you have any ideas or suggestions for improving this project, please feel free to submit a pull request.

歡迎通過提交問題或拉取請求來為該項目做出貢獻。

---

#### License / 授權
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.

此項目採用 MIT 許可證。更多詳情請參閱 [LICENSE](LICENSE) 文件。
