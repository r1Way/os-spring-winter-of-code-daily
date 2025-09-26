# rustlings 进展日志

## 2025.9.24

前段时间忘记写日志了，从今天开始，到昨天已经完成到第80道了，接下来就是大概每天十道题。

我发现稍微不用，就很容易忘记Box Arc等等的使用

### Arc

`Arc` 是 **Atomic Reference Counting** 的缩写，即原子引用计数。它是一种线程安全的智能指针，用于在多线程环境中共享数据。`Arc` 的核心功能是通过原子操作来管理引用计数，确保在多线程环境中数据的安全性。

* `Arc::new()`

`Arc::new` 用于创建一个新的 `Arc` 智能指针实例。它将一个值包装在一个原子引用计数的智能指针中，使得这个值可以在多个线程之间安全地共享(引用)。==它使用原子操作来确保引用计数的更新是线程安全的==。

* `Arc::clone()`

并非对 “被包装的数据” 进行深拷贝（Deep Copy），而是创建一个新的 `Arc` 指针，指向**同一份数据**，同时将引用计数**原子性地加 1**。这是 `Arc` 实现 “多线程共享” 的核心机制。

1. 获取不可变引用（最常用）

`Arc` 本质上是 “共享不可变数据” 的工具，默认提供对内部数据的**不可变访问**。通过 `*` 解引用或 `.as_ref()` 方法，可以获取数据的不可变引用（`&T`）。

示例：基础访问

```rust
use std::sync::Arc;

fn main() {
    // 创建一个包装 i32 的 Arc
    let arc_data = Arc::new(100);
    
    // 方式1：直接解引用（*）获取不可变引用
    println!("值: {}", *arc_data); // 输出：100
    
    // 方式2：通过 as_ref() 显式获取引用
    let data_ref: &i32 = arc_data.as_ref();
    println!("通过引用访问: {}", data_ref); // 输出：100
}
```

2. 实现可变访问（配合内部可变性）

`Arc` ==本身只允许不可变访问==，若需要**修改**共享数据，必须结合 Rust 的 “内部可变性” 工具（如 `Mutex` 或 `RwLock`），通过 “外部不可变、内部可变” 的机制实现线程安全的修改。

 常用组合：`Arc<Mutex<T>>`

`Mutex` 是互斥锁，确保同一时间只有一个线程能修改数据，适合写操作频繁的场景。

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    // Arc 包裹 Mutex，Mutex 再包裹实际数据
    let arc_mutex = Arc::new(Mutex::new(0));
    let mut handles = vec![];
    
    // 5 个线程同时修改数据
    for _ in 0..5 {
        let clone = Arc::clone(&arc_mutex);
        handles.push(thread::spawn(move || {
            // 加锁获取可变权限（lock() 返回 Result，unwrap() 简化处理）
            let mut data = clone.lock().unwrap();
            *data += 1; // 修改数据
        }));
    }
    
    // 等待所有线程完成
    for handle in handles {
        handle.join().unwrap();
    }
    
    // 最终结果：5 个线程各加 1，结果为 5
    println!("最终值: {}", *arc_mutex.lock().unwrap()); // 输出：5
}
```

###  Mutex

* 多线程变量共享

```rust
let status = Arc::new(Mutex::new(JobStatus { jobs_completed: 0 }));
```

* `lock()`

```rust
let mut status  = status_shared.lock().unwrap();
```

阻塞当前线程，获取互斥锁

`lock()`的返回值为` Result<MutexGuard<T>, PoisonError<MutexGuard<T>>>`

所以要获取到值，还得使用`unwrap()`

### macro_rules!

可以像使用函数一样，使用宏

```rust
macro_rules! my_macro {
    () => {
        println!("Check out my macro!");
    };
}

fn main() {
    my_macro!();
}
```

* 模块外使用

需要使用标记宏

```rust
mod macros {
    #[macro_export]
    macro_rules! my_macro {
        () => {
            println!("Check out my macro!");
        };
    }
}

fn main() {
    my_macro!();
}
```

* 多匹配

`#[rustfmt::skip]` 属性用于告诉 Rust 的代码格式化工具 rustfmt 跳过对该宏的自动格式化。这在宏定义较复杂或对格式有特殊要求时很有用。

```rust
#[rustfmt::skip]
macro_rules! my_macro {
    () => {
        println!("Check out my macro!");
    };
    ($val:expr) => {
        println!("Look at this other macro: {}", $val);
    }
}

fn main() {
    my_macro!();
    my_macro!(7777);
}
```

### clippy

是一个静态检查工具

### as

用于类型转换

```rust
fn average(values: &[f64]) -> f64 {
    let total = values.iter().sum::<f64>();
    total / values.len() as f64
}
```

### From

From为一个接口，适用于自定义类型转换

* str逗号分隔

```rust
let parts: Vec<&str> = s.split(',').collect();
```

* 去除首尾的空白字符

```rust
let name =parts[0].trim();
```

* 类型转换

```rust
let Ok(age) =parts[1].trim().parse::<usize>()
```

## 2025.9.25

### map_err

```rust
#[derive(Debug, PartialEq)]
enum ParsePersonError {
    Empty,
    BadLen,
    NoName,
    ParseInt(ParseIntError),
}

let age =parts[1].trim().parse::<usize>().map_err(ParsePersonError::ParseInt)?;
```

```rust
let red=u8::try_from(tuple.0).map_err(|e| IntoColorError::IntConversion)?;
```

### try_from

```rust
    fn try_from(tuple: (i16, i16, i16)) -> Result<Self, Self::Error> {
      let red=u8::try_from(tuple.0).map_err(|e| IntoColorError::IntConversion)?;
      let green=u8::try_from(tuple.1).map_err(|e| IntoColorError::IntConversion)?;
      let blue=u8::try_from(tuple.2).map_err(|e| IntoColorError::IntConversion)?;
      Ok(Color{
        red,
        green,
        blue,
      })
    }
```

### AsRef && As Mut

`T:AsRef<str>`表示需要T实现了`AsRef trait`

- **`as_ref()`**：从一个值（或引用）获取其不可变引用（`&T`）

```rust
// Obtain the number of characters (not bytes) in the given argument.
// TODO: Add the AsRef trait appropriately as a trait bound.
fn char_counter<T: AsRef<str>>(arg: T) -> usize {
    arg.as_ref().chars().count()
}
```

- **`as_mut()`**：从一个值（或可变引用）获取其可变引用（`&mut T`）

```rust
// Squares a number using as_mut().
// TODO: Add the appropriate trait bound.
fn num_sq<T: AsMut<u32>>(arg: &mut T) {
    // TODO: Implement the function body.
    let n=arg.as_mut();
    *n *= *n;//将变量 n 所指向的数值进行平方运算，并将结果存回原变量。
}
```

### unsafe

利用裸指针修改内存

```rust
unsafe fn modify_by_address(address: usize) {
    unsafe {
      let ptr =address as *mut u32;
        *ptr=0xAABBCCDD;
    }
}
```

### extern

```rust
extern "Rust" {
  #[no_mangle]//希望函数名在链接时保持原样
  fn my_demo_function(a: u32) -> u32;
  
  #[link_name="my_demo_function"] //指定当前声明的函数在链接时实际对应的符号名。
    fn my_demo_function_alias(a: u32) -> u32;
}
```

### node

```rust
let node_ptr = Some(unsafe { NonNull::new_unchecked(Box::into_raw(node)) });
```

1. Box::into_raw(node)
作用：把一个 Box<T> 变成裸指针 *mut T，转移所有权，不会自动释放内存。
用途：通常用于底层操作或 FFI 场景。
2. NonNull::new_unchecked(...)
作用：把裸指针 *mut T 转成 NonNull<T>，后者是一个保证非空的智能指针（但不负责释放内存）。
new_unchecked 是 unsafe 的，因为它不会检查指针是否为 null，你要自己保证传入的指针不是 null。
3. Some(...)
作用：把 NonNull<T> 包装进 Option<NonNull<T>>，这样可以用 None 表示“没有节点”，常用于链表、树等数据结构。

### Box

box是一个智能指针，本质是一个指针，所以想要使用对应的值，要么是使用*进行解引用（跟c++里一样），但Box好像有自动解引用的功能。==数据是存放在堆中的==，指针是存在栈中的。

* 不可变引用

```rust
let original = Box::new(5);
let ptr1 = &original;  // 不可变引用，可读取或者使用as_ref()
```

### Ordering

`use std::cmp::Ordering`

```rust
    fn search(&self, value: T) -> bool {
        // 从根节点开始
        let mut current = self.root.as_ref();

        while let Some(node) = current {
            match node.value.cmp(&value) {
                Ordering::Equal => return true,
                Ordering::Less => current = node.right.as_ref(),
                Ordering::Greater => current = node.left.as_ref(),
            }
        }

        false
    }
```



### VecDeque

**前端插入**：`push_front(value)`在队列头部（左侧）插入元素，时间复杂度 `O(1)`。

```rust
let mut deque = VecDeque::from([2, 3]);
deque.push_front(1); // 结果：[1, 2, 3]
```

**后端插入**：`push_back(value)`在队列尾部（右侧）插入元素，时间复杂度 `O(1)`。

```rust
let mut deque = VecDeque::from([1, 2]);
deque.push_back(3); // 结果：[1, 2, 3]
```

- **前端删除**：`pop_front()`移除并返回队列头部的元素（返回 `Option<T>`，空队列返回 `None`）。

  ```rust
  let mut deque = VecDeque::from([1, 2, 3]);
  let first = deque.pop_front(); // first = Some(1)，剩余：[2, 3]
  ```

- **后端删除**：`pop_back()`移除并返回队列尾部的元素（返回 `Option<T>`）。

  ```rust
  let mut deque = VecDeque::from([1, 2, 3]);
  let last = deque.pop_back(); // last = Some(3)，剩余：[1, 2]
  ```

- **获取前端元素引用**：`front()`返回队列头部元素的不可变引用（`Option<&T>`）。

  ```rust
  let deque = VecDeque::from([1, 2, 3]);
  let first = deque.front(); // Some(&1)
  ```

- **获取前端元素可变引用**：`front_mut()`返回队列头部元素的可变引用（`Option<&mut T>`），可用于修改元素。

  ```rust
  let mut deque = VecDeque::from([1, 2, 3]);
  if let Some(val) = deque.front_mut() {
      *val = 10; // 修改头部元素，结果：[10, 2, 3]
  }
  ```

- `len()`：返回队列中元素的数量。

  ```rust
  let deque = VecDeque::from([1, 2, 3]);
  assert_eq!(deque.len(), 3);
  ```

- `is_empty()`：判断队列是否为空（`len() == 0` 时返回 `true`）。

  ```rust
  let deque: VecDeque<i32> = VecDeque::new();
  assert!(deque.is_empty());
  ```

## 2025.9.26

### HashSet

插入元素（`insert`）

`insert` 方法添加元素，返回 `bool` 表示是否插入成功（已存在则返回 `false`）：

```rust
let mut set = HashSet::new();

// 插入新元素
assert!(set.insert(1));  // true（插入成功）
assert!(set.insert(2));  // true

// 插入重复元素
assert!(!set.insert(1)); // false（已存在，插入失败）

println!("集合内容: {:?}", set); // {1, 2}（顺序不确定）
```

 查询元素（`contains`）

`contains` 方法检查元素是否存在，返回 `bool`：

```rust
let set = HashSet::from([1, 2, 3]);

assert!(set.contains(&2));   // 存在
assert!(!set.contains(&4));  // 不存在
```

删除元素（`remove` / `take`）

- `remove(&value)`：删除元素并返回是否成功（`bool`）
- `take(&value)`：删除元素并返回被删除的值（`Option<T>`）

```rust
let mut set = HashSet::from([1, 2, 3]);

// remove 示例
assert!(set.remove(&2));    // true（删除成功）
assert!(!set.contains(&2));

// take 示例
let taken = set.take(&3);   // Some(3)
assert_eq!(taken, Some(3));
assert!(set == [1].iter().collect());
```

### & i8

从内存层面看，`&i8` 变量会占用一块内存空间，里面存储的是另一个 `i8` 类型值的内存地址。

虽然 `&i8` 底层存储地址，但 Rust 的引用（`&T`）与原始指针（`*const i8` 或 `*mut i8`）有本质不同：

- **安全保证**: `&i8`受 Rust 借用检查器（borrow checker）的约束，确保：
  - 引用不会指向无效内存（无悬垂引用）；
  - 不会出现数据竞争（遵循「多个不可变引用或一个可变引用」规则）；
  - 引用的生命周期不会超过被引用值的生命周期。
- **原始指针**：`*const i8` 是不安全的，需要在 `unsafe` 块中使用，编译器不保证其有效性（可能指向已释放的内存，或导致未定义行为）。
- `vec.push()` 方法不需要传入引用，而是需要传入元素**本身**（即值类型）。这是因为 `push` 会将元素**移动**（或复制，如果元素实现了 `Copy` trait）到向量中，成为向量的一部分。
  - 如果在push的时候，我不想把所有权传进去，那么对于实现了copy trait的，我无需进行额外操作，其会进行clone操作。对于未实现copy trait的，我需要传入s.clone()，或者直接让vec为Vec<&T>


## 宝宝巴士

### let mut data = &x` 和 `let data = &mut x

1. **`let mut data = &x`**

   - 创建了一个**不可变引用**（`&x`）
   - 但引用本身（`data` 变量）是**可变的**（可以重新指向其他地方）
   - 不能通过 `data` 修改 `x` 的值

   ```rust
   let x = 5;
   let mut data = &x;
   // *data = 6;  ❌ 编译错误，不能修改不可变引用指向的值
   
   let y = 10;
   data = &y;    ✅ 允许，因为 data 本身是可变的
   ```

2. **`let data = &mut x`**

   - 创建了一个**可变引用**（`&mut x`）
   - 但引用本身（`data` 变量）是**不可变的**（不能重新指向其他地方）
   - 可以通过 `data` 修改 `x` 的值

   ```rust
   let mut x = 5;
   let data = &mut x;
   *data = 6;    ✅ 允许，因为是可变引用
   
   let mut y = 10;
   // data = &mut y;  ❌ 编译错误，因为 data 本身是不可变的
   ```

简单说：

- `let mut data = &x` → 引用不可变，但引用变量可改
- `let data = &mut x` → 引用可变，但引用变量不可改

### Some(ref mut node)

当使用树的root （  Option<Box<TreeNode>>类型）时，要小心，不要把所有权传走了。所以Some()中使用ref mut

### Some(ref mut node) 与 Some(&mut node)

 1. `Some(ref mut node)`：模式中的可变借用声明

这是在**模式匹配**中直接声明 "对内部值进行可变借用" 的语法，用于从 `Option` 中获取内部值的**可变引用**。

- 场景：当你需要匹配 `Option<T>` 并希望**可变地访问其内部值**（但不获取所有权）时使用。
- 本质：`ref mut` 是模式的一部分，声明 `node` 是一个指向 `Option` 内部值的可变引用（`&mut T`）。

示例：

```rust
let mut opt = Some(5);

// 匹配 Some 并获取内部值的可变引用
if let Some(ref mut node) = opt {
    *node = 10; // 可以修改内部值
}

println!("{:?}", opt); // 输出 Some(10)
```

2. `Some(&mut node)`：匹配包含可变引用的 Option

这种写法用于匹配**内部值本身就是可变引用**的 `Option`（即 `Option<&mut T>`），此时 `node` 会获取该可变引用指向的**原始值**（而非引用）。

- 场景：当 `Option` 中存储的是 `&mut T` 类型（可变引用），你希望直接获取被引用的原始值时使用。
- 注意：这要求 `Option` 的类型必须是 `Option<&mut T>`，否则会编译错误。

示例：

```rust
let mut value = 5;
let opt: Option<&mut i32> = Some(&mut value); // Option 内部是可变引用

// 匹配内部为可变引用的 Option，获取原始值
if let Some(&mut node) = opt {
    // 注意：这里的 node 是 i32 类型（原始值的拷贝），而非引用
    println!("node: {}", node); // 输出 5
}
```

如果尝试用这种模式匹配普通的 `Option<T>`（如 `Option<i32>`），会直接报错，因为类型不匹配。

### Copy trait

在 Rust 中，`Copy` trait 是一种标记 trait（marker trait，即没有方法的 trait），用于表示类型的值可以通过**位拷贝**（bit-for-bit copy）的方式复制，而无需通过所有权转移或克隆（clone）操作。

核心特性：

1. **自动复制**：实现 `Copy` 的类型，在赋值、传参等场景下会自动进行复制，而不会转移所有权。

   ```rust
   let x = 5;       // i32 实现了 Copy
   let y = x;       // x 被复制给 y，x 仍然可用
   println!("x: {}, y: {}", x, y);  // 正常输出：x: 5, y: 5
   ```

2. **与 `Clone` 的关系**：

   - 若类型实现 `Copy`，则必须同时实现 `Clone`（编译器会自动推导 `Clone` 的默认实现）。
   - `Copy` 是隐式的位拷贝，`Clone` 是显式的 `clone()` 方法调用（可以自定义复制逻辑）。

3. **适用场景**：

   - 基本数据类型（`i32`、`f64`、`bool` 等）和简单组合类型（`(i32, bool)`、`[i32; 4]` 等）默认实现 `Copy`。
   - 包含非 `Copy` 类型的结构体 / 枚举**不能**实现 `Copy`（例如包含 `String` 的结构体，因为 `String` 不实现 `Copy`）。
