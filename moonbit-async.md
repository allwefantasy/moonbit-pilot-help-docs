# MoonBit 异步编程指南

本指南详细介绍了 MoonBit 异步编程库的使用方法，包括异步语法、文件系统操作和进程管理等功能。

## 目录
- [1. 异步语法基础](#1-异步语法基础)
  - [1.1 事件循环 (Event Loop)](#11-事件循环-event-loop)
  - [1.2 根任务组 (Root Task Group)](#12-根任务组-root-task-group)
  - [1.3 异步函数定义](#13-异步函数定义)
  - [1.4 基础异步操作](#14-基础异步操作)
- [2. 任务组和结构化并发](#2-任务组和结构化并发)
  - [2.1 TaskGroup 概念](#21-taskgroup-概念)
  - [2.2 任务组的类型](#22-任务组的类型)
  - [2.3 创建任务组](#23-创建任务组)
  - [2.4 生成后台任务](#24-生成后台任务)
  - [2.5 任务选项参数](#25-任务选项参数)
  - [2.6 任务取消](#26-任务取消)
  - [2.7 defer 和清理操作](#27-defer-和清理操作)
  - [2.8 强制返回](#28-强制返回)
- [3. 定时器和超时控制](#3-定时器和超时控制)
- [4. 错误处理和重试机制](#4-错误处理和重试机制)
- [5. 文件系统操作](#5-文件系统操作)
- [6. IO操作](#6-io操作)
- [7. 进程管理](#7-进程管理)
- [8. 命令行参数处理](#8-命令行参数处理)
  - [8.1 获取命令行参数](#81-获取命令行参数)
  - [8.2 参数模式匹配](#82-参数模式匹配)
  - [8.3 实用参数处理模式](#83-实用参数处理模式)
  - [8.4 Cat 工具示例](#84-cat-工具示例)
  - [8.5 HTTP 文件服务器参数处理](#85-http-文件服务器参数处理)
  - [8.6 复杂参数解析示例](#86-复杂参数解析示例)
  - [8.7 最佳实践](#87-最佳实践)
- [9. 实际应用示例](#9-实际应用示例)
  - [9.1 Cat 工具实现](#91-cat-工具实现)
  - [9.2 TCP Echo 服务器](#92-tcp-echo-服务器)
  - [9.3 HTTP 文件服务器](#93-http-文件服务器)

## 1. 异步语法基础

### 1.1 事件循环 (Event Loop)

异步编程的核心是事件循环。所有异步操作都必须在事件循环内运行：

```moonbit
fn main {
  @async.with_event_loop(fn(root_task_group) {
    // 所有异步代码都在这里执行
    println("Hello, Async World!")
  })
}
```

**要点：**
- `with_event_loop` 创建并启动事件循环
- 同时会自动创建一个根任务组 (root task group)
- 程序中只能有一个事件循环运行

### 1.2 根任务组 (Root Task Group)

`with_event_loop` 不仅创建事件循环，还会自动创建一个根任务组并将其作为参数传递给回调函数。实际上，`with_event_loop(f)` 内部执行的是 `with_task_group(f)`。

**根任务组的特点：**
- 自动创建，无需手动调用 `with_task_group`
- 类型为 `TaskGroup[Unit]`，即返回值类型为 `Unit`
- 程序会等待根任务组中的所有任务完成后才退出
- 如果根任务组中任何任务失败，整个程序将失败

**使用根任务组：**
```moonbit
fn main {
  @async.with_event_loop(fn(root) {
    // root 是根任务组，类型为 TaskGroup[Unit]
    
    // 生成后台任务
    root.spawn_bg(fn() {
      @async.sleep(1000)
      println("后台任务完成")
    })
    
    // 生成有返回值的任务
    let task = root.spawn(fn() {
      @async.sleep(500)
      "任务结果"
    })
    
    let result = task.wait()
    println("收到结果: \{result}")
    
    // 主任务的工作
    @async.sleep(200)
    println("主任务完成")
  })
}
```

**根任务组 vs 普通任务组：**
```moonbit
// 方式1：使用根任务组 (推荐)
@async.with_event_loop(fn(root) {
  root.spawn_bg(fn() { 
    println("使用根任务组") 
  })
})

// 方式2：在事件循环内创建嵌套任务组
@async.with_event_loop(fn(root) {
  @async.with_task_group(fn(group) {
    group.spawn_bg(fn() { 
      println("嵌套任务组") 
    })
    "任务组返回值"
  }) |> println
})
```

**根任务组的错误处理：**
```moonbit
fn main {
  let result = try? @async.with_event_loop(fn(root) {
    root.spawn_bg(fn() {
      @async.sleep(100)
      raise SomeError  // 这会导致整个程序失败
    })
    
    @async.sleep(500)
    println("这行代码不会执行")
  })
  
  match result {
    Ok(_) => println("程序成功完成")
    Err(e) => println("程序失败: \{e}")
  }
}
```

**允许失败的任务：**
```moonbit
@async.with_event_loop(fn(root) {
  // 允许失败的任务不会影响整个程序
  root.spawn_bg(allow_failure=true, fn() {
    raise SomeError  // 不影响程序继续运行
  })
  
  @async.sleep(100)
  println("程序继续运行")
})
```

### 1.3 异步函数定义

异步函数使用 `async` 关键字定义：

```moonbit
async fn my_async_function() -> String raise {
  @async.sleep(100)  // 等待100毫秒
  "执行完成"
}
```

### 1.4 基础异步操作

#### sleep - 休眠
```moonbit
// 休眠指定毫秒数
@async.sleep(1000)  // 休眠1秒
```

#### pause - 让出执行权
```moonbit
// 让当前任务暂停，让其他任务有机会执行
@async.pause()
```

**示例：并发执行的任务**
```moonbit
@async.with_event_loop(fn(root) {
  root.spawn_bg(fn() {
    @async.sleep(20)
    println("任务 1, tick 1")
    @async.sleep(20)
    println("任务 1, tick 2")
    @async.sleep(20)
    println("任务 1, tick 3")
  })
  
  root.spawn_bg(fn() {
    @async.sleep(30)
    println("任务 2, tick 1")
    @async.sleep(20)
    println("任务 2, tick 2")
    @async.sleep(20)
    println("任务 2, tick 3")
  })
})

// 输出：
// 任务 1, tick 1
// 任务 2, tick 1
// 任务 1, tick 2
// 任务 2, tick 2
// 任务 1, tick 3
// 任务 2, tick 3
```

## 2. 任务组和结构化并发

### 2.1 TaskGroup 概念

TaskGroup 实现了结构化并发模式：
- 父任务组等待所有子任务完成后才结束
- 任何子任务出错会导致整个任务组失败
- 错误发生时会自动取消其他正在运行的任务

### 2.2 任务组的类型

#### 根任务组 (Root Task Group)
- 由 `with_event_loop` 自动创建
- 类型固定为 `TaskGroup[Unit]`
- 直接使用，最常见的使用方式

```moonbit
@async.with_event_loop(fn(root) {
  // root 就是根任务组
  root.spawn_bg(fn() {
    println("在根任务组中运行")
  })
})
```

#### 嵌套任务组 (Nested Task Group)  
- 通过 `with_task_group` 手动创建
- 可以自定义返回值类型
- 用于更复杂的结构化并发场景

```moonbit
@async.with_event_loop(fn(root) {
  let result = @async.with_task_group(fn(group) {
    // group 是嵌套任务组，类型为 TaskGroup[String]
    group.spawn_bg(fn() {
      println("在嵌套任务组中运行")
    })
    "任务组返回值"  // 返回 String 类型
  })
  println("任务组结果: \{result}")
})
```

### 2.3 创建任务组

#### 使用根任务组（推荐）
```moonbit
@async.with_event_loop(fn(root) {
  // 直接使用根任务组，简单直接
  root.spawn_bg(fn() {
    println("任务完成")
  })
})
```

#### 创建嵌套任务组
```moonbit
@async.with_task_group(fn(group) {
  // 在嵌套任务组中执行异步操作
  group.spawn_bg(fn() {
    println("嵌套任务")
  })
  "任务组的返回值"
})
```

**何时使用嵌套任务组：**
- 需要任务组有特定的返回值类型时
- 需要对一组相关任务进行独立的错误处理时
- 实现更复杂的并发控制逻辑时

### 2.4 生成后台任务

#### spawn_bg - 生成后台任务
```moonbit
group.spawn_bg(fn() {
  @async.sleep(1000)
  println("后台任务完成")
})
```

#### spawn - 生成带返回值的任务
```moonbit
let task = group.spawn(fn() {
  @async.sleep(500)
  42  // 返回值
})

let result = task.wait()  // 等待任务完成并获取结果
println("任务结果: \{result}")
```

### 2.5 任务选项参数

#### no_wait 参数
- `no_wait=false` (默认): 任务组等待此任务完成
- `no_wait=true`: 任务组不等待此任务，任务可能成为孤儿进程

#### allow_failure 参数  
- `allow_failure=false` (默认): 任务失败会导致整个任务组失败
- `allow_failure=true`: 任务失败不影响任务组

**示例：**
```moonbit
@async.with_event_loop(fn(root) {
  root.spawn_bg(allow_failure=true, fn() {
    @async.sleep(20)
    raise SomeError  // 不会影响主任务
  })
  
  @async.sleep(100)
  println("主任务继续执行")
})
```

### 2.6 任务取消

```moonbit
let task = group.spawn(fn() {
  @async.sleep(10000)
  "很长时间后完成"
})

// 取消任务
task.cancel()

// 尝试等待已取消的任务会抛出异常
try task.wait() catch { err => println("任务被取消: \{err}") }
```

### 2.7 defer 和清理操作

任务组支持 defer 块，用于清理资源：

```moonbit
@async.with_task_group(fn(group) {
  group.add_defer(fn() {
    println("清理资源")
    // 执行清理操作
  })
  
  // 主要逻辑
  some_operation()
})
```

### 2.8 强制返回

```moonbit
group.return_immediately(result_value)  // 强制任务组立即返回
```

## 3. 定时器和超时控制

### 3.1 with_timeout - 超时控制

```moonbit
@async.with_timeout(1000, fn() {
  // 必须在1000毫秒内完成的操作
  @async.sleep(500)
  println("操作完成")
})
```

**带错误的超时：**
```moonbit
@async.with_timeout(1000, error=TimeoutError, fn() {
  @async.sleep(2000)  // 会超时并抛出 TimeoutError
})
```

### 3.2 with_timeout_opt - 可选超时

```moonbit
let result = @async.with_timeout_opt(1000, fn() {
  @async.sleep(500)
  "成功完成"
})

match result {
  Some(value) => println("结果: \{value}")
  None => println("操作超时")
}
```

### 3.3 嵌套超时

内层超时会优先生效：

```moonbit
@async.with_timeout(50, fn() {       // 外层50ms超时
  @async.with_timeout(30, fn() {     // 内层30ms超时（优先）
    @async.sleep(2000)               // 会在30ms时被取消
  })
})
```

## 4. 错误处理和重试机制

### 4.1 防止取消保护

某些关键操作需要防止被取消中断：

```moonbit
@async.protect_from_cancel(fn() {
  // 这里的操作不会被取消中断
  // 常用于避免文件写入一半导致数据损坏
  file.write(critical_data)
})
```

### 4.2 重试机制

#### 立即重试
```moonbit
@async.retry(Immediate, fn() {
  // 失败时立即重试的操作
  unstable_operation()
})
```

#### 固定延迟重试
```moonbit
@async.retry(FixedDelay(1000), max_retry=3, fn() {
  // 失败后等待1000ms再重试，最多重试3次
  network_request()
})
```

#### 指数退避重试
```moonbit
@async.retry(
  ExponentialDelay(initial=100, factor=2.0, maximum=5000), 
  max_retry=5,
  fn() {
    // 初始延迟100ms，每次失败后延迟翻倍，最大不超过5000ms
    // 延迟序列：100ms, 200ms, 400ms, 800ms, 1600ms, 3200ms, 5000ms...
    unreliable_service_call()
  }
)
```

## 5. 文件系统操作

### 5.1 打开文件

```moonbit
// 只读模式打开文件
let file = @fs.open(b"path/to/file.txt", mode=ReadOnly)
defer file.close()

// 读写模式打开文件
let file = @fs.open(b"path/to/file.txt", mode=ReadWrite)

// 只写模式打开文件  
let file = @fs.open(b"path/to/file.txt", mode=WriteOnly)
```

**高级选项：**
```moonbit
let file = @fs.open(
  b"path/to/file.txt",
  mode=ReadWrite,
  sync=Full,           // 同步模式：NoSync, Data, Full
  append=true,         // 追加模式
  create=0o644,        // 如果不存在则创建，设置权限为0o644
  truncate=true        // 截断现有文件
)
```

### 5.2 创建文件

```moonbit
let file = @fs.create(
  b"new_file.txt", 
  permission=0o644,    // 文件权限
  sync=Full           // 同步模式
)
defer file.close()
```

### 5.3 文件读取

#### 基础读取
```moonbit
let buf = FixedArray::make(1024, b'0')
let bytes_read = file.read(buf)
println("读取了 \{bytes_read} 字节")
```

#### 读取指定长度
```moonbit
let buf = FixedArray::make(1024, b'0')
let bytes_read = file.read(buf, offset=100, max_len=500)
```

#### 读取全部内容
```moonbit
let content = file.read_all()
```

**完整示例：**
```moonbit
@async.with_event_loop(fn(_) {
  let file = @fs.open(b"config.json", mode=ReadOnly)
  defer file.close()
  
  let content = file.read_all()
  let content_str = ascii_to_string(content)
  println("文件内容: \{content_str}")
})
```

### 5.4 文件写入

```moonbit
let file = @fs.create(b"output.txt", permission=0o644)
defer file.close()

file.write(b"Hello, World!\n")
file.write(b"第二行内容\n")
```

### 5.5 文件操作

#### 文件定位
```moonbit
// 移动到文件开头
file.seek(0, mode=FromStart)

// 移动到文件末尾
file.seek(0, mode=FromEnd)

// 相对当前位置移动
file.seek(100, mode=Relative)

// 获取当前位置
let pos = file.curr_pos()

// 获取文件大小
let size = file.size()
```

#### 文件信息
```moonbit
match file.kind() {
  Regular => println("普通文件")
  Directory => println("目录")  
  SymLink => println("符号链接")
  Socket => println("套接字")
  Pipe => println("管道")
  _ => println("其他类型")
}
```

### 5.6 目录操作

```moonbit
// 打开目录
let dir_file = @fs.open(b"path/to/directory", mode=ReadOnly)
let dir = dir_file.as_dir()
defer dir.close()

// 读取目录内容
let files = dir.read_all()
for file in files {
  println("文件: \{ascii_to_string(file)}")
}
```

### 5.7 文件删除

```moonbit
@fs.remove(b"file_to_delete.txt")
```

**完整文件操作示例：**
```moonbit
@async.with_event_loop(fn(_) {
  // 创建文件并写入数据
  {
    let file = @fs.create(b"test_file.txt", permission=0o644, sync=Full)
    defer file.close()
    file.write(b"Hello, World!\n测试内容")
  }
  
  // 读取文件内容
  {
    let file = @fs.open(b"test_file.txt", mode=ReadOnly)
    defer file.close()
    
    let content = file.read_all()
    println("文件内容: \{ascii_to_string(content)}")
    
    println("文件大小: \{file.size()} 字节")
  }
  
  // 删除文件
  @fs.remove(b"test_file.txt")
})
```

## 6. IO操作

### 6.1 Reader Trait

Reader trait 提供了统一的读取接口：

```moonbit
// 基础读取
async fn read(Self, FixedArray[Byte], offset~: Int, max_len~: Int) -> Int raise

// 精确读取指定长度
async fn read_exactly(Self, len: Int) -> Bytes raise

// 读取全部内容  
async fn read_all(Self) -> Bytes raise
```

### 6.2 Writer Trait

Writer trait 提供了统一的写入接口：

```moonbit
// 单次写入
async fn write_once(Self, Bytes, offset~: Int, len~: Int) -> Int raise

// 完整写入
async fn write(Self, @bytes.View) -> Unit raise

// 从Reader写入
async fn write_reader(Self, &Reader) -> Unit raise
```

### 6.3 BufferedReader

BufferedReader 提供了缓冲读取功能：

```moonbit
let reader = @io.BufferedReader::new(file)

// 获取指定位置的字节
let byte = reader[100]

// 获取数据切片
let slice = reader[10:20]

// 查找数据
let index = reader.find(b"pattern")

// 丢弃指定长度的数据
reader.drop(50)

// 正常读取操作
let buf = FixedArray::make(1024, b'0')
let n = reader.read(buf)
```

**BufferedReader 示例：**
```moonbit
@async.with_event_loop(fn(_) {
  let file = @fs.open(b"large_file.txt", mode=ReadOnly) 
  defer file.close()
  
  let reader = @io.BufferedReader::new(file)
  
  // 查找特定模式
  let pattern_pos = reader.find(b"target_pattern")
  println("模式位置: \{pattern_pos}")
  
  // 跳过不需要的数据
  reader.drop(pattern_pos + 10)
  
  // 读取剩余数据
  let remaining = reader.read_all()
})
```

## 7. 进程管理

### 7.1 运行系统进程

基础用法：
```moonbit
let exit_code = @process.run(b"ls", [b"-la", b"/tmp"])
println("进程退出码: \{exit_code}")
```

### 7.2 环境变量

```moonbit
@process.run(
  b"env", 
  [],
  extra_env={
    b"MY_VAR": b"my_value",
    b"PATH": b"/custom/path"
  },
  inherit_env=true  // 继承当前进程的环境变量
)
```

### 7.3 重定向标准输入输出

```moonbit
@async.with_event_loop(fn(root) {
  let (read_from_cat, write_to_cat) = @pipe.pipe()
  let (read_from_us, write_to_us) = @pipe.pipe()
  
  // 启动cat进程
  root.spawn_bg(fn() {
    @process.run(
      b"cat", 
      [b"-"], 
      stdin=read_from_cat,    // cat从这个管道读取输入
      stdout=write_to_us      // cat向这个管道写入输出
    ) |> ignore
  })
  
  // 向cat写入数据
  root.spawn_bg(fn() {
    defer write_to_cat.close()
    write_to_cat.write(b"Hello, Cat!\n")
    write_to_cat.write(b"Second line\n")
  })
  
  // 从cat读取输出
  root.spawn_bg(fn() {
    defer read_from_us.close()
    let buf = FixedArray::make(1024, b'0')
    while read_from_us.read(buf) is n && n > 0 {
      let data = buf.unsafe_reinterpret_as_bytes()[0:n]
      println("收到: \{ascii_to_string(data)}")
    }
  })
})
```

### 7.4 孤儿进程

```moonbit
@process.run(
  b"long_running_service",
  [],
  orphan=true  // 如果当前任务被取消，不会终止子进程
)
```

**进程管理完整示例：**
```moonbit
fn ascii_to_string(ascii: @bytes.View) -> String {
  let builder = StringBuilder::new()
  for byte in ascii {
    builder.write_char(byte.to_int().unsafe_to_char())
  }
  builder.to_string()
}

@async.with_event_loop(fn(root) {
  // 创建管道用于进程通信
  let (stdout_read, stdout_write) = @pipe.pipe()
  defer stdout_read.close()
  
  // 启动ls命令
  root.spawn_bg(fn() {
    @process.run(
      b"ls", 
      [b"-la", b"src"], 
      stdout=stdout_write,
      extra_env={b"LANG": b"en_US.UTF-8"}
    ) |> ignore
  })
  
  // 读取命令输出
  let buf = FixedArray::make(4096, b'0')
  while stdout_read.read(buf) is n && n > 0 {
    let output = buf.unsafe_reinterpret_as_bytes()[0:n]
    println(ascii_to_string(output))
  }
})
```

## 8. 命令行参数处理

### 8.1 获取命令行参数

MoonBit 提供了 `@env.args()` 函数来获取命令行参数：

```moonbit
fn main {
  let args = @env.args()
  println("收到 \{args.length()} 个参数")
  for i, arg in args {
    println("参数 \{i}: \{arg}")
  }
}
```

**重要特点：**
- 返回类型为 `Array[String]`
- 第一个元素（索引 0）是程序名本身
- 从第二个元素开始才是实际的命令行参数
- 参数包含所有传递的字符串，包括选项和值

### 8.2 参数模式匹配

使用模式匹配可以优雅地处理不同数量的参数：

```moonbit
fn main {
  let args = @env.args()
  match args {
    [] => 
      // 理论上不会发生，因为至少有程序名
      println("没有参数")
    [program_name] => 
      println("程序: \{program_name}, 没有额外参数")
    [program_name, first_arg] => 
      println("程序: \{program_name}, 参数: \{first_arg}")
    [program_name, first_arg, second_arg] => 
      println("程序: \{program_name}, 参数1: \{first_arg}, 参数2: \{second_arg}")
    [program_name, ..rest_args] => 
      println("程序: \{program_name}, \{rest_args.length()} 个参数: \{rest_args}")
  }
}
```

### 8.3 实用参数处理模式

#### 忽略程序名
通常我们只关心实际参数，可以忽略程序名：

```moonbit
fn main {
  let args = @env.args()
  match args {
    [] | [_] => 
      // 没有参数或只有程序名
      println("使用方法: program <参数1> <参数2> ...")
    [_, ..actual_args] => 
      // actual_args 包含所有实际参数
      process_arguments(actual_args)
  }
}
```

#### 处理可选参数
```moonbit
fn main {
  let args = @env.args()
  match args {
    [] | [_] => 
      // 使用默认值
      run_with_default_config()
    [_, config_file] => 
      // 单个参数作为配置文件
      run_with_config(config_file)
    [_, config_file, output_dir] => 
      // 两个参数：配置文件和输出目录
      run_with_config_and_output(config_file, output_dir)
    [_, ..args] if args.length() > 2 => 
      println("错误：参数过多")
      show_usage()
  }
}
```

#### 混合固定参数和可变参数
```moonbit
fn main {
  let args = @env.args()
  match args {
    [] | [_] => 
      println("使用方法: program <命令> [文件...]")
    [_, command, ..files] => 
      match command {
        "list" => list_files(files)
        "process" => process_files(files)
        "help" => show_help()
        _ => println("未知命令: \{command}")
      }
  }
}
```

### 8.4 Cat 工具示例

以下是一个完整的 cat 工具实现，展示了命令行参数的实际应用：

```moonbit
fn String::to_ascii(str: String) -> Bytes {
  Bytes::makei(str.length(), i => str.unsafe_charcode_at(i).to_byte())
}

fn main {
  defer @pipe.reset_stdio()
  @async.with_event_loop(fn(_) {
    try {
      let args = @env.args()
      match args {
        [] | [_] => 
          // 没有参数，从标准输入读取
          @pipe.stdout.write_reader(@pipe.stdin)
        [_, ..files] =>
          // 处理文件列表
          for file in files {
            if file == "-" {
              // "-" 表示标准输入
              @pipe.stdout.write_reader(@pipe.stdin)
            } else {
              // 读取指定文件
              let file_handle = @fs.open(file.to_ascii(), mode=ReadOnly)
              defer file_handle.close()
              @pipe.stdout.write_reader(file_handle)
            }
          }
      }
    } catch {
      err => @pipe.stderr.write(err.to_string().to_ascii())
    }
  }) catch { _ => () }
}
```

**使用方式：**
```bash
# 从标准输入读取
./cat

# 读取单个文件
./cat file.txt

# 读取多个文件
./cat file1.txt file2.txt file3.txt

# 混合文件和标准输入
./cat file1.txt - file2.txt
```

### 8.5 HTTP 文件服务器参数处理

HTTP 文件服务器展示了如何处理可选参数：

```moonbit
fn main {
  let path = match @env.args() {
    [] | [_] => 
      // 没有指定路径，使用当前目录
      b"."
    [_, path, ..] => 
      // 使用第一个参数作为服务路径，忽略其余参数
      path.to_ascii()
  }
  
  @async.with_event_loop(fn(ctx) {
    server(ctx, path~, port=8000)
  }) catch {
    err => println("服务器终止: \{err}")
  }
}
```

**使用方式：**
```bash
# 服务当前目录
./http_server

# 服务指定目录
./http_server /path/to/files

# 多余参数被忽略
./http_server /path/to/files extra_arg ignored
```

### 8.6 复杂参数解析示例

对于更复杂的命令行工具，可以实现参数解析逻辑：

```moonbit
enum Command {
  Help
  Version
  Process(input: String, output?: String, verbose?: Bool)
  List(directory: String, recursive?: Bool)
}

fn parse_args(args: Array[String]) -> Command? {
  match args {
    [] | [_] => Some(Help)
    [_, "help"] | [_, "-h"] | [_, "--help"] => Some(Help)
    [_, "version"] | [_, "-v"] | [_, "--version"] => Some(Version)
    [_, "process", input] => Some(Process(input~, output=None, verbose=None))
    [_, "process", input, output] => Some(Process(input~, output=Some(output), verbose=None))
    [_, "list", dir] => Some(List(directory=dir, recursive=None))
    [_, "list", "-r", dir] | [_, "list", "--recursive", dir] => 
      Some(List(directory=dir, recursive=Some(true)))
    _ => None
  }
}

fn main {
  let args = @env.args()
  match parse_args(args) {
    Some(Help) => show_help()
    Some(Version) => println("Version 1.0.0")
    Some(Process(input~, output, verbose)) => 
      process_command(input, output, verbose)
    Some(List(directory~, recursive)) => 
      list_command(directory, recursive)
    None => {
      println("错误：无效的参数")
      show_help()
    }
  }
}
```

### 8.7 最佳实践

#### 1. 参数验证
```moonbit
fn validate_file_path(path: String) -> Bool {
  // 简单的路径验证
  path.length() > 0 && !path.contains('\0')
}

fn main {
  let args = @env.args()
  match args {
    [_, input_file] if validate_file_path(input_file) => 
      process_file(input_file)
    [_, invalid_path] => 
      println("错误：无效的文件路径: \{invalid_path}")
    _ => 
      show_usage()
  }
}
```

#### 2. 错误处理
```moonbit
fn main {
  let args = @env.args()
  let result = match args {
    [] | [_] => Err("缺少必需参数")
    [_, input] => Ok(input)
    _ => Err("参数过多")
  }
  
  match result {
    Ok(input) => process_input(input)
    Err(msg) => {
      println("错误: \{msg}")
      println("使用方法: program <输入文件>")
    }
  }
}
```

#### 3. 帮助信息
```moonbit
fn show_usage() {
  println("使用方法:")
  println("  program <命令> [选项] [参数]")
  println()
  println("命令:")
  println("  help     显示帮助信息")
  println("  version  显示版本信息")
  println("  process  处理文件")
  println("  list     列出目录内容")
  println()
  println("选项:")
  println("  -h, --help       显示帮助")
  println("  -v, --version    显示版本")
  println("  -r, --recursive  递归处理")
}
```

**总结：**
- 使用 `@env.args()` 获取命令行参数
- 利用模式匹配处理不同的参数组合
- 第一个参数始终是程序名，实际参数从第二个开始
- 合理验证和处理参数，提供清晰的错误信息
- 为复杂工具实现专门的参数解析函数

## 9. 实际应用示例

### 9.1 Cat 工具实现

```moonbit
fn String::to_ascii(str: String) -> Bytes {
  Bytes::makei(str.length(), i => str.unsafe_charcode_at(i).to_byte())
}

fn main {
  defer @pipe.reset_stdio()
  @async.with_event_loop(fn(_) {
    try {
      let args = @env.args()
      match args {
        [] | [_] => 
          // 没有参数，从标准输入读取
          @pipe.stdout.write_reader(@pipe.stdin)
        [_, ..files] =>
          // 处理文件参数
          for file in files {
            if file == "-" {
              @pipe.stdout.write_reader(@pipe.stdin)
            } else {
              let file_handle = @fs.open(file.to_ascii(), mode=ReadOnly)
              @pipe.stdout.write_reader(file_handle)
            }
          }
      }
    } catch {
      err => @pipe.stderr.write(err.to_string().to_ascii())
    }
  }) catch { _ => () }
}
```

### 9.2 TCP Echo 服务器

```moonbit
fn main {
  @async.with_event_loop(fn(root) {
    let listen_sock = @socket.TCP::new()
    defer listen_sock.close()
    
    listen_sock
      ..bind(@socket.Addr::parse("0.0.0.0:4200"))
      ..listen()
    
    println("Echo服务器启动在端口4200")
    
    for {
      let (conn, addr) = listen_sock.accept()
      println("新连接来自 \{addr}")
      
      // 为每个连接启动一个任务
      root.spawn_bg(fn() {
        defer {
          conn.close()
          println("连接已关闭")
        }
        
        let buf = FixedArray::make(1024, b'0')
        while conn.read(buf) is n && n > 0 {
          // 回显收到的数据
          let data = buf.unsafe_reinterpret_as_bytes()[0:n]
          conn.write(data)
        }
      })
    }
  }) catch {
    err => println("服务器错误: \{err}")
  }
}
```

### 9.3 HTTP 文件服务器

```moonbit
async fn serve_file(conn: @socket.TCP, file: @fs.File, path~: Bytes) -> Unit raise {
  let content_type: Bytes = match path {
    [.., ..".html"] => "text/html"
    [.., ..".css"] => "text/css"  
    [.., ..".js"] => "text/javascript"
    [.., ..".png"] => "image/png"
    [.., ..".jpg"] => "image/jpeg"
    _ => "application/octet-stream"
  }
  
  conn
    ..write(b"HTTP/1.1 200 OK\r\n")
    ..write(b"Transfer-Encoding: chunked\r\n")
    ..write(b"Content-Type: ")
    ..write(content_type)
    ..write(b"\r\n\r\n")
  
  // 分块传输文件内容
  let buf = FixedArray::make(1024, b'0')
  while file.read(buf) is n && n > 0 {
    conn
      ..write(n.to_string(radix=16).to_ascii())  // 块大小（16进制）
      ..write(b"\r\n")
      ..write(buf.unsafe_reinterpret_as_bytes()[:n])  // 块数据
      ..write(b"\r\n")
  }
  conn.write(b"0\r\n\r\n")  // 结束块
}

fn main {
  let path = match @env.args() {
    [] | [_] => b"."
    [_, path, ..] => path.to_ascii()
  }
  
  @async.with_event_loop(fn(ctx) {
    let listen_sock = @socket.TCP::new()
    defer listen_sock.close()
    listen_sock
      ..bind(@socket.Addr::parse("0.0.0.0:8000"))
      ..listen()
    
    println("HTTP文件服务器启动在端口8000")
    println("服务目录: \{ascii_to_string(path)}")
    
    for {
      let (conn, addr) = listen_sock.accept()
      println("新连接来自 \{addr}")
      
      ctx.spawn_bg(allow_failure=true, fn() {
        defer {
          println("关闭来自 \{addr} 的连接")
          conn.close()
        }
        
        let reader = @io.BufferedReader::new(conn)
        for {
          // 解析HTTP请求（简化版）
          let request_line = reader.find(b"\r\n")
          let request = reader[0:request_line]
          reader.drop(request_line + 2)
          
          // 假设请求格式: "GET /path HTTP/1.1"
          // 这里需要实际的HTTP解析逻辑
          
          let file_path = path + b"/index.html"  // 简化处理
          
          let file = @fs.open(file_path, mode=ReadOnly) catch {
            _ => {
              // 404响应
              conn.write(b"HTTP/1.1 404 Not Found\r\n\r\nFile not found")
              continue
            }
          }
          
          defer file.close()
          serve_file(conn, file, path~=file_path)
        }
      })
    }
  }) catch {
    err => println("服务器终止: \{err}")
  }
}
```

## 最佳实践

### 1. 资源管理
- 总是使用 `defer` 确保资源被正确释放
- 文件、网络连接等资源必须显式关闭

### 2. 错误处理
- 合理使用 `allow_failure` 参数控制错误传播
- 使用 `protect_from_cancel` 保护关键操作
- 考虑使用重试机制处理网络等不稳定操作

### 3. 性能优化
- 使用 `BufferedReader` 优化频繁的小读取操作
- 合理设置任务的 `no_wait` 参数
- 使用 `pause()` 在长时间计算中让出执行权

### 4. 结构化并发
- 利用任务组的结构化特性管理复杂的并发逻辑
- 避免创建孤儿任务，除非确实需要
- 使用超时机制避免任务无限等待

### 5. 调试建议
- 使用日志记录任务的生命周期
- 注意观察任务组的错误传播行为
- 测试各种异常情况下的资源清理

这个异步编程库提供了完整的结构化并发支持，结合文件系统、网络和进程管理功能，可以构建高性能的异步应用程序。关键是理解任务组的生命周期管理和错误传播机制。
