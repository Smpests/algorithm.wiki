## Go初级手册

### 基础操作

- 生成go.mod文件：go mod init example.com/package
- 生成go.sum文件：go mod verify
- 更新go.sum：go mod tidy
- 添加第三方依赖：go mod edit -require example.com/package/module@v1.2.3

### 测试

- 测试依赖包：[testing](https://pkg.go.dev/testing)以及[github.com/stretchr/testify](https://pkg.go.dev/github.com/stretchr/testify/assert)
- 测试参考代码：单元测试使用*testing.T，基准测试(性能)使用*testing.B(B指Benchmark)