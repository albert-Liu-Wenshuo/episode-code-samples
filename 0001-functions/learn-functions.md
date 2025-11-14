# 0001 Functions 学习笔记（Swift 用法解析）

本文对应 `Functions.playground/Contents.swift`，从代码出发说明：用了哪些 Swift 语法、有什么巧妙之处、适用在哪些场景。

---

## 1. 基本函数定义与调用

```swift
func incr(_ x: Int) -> Int {
  return x + 1
}

func square(_ x: Int) -> Int {
  return x * x
}

incr(2)
square(incr(2))
```

- **语法要点**
  - `func incr(_ x: Int) -> Int`：定义函数，`_` 表示省略外部参数名，调用时使用 `incr(2)`。
  - `-> Int` 指定返回类型。
  - `square(incr(2))` 体现的是“数学式”的嵌套调用。
- **巧妙点**
  - 利用 `_` 让函数接口更像数学函数、调用更简洁（尤其只有一个参数时）。
- **适用场景**
  - 各种简单“值 → 值”的变换函数（数值/字符串/模型转换等），后续可以直接传给 `map` / `filter` 等高阶函数。

---

## 2. extension 给类型加方法：面向对象 + 链式调用

```swift
extension Int {
  func incr() -> Int {
    return self + 1
  }

  func square() -> Int {
    return self * self
  }
}

2.incr()
2.incr().square()
```

- **语法要点**
  - `extension Int { ... }`：给标准库 `Int` 扩展实例方法。
  - 方法内部用 `self` 访问当前值。
  - 调用使用面向对象风格：`2.incr()`、`2.incr().square()`，可以链式组合。
- **巧妙点**
  - 同一逻辑既可以写成“函数风格”（`incr(2)`），也可以写成“方法风格”（`2.incr()`），展示 Swift 同时支持函数式与面向对象两种表达方式。
  - 链式调用天然表现“流水线”：先 `incr` 再 `square`，代码读起来像自然语言。
- **适用场景**
  - 为标准库或第三方类型添加**领域特定操作**（如 `meters.toKilometers()`）。
  - 需要在业务代码中自然地描述一连串处理步骤时，用链式方法往往比嵌套函数更直观。

---

## 3. 自定义运算符 `|>`：Forward Application（前向应用）

```swift
precedencegroup ForwardApplication {
  associativity: left
}

infix operator |>: ForwardApplication

func |> <A, B>(x: A, f: (A) -> B) -> B {
  return f(x)
}

2 |> incr |> square
```

- **语法要点**
  - `precedencegroup` 定义新的运算符优先级组，`associativity: left` 表示左结合。
  - `infix operator |>: ForwardApplication` 声明一个中缀运算符并挂到该优先级组。
  - 泛型函数 `func |> <A, B>(x: A, f: (A) -> B) -> B`：
    - 参数 `x` 是任意类型 `A`；
    - 参数 `f` 是从 `A` 到 `B` 的函数；
    - 返回 `B`，内部实现就是 `f(x)`。
  - 左结合使得 `2 |> incr |> square` 等价于 `square(incr(2))`。
- **巧妙点**
  - 把“函数调用”写成“数据流向函数”的形式：`值 |> 函数`，让代码像管道一样从左到右阅读。
  - 利用泛型，`|>` 不限于 `Int`，可以作用于任意类型的数据和函数，实现**统一的流水线语法**。
- **适用场景**
  - 构建“管道式”数据处理：例如 `user |> validate |> normalize |> persist`。
  - 复杂表达式中减少括号嵌套、提升阅读顺序：逻辑顺序 = 代码阅读顺序。

---

## 4. 函数组合运算符 `>>>`

```swift
extension Int {
  func incrAndSquare() -> Int {
    return self.incr().square()
  }
}

precedencegroup ForwardComposition {
  higherThan: ForwardApplication
  associativity: left
}
infix operator >>>: ForwardComposition

func >>> <A, B, C>(_ f: @escaping (A) -> B, _ g: @escaping (B) -> C) -> ((A) -> C) {
  return { a in g(f(a)) }
}

2 |> incr >>> square
```

- **语法要点**
  - `incrAndSquare`：把两个已有方法封装到一个新方法中，是“面向对象风格”的组合。
  - `precedencegroup ForwardComposition { higherThan: ForwardApplication }`：
    - 设置 `>>>` 的优先级高于 `|>`，确保组合运算先于应用运算。
  - `func >>> <A, B, C>(...) -> ((A) -> C)`：
    - 接收 `f: (A) -> B` 和 `g: (B) -> C`；
    - 返回新函数 `(A) -> C`；
    - 使用 `@escaping`，因为返回的闭包会逃逸出函数作用域。
  - 表达式 `2 |> incr >>> square` 中，由于优先级设置，相当于：
    - `2 |> (incr >>> square)`；
    - 先组合出一个 `(Int) -> Int` 的新函数，再把 `2` 喂进去。
- **巧妙点**
  - 显式地把“函数 + 函数 = 新函数”模型化，形成可复用的**高阶函数积木**。
  - 运算符优先级的设计让表达式从左到右读起来仍然自然：先定义流水线，再把数据放进去。
- **适用场景**
  - 构建可复用的“步骤组合”，例如：
    - `let pipeline = validate >>> normalize >>> persist`；
    - 在不同入口（网络请求、本地文件、测试用例）复用同一条流水线。
  - 需要高度抽象的业务逻辑时，把复杂逻辑拆解为多个小函数，再通过组合重建。

---

## 5. 与 `map` 配合：Point-free 风格

```swift
[1, 2, 3]
  .map(square)
  .map(incr)

[1, 2, 3]
  .map(square >>> incr)
```

- **语法要点**
  - `map(square)`：把 `square` 应用于数组中的每个元素。
  - `.map(square).map(incr)`：先平方，再对结果逐个 `+1`。
  - `.map(square >>> incr)`：先组合出一个 `(Int) -> Int` 的函数，然后一次 `map` 完成两个处理步骤。
- **巧妙点**
  - 第二种写法是典型的 **point-free 风格**：
    - 常规写法是：`map { x in incr(square(x)) }`；
    - 这里简化为：`map(square >>> incr)`，不显式提“`x`”，只关注函数的组合关系。
  - 把组合好的函数当作“黑盒”在系统中传递，极大增强了复用性与可测试性。
- **适用场景**
  - 集合处理、响应式流（Combine/RxSwift）、信号流等函数式场景。
  - 对同一流水线需要在多个地方使用时，可以：
    - `let transform = square >>> incr`
    - 然后 `[1, 2, 3].map(transform)`、`numbers.map(transform)`、`publisher.map(transform)` 等处复用。

---

## 6. 整体思想总结

- 同一逻辑的多重表达：
  - 普通函数：`incr(2)`；
  - 类型扩展方法：`2.incr()`；
  - 前向应用运算符：`2 |> incr`；
  - 函数组合运算符：`square >>> incr` 再 `map`。
- 使用的关键 Swift 特性：
  - 泛型函数（`<A, B, C>`）、闭包、`@escaping`；
  - `precedencegroup` 定义运算符优先级；
  - 高阶函数 `map` 与自定义运算符的组合。
- 设计上的巧妙之处：
  - 把 Swift 打造成一个轻量的**函数式 DSL**：
    - 用 `|>` 表达“把值交给函数处理”；
    - 用 `>>>` 表达“把两个函数首尾相接”。
  - 通过函数组合与管道式写法，把复杂逻辑拆解成简单、可测试、可重用的小函数，再以组合形式重建整体行为。

这些模式非常适合在日常项目里推广：例如为业务中的 `User`、`Order` 等模型设计一条“校验 → 转换 → 持久化”的流水线，用类似

```swift
let saveUser = validate >>> normalize >>> persist
```

的方式来表达核心业务逻辑，会比在一个巨大的 `save(user:)` 函数里塞满分支和细节更清晰、也更容易测试与重构。

