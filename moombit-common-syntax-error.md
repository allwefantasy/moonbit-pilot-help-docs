# MoonBit 语法规则 - 避免常见错误

## 1. 函数定义和错误处理

### ❌ 错误写法
```moonbit
// 错误：使用过时的 ! 操作符语法
pub fn function()! -> Type
pub fn function() -> Type!

// 错误：使用 try/catch 块
try {
  function()
} catch {
  // 处理错误
}
```

### ✅ 正确写法
```moonbit
// 正确：使用 raise 关键字声明可能抛出异常的函数
pub fn function() -> Type raise String

// 正确：使用 Result 类型或 Option 类型进行错误处理
pub fn function() -> Result[Type, String]
pub fn function() -> Type?

// 正确：直接使用 raise 语句
if error_condition {
  raise "Error message"
}
```

## 2. 带标签参数和默认参数

### ❌ 错误写法
```moonbit
// 错误：标签放在参数名前面
pub fn function(~parameter : Type) -> ReturnType
```

### ✅ 正确写法
```moonbit
// 正确：标签放在参数名后面
pub fn function(parameter~ : Type) -> ReturnType
```

## 3. 结构体关联函数 vs 常量

### ❌ 错误写法
```moonbit
// 错误：使用 let 定义结构体关联常量
pub let IPv4::localhost : IPv4
```

### ✅ 正确写法
```moonbit
// 正确：使用函数定义结构体关联方法
pub fn IPv4::localhost() -> IPv4
```

## 4. 循环中的元组解构

### ❌ 错误写法
```moonbit
// 错误：在 for 循环声明中直接解构元组
for (input, expected) in examples {
  // ...
}
```

### ✅ 正确写法
```moonbit
// 正确：在循环体内解构元组
for example in examples {
  let (input, expected) = example
  // ...
}
```

## 5. 结构体定义和继承

### ❌ 错误写法
```moonbit
// 错误：不正确的 derive 语法
pub struct Type {
  field : FieldType
} derive Show, Eq, Compare  // 缺少括号
```

### ✅ 正确写法
```moonbit
// 正确：使用括号包围 derive 特征
pub struct Type {
  field : FieldType
} derive(Show, Eq, Compare)
```

## 6. 模式匹配语法

### ❌ 错误写法
```moonbit
// 错误：使用不当的 match 语法
match value:
  Some(x) => x
  None => default
```

### ✅ 正确写法
```moonbit
// 正确：使用花括号和 => 箭头
match value {
  Some(x) => x
  None => default
}
```

## 7. Option 和 Result 类型

### ❌ 错误写法
```moonbit
// 错误：不正确的可选类型语法
pub fn function() -> Option<Type>
pub fn function() -> Result<Type, Error>
```

### ✅ 正确写法
```moonbit
// 正确：使用 ? 表示 Option 类型，[] 表示类型参数
pub fn function() -> Type?
pub fn function() -> Result[Type, String]
```

## 8. 字符串插值

### ❌ 错误写法
```moonbit
// 错误：使用 ${} 或其他语法
let message = "Value: ${value}"
let message = "Value: " + value.to_string()
```

### ✅ 正确写法
```moonbit
// 正确：使用 \{} 进行字符串插值
let message = "Value: \{value}"
```

## 9. 模块引用

### ❌ 错误写法
```moonbit
// 错误：使用点号引用模块
import lib.function
lib.function()
```

### ✅ 正确写法
```moonbit
// 正确：使用 @ 符号引用模块
@lib.function()
```

## 10. 结构体字面量

### ❌ 错误写法
```moonbit
// 错误：不正确的结构体创建语法
let instance = Type { field: value }
let instance = Type(field: value)
```

### ✅ 正确写法
```moonbit
// 正确：使用双冒号和花括号，末尾逗号可选
let instance = Type::{ field: value }
let instance = Type::{ field, }  // 字段名与变量名相同时的简写
```

## 11. 文档注释

### ❌ 错误写法
```moonbit
// 错误：使用其他文档注释格式
/** Documentation */
/// Documentation
// Documentation
```

### ✅ 正确写法
```moonbit
// 正确：使用 ///| 或 /// 格式
///| 函数描述
/// 更详细的描述
pub fn function() -> Type
```

## 12. 枚举定义

### ❌ 错误写法
```moonbit
// 错误：不正确的枚举语法
pub enum Type {
  Variant1,
  Variant2(Type),
}
```

### ✅ 正确写法
```moonbit
// 正确：枚举变体不需要逗号分隔
pub enum Type {
  Variant1
  Variant2(Type)
} derive(Show, Eq, Compare)
```

## 13. 异步函数语法

### ❌ 错误写法
```moonbit
// 错误：async 关键字位置不正确
pub fn process_commands() async {
  // ...
}

fn() async {
  // ...
}

// 错误：使用 await 关键字调用异步函数
let timestamp = await get_current_timestamp()
let result = await async_operation()
```

### ✅ 正确写法
```moonbit
// 正确：async 关键字应该在 fn 前面
pub async fn process_commands() {
  // ...
}

async fn() {
  // ...
}

// 正确：直接调用异步函数，不需要 await 关键字
let timestamp = get_current_timestamp()
let result = async_operation()
```

## 14. 索引循环 vs 元组解构循环

### ❌ 错误写法
```moonbit
// 错误：在循环中直接解构复杂数据结构可能导致问题
for (cmd, args) in commands {
  // 处理命令
}

// 错误：在 for 循环中使用复杂的元组操作
for (key, value) in map.entries() {
  // ...
}
```

### ✅ 正确写法
```moonbit
// 正确：使用索引循环访问数组元素
for i = 0; i < commands.length(); i = i + 1 {
  let (cmd, args) = commands[i]
  // 处理命令
}

// 正确：简单的元组解构在循环体内进行
for item in items {
  let (key, value) = item
  // ...
}
```

## 15. try-catch 块的正确使用

### ❌ 错误写法
```moonbit
// 错误：try-catch 块在函数外部或作用域不当
try {
  some_operation()
} catch {
  handle_error()
}

// 错误：try-catch 语法不正确
try {
  risky_operation()!
} catch e {
  println("Error: \{e}")
}
```

### ✅ 正确写法
```moonbit
// 正确：在函数内使用 try-catch，使用正确的异常处理
pub fn process_data() {
  try {
    risky_operation()
  } catch {
    err => {
      println("Error occurred: \{err}")
      // 错误处理逻辑
    }
  }
}

// 更推荐：使用 Result 类型进行错误处理
pub fn safe_process() -> Result[Unit, String] {
  match risky_operation() {
    Ok(_) => Ok(())
    Err(e) => Err("Processing failed: \{e}")
  }
}
```

## 16. 函数作用域和语句组织

### ❌ 错误写法
```moonbit
// 错误：语句在函数外部
let global_var = "value"
println("This is outside function")

pub fn some_function() {
  // ...
}

// 错误：裸露的表达式
process_command()
```

### ✅ 正确写法
```moonbit
// 正确：所有可执行语句都在函数内
pub fn main() {
  let local_var = "value"
  println("This is inside function")
  process_command()
}

pub fn some_function() {
  // 函数实现
}

// 正确：模块级别只能有类型定义、函数定义等
pub struct MyStruct {
  field : String
}
```

## 17. 数组和集合操作

### ❌ 错误写法
```moonbit
// 错误：使用不存在的方法
let arr = [1, 2, 3]
let len = arr.size()  // 方法名错误

// 错误：数组索引语法
let first = arr.get(0)
```

### ✅ 正确写法
```moonbit
// 正确：使用正确的数组方法
let arr = [1, 2, 3]
let len = arr.length()

// 正确：使用数组索引语法
let first = arr[0]

// 正确：安全的数组访问
match arr.get(0) {
  Some(value) => println("First: \{value}")
  None => println("Array is empty")
}
```

## 总结

- 使用 `raise` 关键字而不是 `!` 操作符来处理错误
- 标签参数格式：`parameter~` 而不是 `~parameter`
- 结构体关联方法用 `fn`，不用 `let`
- 循环中的元组解构在循环体内进行
- `derive` 需要用括号包围特征列表
- 字符串插值使用 `\{}`
- 模块引用使用 `@`
- Option 类型使用 `?`，Result 类型使用 `[]`
- **异步函数**：`async fn()` 而不是 `fn() async`
- **异步调用**：直接调用异步函数，不需要 `await` 关键字
- **复杂循环**：使用索引循环而不是在 for 中直接解构
- **异常处理**：try-catch 块需要在正确的函数作用域内
- **作用域管理**：所有可执行语句都必须在函数内
- **数组操作**：使用 `length()` 方法和 `[]` 索引语法