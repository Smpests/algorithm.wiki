## Go初级手册

### 常用命令

- 生成go.mod文件：go mod init example.com/package
- 生成go.sum文件：go mod verify
- 更新go.sum：go mod tidy
- 添加第三方依赖：go mod edit -require example.com/package/module@v1.2.3

### 基础知识

- 文件命名：小写字母，单词之间用_符号分隔
- 函数和变量命名：驼峰式，私有属性、函数使用小写开头，公开的则使用大写开头
- 反引号：`xxx`，反引号内的内容不会被转义，通常用于正则表达式，结构体字段和json键之间的绑定
- ...符号：
  > 用于函数func m(...string)接受任意个数string类型参数

  > 用于slice，例如append(sliceA, sliceB...)等同于将sliceB中的元素一个个写入append

- 泛型：[参考代码](https://github.com/Smpests/algorithm/blob/main/go/common/sort.go)
  > 在内置sort包中实现的泛型是基于interface的，为可排序的内置类型为基础类型重新定义新类型实现统一的接口。

### 常见操作

- json序列化和反序列化：
  
```
import "encoding/json"

// json标记（tag）只在JSON格式转换时使用，不影响结构体正常使用
type Person struct {
    Name    string `json:"name"`
    Age     int    `json:"age"`
    // omitempty选项来指定Address字段在转换为JSON格式时，如果其值为空，则不包含在JSON中
    Address string `json:"address,omitempty"`
}

p := Person{Name: "Alice", Age: 30, Address: "123 Main St."}
// 转为json
data, err := json.Marshal(p)
// json转Person
var alice Person
err = json.Unmarshal(data, &alice)
```
- 按匿名函数排序
```
sort.Slice(slice, func(i, j int) bool {})
```
- 按倒序排序
```
// Reverse源码实际上是覆盖了sort.Interface默认的Less函数（见下方sort.Ints的解读），取相反
sort.Sort(sort.Reverse(slice sort.Interface))
```

### 测试

- 测试文件命名：被测试的文件名_test.go
- 测试函数命名：单元测试TestXxx，Xxx是被测试的函数名称，首字母大写，基准测试BenchmarkXxx
- 测试依赖包：[testing](https://pkg.go.dev/testing)以及[github.com/stretchr/testify](https://pkg.go.dev/github.com/stretchr/testify/assert)
- 单元测试/基准测试：单元测试使用*testing.T，基准测试(性能)使用*testing.B(B指Benchmark)，[参考代码](https://github.com/Smpests/algorithm/blob/main/go/common/sort_test.go)
- 执行测试（自动查找执行目录下test文件）：go test
- 测试指定文件或函数：go test <文件路径/文件名> -run <测试函数名>

## 源码解读

### sort.Ints(data []int)

- 参数：接收一个slice of int，其它数据类型（float等）供参考
- 数据转换：会将slice of int转为IntSlice类型，IntSlic实现了sort内的Interface接口
- sort.Interface：有三个方法
  > Len()，获取slice长度

  > Less(i, j int) bool，索引i是否比索引j处值小，返回bool值

  > Swap(i, j int), 交换索引i和索引j的值
- 大致思路：混合排序，当一个partition（快排选择pivot基准值后分成的左右两个子数组）的长度不超过某个阈值时(go1.20中是12)，使用插入排序排列；记录每次拆分得到的两个子数组不平衡（长度相差较大即不平衡）的次数，次数超过一定限制则不再使用快速排序，转换为堆排序（确保最差情况也是O(nlogn)的复杂度）；同时每次不平衡，会随机交换数组中的几个数再选择基准值。总的来说，pdqsort()的目标是每次选择pivot（基准值）时尽可能选到距离中位数最近的值，如果尝试一定次数后都无法做到，则选择其它排序方式。
- 参考链接：https://zhuanlan.zhihu.com/p/506017637
- 源码链接：[pdqsort(data Interface, a, b, limit int)](https://github.com/golang/go/blob/master/src/sort/zsortinterface.go)