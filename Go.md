## Go初级手册

### 基础操作

- 生成go.mod文件：go mod init example.com/package
- 生成go.sum文件：go mod verify
- 更新go.sum：go mod tidy
- 添加第三方依赖：go mod edit -require example.com/package/module@v1.2.3

### 基础知识

- 文件命名：小写字母，单词之间用_符号分隔
- 函数和变量命名：驼峰式，私有属性、函数使用小写开头，公开的则使用大写开头

### 测试

- 测试文件命名：被测试的文件名_test.go
- 测试函数命名：单元测试TestXxx，Xxx是被测试的函数名称，首字母大写，基准测试BenchmarkXxx
- 测试依赖包：[testing](https://pkg.go.dev/testing)以及[github.com/stretchr/testify](https://pkg.go.dev/github.com/stretchr/testify/assert)
- 测试参考代码：单元测试使用*testing.T，基准测试(性能)使用*testing.B(B指Benchmark)
- 执行测试（自动查找执行目录下test文件）：go test
- 测试指定文件或函数：go test <文件路径/文件名> -run <测试函数名>