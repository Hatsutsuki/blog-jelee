---
title: "Go Notes"
created: "2026-12-26 19:52"
updated: "2026-12-27 19:10"
tags: ["Go", "Note"]
---

# Go Notes

> 基线：整理于 2026-11。语言特性以 Go 1.24 为可靠下限，更新的版本请以 [go.dev/doc/devel/release](https://go.dev/doc/devel/release) 为准。

## 1. 学习路径

沿用《学习笔记-快速深入学习新技术》的五步闭环：先明确需求 → 判断现有方案 → 学原理与最小语法 → 跑通 demo → 再补工程细节与陷阱。

练习目录：`C:\Software\Downloads\Myfiles\Documents\Notes\Go_Learning`。

## 2. 第一个程序

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, World!")
}
```

运行方式对比：

| 命令 | 作用 | 是否必须有 go.mod |
|---|---|---|
| `go run HelloWorld.go` | 编译并运行单个文件 | 否 |
| `go build HelloWorld.go` | 生成 `HelloWorld.exe`（Windows） | 否 |
| `go build -o myhello.exe hello.go` | 编译单个文件并指定可执行文件名 | 否 |
| `go run .` | 编译并运行当前包 | 是 |
| `go build .` | 构建当前包 | 是 |
| `go build -o bin\app.exe .` | 构建并指定输出路径 | 是 |

要点：单文件模式（命令里列出 `.go` 文件）不受模块限制；包模式（`.`、`./...`）从 Go 1.16 起必须在模块内。

### 2.1 执行流程分析

**方式一：先编译，再执行**

```text
.go 源文件 ──go build 编译──> 可执行文件（.exe / 无后缀）──运行──> 结果
```

**方式二：直接 `go run`**

```text
.go 源文件 ──go run（编译 + 运行一步完成）──> 结果
```

两种方式的区别：

1. 编译生成的可执行文件可以拷贝到**没有 Go 开发环境**的机器上直接运行。
2. `go run` 只是把编译和运行合成一步，本质仍是编译；换一台机器这样跑**必须有 Go 环境**，否则无法执行。
3. 编译时编译器会把程序依赖的库文件打包进可执行文件，所以可执行文件体积会明显变大。

对应到日常使用：想分发程序用 `go build`，只想验证代码用 `go run`。调试时 VSCode 的 F5 走的是 `go build` 生成临时可执行文件（`__debug_bin.exe`），退出后由 dlv 自动删除。

### 2.2 基础语法规则

- Go 严格区分大小写：`main` 和 `Main` 是两个不同的标识符。
- 编译器按行组织代码，一行一个语句；多条语句写在同一行需要分号。
- 定义但未使用的变量、导入但未使用的包都会导致编译失败：`declared and not used`、`imported and not used`。
- 多个文件可以都是 `package main`；但整个 main 包只能有一个 `func main()`。一个文件夹下两个普通 `.go` 文件都写 `func main()`，同时参与编译就会报错。
- 运算符两边习惯性各加一个空格，比如：`2 + 4 * 5`。
- 一行最长不超过 80 个字符，超过的请使用换行展示。

### 2.3 fmt 包

`fmt` 包中提供格式化、输出、输入的函数。

### 2.4 转义字符（escape char）

| 转义字符 | 含义 |
|---|---|
| `\t` | 一个制表位，实现对齐的功能 |
| `\n` | 换行符 |
| `\\` | 一个 `\` |
| `\"` | 一个 `"` |
| `\r` | 一个回车 |

### 2.5 注释（comment）

- 行注释：`// 注释文字`，注释到行尾。
- 块注释（多行注释）：`/* 注释文字 */`。
- 块注释里不能嵌套块注释。

```go
// 行注释
/* 块注释
   可以写多行 */
```

### 2.6 代码格式化（gofmt）

| 命令 | 作用 |
|---|---|
| `gofmt -w .` | 格式化当前目录下的所有 Go 文件（直接改写） |
| `gofmt -l .` | 只列出没有格式化的文件，不改写 |
| `go fmt ./...` | 格式化当前模块所有包，并列出被改写的文件（常用简写） |

`gofmt` 不依赖 `go.mod`；`go fmt ./...` 需要在模块内运行。

### 2.7 变量声明

变量 = 变量名 + 值 + 数据类型。

变量如果没有赋初值，编译器会使用默认值，比如 `int` 默认值 0。

| 方式 | 写法 | 说明 |
|---|---|---|
| 指定类型 | `var i int` | 不赋值时使用默认值 |
| 类型推导 | `var num = 10.11` | 根据值自动判定类型 |
| 短声明 | `name := "tom"` | 省略 `var`，`:` 不能省略；左侧变量不能是已声明过的 |

`name := "tom"` 等价于 `var name string` + `name = "tom"`。

一次声明多个变量（任选一种）：

```go
var n1, n2, n3 int
var n1, name, n3 = 100, "tom", 888
n1, name, n3 := 100, "tom~", 888
```

全局变量：函数外部定义的变量就是全局变量，也可用 `var (...)` 分组一次声明：

```go
var (
    n3    = 300
    n4    = 900
    name2 = "mary"
)
```

### 2.8 整型的使用细节

- `fmt.Printf("%T", v)` 查看变量的数据类型。
- `unsafe.Sizeof(v)` 返回变量占用的字节数，需要 `import "unsafe"`。

```go
var n1 = 100
fmt.Printf("n1 的类型 %T\n", n1) // int

var n2 int64 = 10
fmt.Printf("n2 的类型 %T，占用字节数 %d\n", n2, unsafe.Sizeof(n2)) // int64 8
```

- 单引号表示一个字符，存的是它的 Unicode 码点（英文字母与 ASCII 相同），类型是 `rune`（即 `int32`），所以直接 `fmt.Println('a')` 会打印出对应的整数值 `97`。

## 3. 文件与包命名

硬性规则：

- 文件名必须以 `.go` 结尾。
- 以 `.` 或 `_` 开头的文件会被 go 工具忽略（如 `_ignore.go`）。
- `_test.go` 结尾的是测试文件。
- `_GOOS`、`_GOARCH`、`_GOOS_GOARCH` 后缀是构建约束，不是普通命名：`util_windows.go`、`util_amd64.go`、`util_windows_amd64.go` 只在对应平台参与编译。
- 同一目录下的 `.go` 文件必须属于同一个包（`_test` 包除外）。

建议：

- 全小写加下划线：`main.go`、`hello_world.go`、`user_service.go`。
- 文件名不影响包名，`HelloWrold.go` 也能编译，只是拼写建议改成 `HelloWorld.go`。
- 可执行程序用 `package main` 且必须有 `func main()`；库包名与目录名保持一致的惯例。

## 4. 模块（go.mod）

```bat
go mod init example/hello
go mod tidy
```

- Go 1.16 起默认开启 module 模式，`GOPATH` 工作流已过时。
- `go.mod` 记录模块路径、Go 版本与依赖版本；`go.sum` 记录校验和。

## 5. VSCode 调试

| 操作 | 行为 | 断点 |
|---|---|---|
| `F5` | 走 dlv（DAP），编译调试版本 | 有效 |
| `Ctrl+F5` | 不调试运行 | 无效 |
| 右键 Run Code | Code Runner 执行 `go run` | 无效 |
