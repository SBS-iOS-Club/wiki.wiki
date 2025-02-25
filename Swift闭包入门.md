
# Swift闭包入门

闭包是Swift中一个非常强大的特性，它允许我们将代码作为参数传递给函数，或者在函数之间返回和传递代码块。闭包可以捕获和使用定义在其作用域之外的变量，这使得它们在处理异步操作、回调函数和数据处理时非常有用。

本文将从闭包的基本使用开始，逐步深入探讨闭包的传参、捕获范围、如何在函数之间传递闭包以及如何调用闭包。

---

## 一、闭包的基本使用

闭包可以看作是一个匿名函数，它可以包含输入参数、输出结果和具体的执行逻辑。

### 1. 基本语法

闭包的基本语法如下：

```swift
{ (parameters) -> returnType in
    // 执行代码
}
```

其中：
- `parameters` 是闭包的输入参数。
- `returnType` 是闭包的返回类型。
- `in` 关键字表示闭包的执行代码开始。

### 2. 示例：简单的闭包

以下是一个不带参数和返回值的闭包示例：

```swift
let greetingClosure = {
    print("Hello, Swift Closures!")
}

greetingClosure() // 调用闭包
```

输出：
```
Hello, Swift Closures!
```

---

## 二、闭包的传参

闭包可以接受参数，并根据这些参数执行相应的逻辑。

### 1. 带参数的闭包

```swift
let addClosure = { (a: Int, b: Int) -> Int in
    return a + b
}

let result = addClosure(3, 5)
print(result) // 输出：8
```

### 2. 省略参数类型

如果上下文可以推断参数类型，可以省略参数类型：

```swift
let multiplyClosure = { (a: Int, b: Int) -> Int in
    return a * b
}

let product = multiplyClosure(4, 6)
print(product) // 输出：24
```

### 3. 无返回值的闭包

如果闭包没有返回值，可以省略返回类型：

```swift
let printMessageClosure = { (message: String) in
    print(message)
}

printMessageClosure("Hello, World!") // 输出：Hello, World!
```

---

## 三、闭包的捕获范围

闭包可以捕获其定义作用域之外的变量和常量，这被称为捕获。捕获使得闭包在执行时能够访问和修改外部的值。

### 1. 强捕获（默认行为）

当闭包捕获一个变量时，默认会对其进行强引用，这意味着闭包和变量之间会形成一个强引用循环。

```swift
var counter = 0

let incrementClosure = {
    counter += 1
    print("Counter: \(counter)")
}

incrementClosure() // 输出：Counter: 1
incrementClosure() // 输出：Counter: 2
```

### 2. 弱捕获（避免循环引用）

为了避免强引用循环，可以使用 `weak` 或 `unowned` 关键字来捕获变量。

```swift
class Counter {
    var value = 0
}

let counter = Counter()

let incrementClosure = {
    [weak counter] in
    counter?.value += 1
    print("Counter: \(counter?.value ?? 0)")
}

incrementClosure() // 输出：Counter: 1
incrementClosure() // 输出：Counter: 2
```

---

## 四、如何在函数之间传递闭包

闭包可以作为函数的参数或返回值，从而在函数之间传递。

### 1. 将闭包作为函数参数

```swift
func executeOperation(_ operation: () -> Void) {
    print("Starting operation...")
    operation()
    print("Operation completed.")
}

let printHello = {
    print("Hello, Swift!")
}

executeOperation(printHello)
```

输出：
```
Starting operation...
Hello, Swift!
Operation completed.
```

### 2. 函数返回闭包

```swift
func createGreetingClosure() -> () -> Void {
    return {
        print("Welcome to Swift Closures!")
    }
}

let greeting = createGreetingClosure()
greeting() // 输出：Welcome to Swift Closures!
```

---

## 五、如何调用闭包

调用闭包的方式与调用函数类似，只需要使用闭包名并提供必要的参数。

### 1. 调用无参数闭包

```swift
let sayHello = {
    print("Hello!")
}

sayHello() // 输出：Hello!
```

### 2. 调用带参数闭包

```swift
let calculateSum = { (a: Int, b: Int) -> Int in
    return a + b
}

let sum = calculateSum(5, 3)
print(sum) // 输出：8
```

---

## 六、@escaping关键字的使用

在Swift中，闭包默认是非逃逸的（non-escaping），这意味着闭包只在函数体内被执行，然后在函数返回时闭包生命周期结束。当闭包被标记为 `@escaping` 时，它可以在函数返回之后继续存在，并且可以被存储和异步执行。

### 1. 使用场景

`@escaping` 主要用于以下场景：
- **异步操作**：例如网络请求、UI更新等，这些操作可能在函数执行完毕后才完成。
- **存储闭包**：当闭包需要被存储在外部变量或数据结构中，并在函数返回后调用时，需要标记为 `@escaping`。

### 2. 示例：异步操作中的@escaping

以下是一个使用 `@escaping` 的示例：

```swift
func performAsyncTask(completion: @escaping () -> Void) {
    print("Starting async task...")
    
    DispatchQueue.global(qos: .background).async {
        // 模拟耗时操作
        Thread.sleep(forTimeInterval: 2)
        
        DispatchQueue.main.async {
            completion()
        }
    }
}

performAsyncTask { 
    print("Async task completed!") 
}
```

输出：
```
Starting async task...
Async task completed!
```

### 3. 注意事项

- 使用 `@escaping` 时，Swift 编译器会强制开发者在闭包内部使用 `self`，以避免可能的循环引用问题。
- 如果闭包捕获了外部变量，可能会导致内存泄漏。可以通过 `weak` 或 `unowned` 来避免循环引用。

---

## 七、总结

闭包是Swift中一个非常强大且灵活的特性，它允许我们将代码作为数据进行传递和操作。通过本文的学习，你已经掌握了闭包的基本使用、传参、捕获范围、函数之间的传递、闭包的调用方式以及 `@escaping` 关键字的使用场景。希望这些内容能够帮助你在实际开发中更好地利用闭包。

了解[闭包的本质](闭包的本质)
进一步了解[官方文档](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/closures/)

```