
#### Usage Example / 使用範例

```typescript
const q = new QuillLog(/** Your setting here */);
q.log("Log", "hello world");


// log

q.log("Log", "This is an informational message.");
q.log("Error", "This is an error message.");
// q.log('Debug', "This will throw an error because 'Debug' is not defined.");

q.log("Log", "這是一條信息消息");
q.log("Error", "這是一條錯誤消息");
// q.log('Debug', "這會拋出錯誤，因為'Debug'沒有定義");
```

