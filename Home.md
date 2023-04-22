# Go初级手册

## 新建项目基础操作

- 生成go.mod文件：go mod init example.com/package
- 生成go.sum文件：go mod verify
- 更新go.sum：go mod tidy
- 添加第三方依赖：go mod edit -require example.com/package/module@v1.2.3
