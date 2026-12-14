# Object 类的方法详解

> 📖 官方文档：[Object (Java SE 17 API Specification)](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

## 一、概述

`java.lang.Object` 是所有 Java 类的**老祖宗**——每个类都直接或间接继承它，所以任何对象天生就带着这组方法。它一共定义了 11 个方法，可以分成四类：

| 类别 | 方法 | 作用 |
| --- | --- | --- |
| **对象身份** | `equals()`、`hashCode()` | 判断相等、计算哈希值 |
| **对象描述** | `toString()`、`getClass()` | 转字符串、取运行时类 |
| **对象复制与回收** | `clone()`、`finalize()` | 克隆、垃圾回收前的清理 |
| **线程协作** | `wait()`、`notify()`、`notifyAll()` | 等待 / 唤醒 |

> ⚠️ **注意：** `Object` 类**没有** `valueOf` 方法。你平时见到的 `Integer.valueOf(...)`、`Double.valueOf(...)`、`String.valueOf(...)` 都是**包装类 / String 自己定义的静态方法**，与 `Object` 无关。详见第八节。

## 二、equals() 与 hashCode()

这两个方法总是一起出现：`equals` 判断"逻辑相等"，`hashCode` 计算哈希值，二者受同一条**契约**约束。

### 1. equals()

```java
public boolean equals(Object obj)
```

判断当前对象与 `obj` 是否"相等"。`Object` 的默认实现等价于 `==`，即**只有同一个对象引用才相等**：

```java
class Person {
    String name;
    Person(String name) { this.name = name; }
}

Person p1 = new Person("张三");
Person p2 = new Person("张三");
System.out.println(p1.equals(p2));   // false：默认按引用比较，两个不同对象
System.out.println(p1.equals(p1));   // true
```

实际开发中通常**重写** `equals`，按业务字段判断相等。重写要满足四条性质，用大白话说就是：

- **自反性**：自己跟自己肯定相等（`x.equals(x)` 为真）；
- **对称性**：A 等于 B，那 B 也等于 A；
- **传递性**：A 等于 B、B 等于 C，那 A 也等于 C；
- **一致性**：对象没被改动前，无论比多少次结果都一样。

另外，任何对象与 `null` 比较都必须返回 `false`。

标准重写模板：

```java
// 示例省略 import，用到 Objects 时需 import java.util.Objects;
class Person {
    String name;
    int age;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                    // 同一引用，直接相等
        if (o == null || getClass() != o.getClass())  // 类型不同，不相等
            return false;
        Person p = (Person) o;                        // 类型一致，强转
        return age == p.age && Objects.equals(name, p.name);  // 逐字段比较
    }
}
```

> 💡 **提示：** 用 `Objects.equals(a, b)` 比较字段，能自动处理 `null`，避免 `a.equals(b)` 在 `a` 为 `null` 时抛 `NullPointerException`。

### 2. hashCode()

```java
public int hashCode()
```

返回对象的哈希值（一个 `int`），主要供 `HashMap`、`HashSet` 等哈希表使用。默认实现"尽可能为不同对象返回不同的整数"。重写 `equals` 时**必须同时重写** `hashCode`。

> 💡 **通俗理解：** 把 `hashCode` 想成对象的**门牌号**。相等对象必须住在同一间房（哈希值相同）；不相干的对象最好分属不同房间，找起来才快。

```java
@Override
public int hashCode() {
    return Objects.hash(name, age);   // 把 equals 用到的字段一并传入
}
```

### 3. 两者的契约

`equals` 和 `hashCode` 必须遵守以下约定，否则哈希表会行为异常：

1. **一致性**：同一对象在程序运行期间多次调用 `hashCode`，只要 `equals` 用到的信息没变，就必须返回同一个整数。
2. **相等必同哈希**：若 `a.equals(b)` 为 `true`，则 `a.hashCode() == b.hashCode()` 必须成立。
3. **不等不强制不同哈希**：不等的对象允许哈希值相同（哈希冲突），但哈希值不同能提升哈希表性能。

> ⚠️ **注意：** 只重写 `equals` 而不重写 `hashCode`，会导致两个"相等"的对象哈希值不同——把它们放进 `HashSet` 会存储两份、放进 `HashMap` 会查不到，这是最常见的 bug 之一。

## 三、toString()

返回对象的字符串表示，默认输出`类名@哈希十六进制`，实际开发中通常需要重写。

```java
public String toString()
```

默认实现返回：

```java
getClass().getName() + '@' + Integer.toHexString(hashCode())
```

所以直接打印一个对象，会看到类似 `Person@1b6d3586` 的输出（`@` 后面是哈希值的十六进制）。这串字符看不出对象里存了什么，对调试没什么用，**强烈建议重写**成一段能读的"自我介绍"：

```java
@Override
public String toString() {
    return "Person{name='" + name + "', age=" + age + "}";
}
```

> 💡 **提示：** IDE（IntelliJ / Eclipse）都能自动生成 `toString()`；Java 16+ 还可以用 `record` 自动生成。重写后，`System.out.println(p)`、日志打印、字符串拼接都会自动调用它。

## 四、clone() 克隆

创建并返回当前对象的一份**拷贝**。它是 `protected` 方法，外部类不能直接调用，需要子类重写并放宽为 `public`。

```java
protected Object clone() throws CloneNotSupportedException
```

### 1. 基本用法：浅拷贝

调用 `clone()` 前，类必须实现 `Cloneable` 接口，否则运行时抛 `CloneNotSupportedException`：

```java
class Person implements Cloneable {
    String name;
    int age;

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone();          // 调用 Object 的 clone 完成字段复制
    }
}

Person p1 = new Person();
p1.name = "张三";
p1.age = 20;
Person p2 = (Person) p1.clone();      // 返回值是 Object，需要强转
System.out.println(p2.name);          // 张三
System.out.println(p1 == p2);         // false：是两个不同的对象
```

> ⚠️ **注意：** `Object` 类本身**没有**实现 `Cloneable`，所以对一个纯粹的 `Object` 实例调用 `clone()` 一定会抛异常。数组是例外——所有数组都被视为实现了 `Cloneable`，`int[] arr2 = arr1.clone();` 可以直接用。

### 2. 浅拷贝 vs 深拷贝

`Object.clone()` 执行的是**浅拷贝**：它创建一个新对象，把原对象的字段**按赋值**复制过去，但字段引用的对象**不会被复制**。

> 💡 **通俗理解：** 把 `clone` 想成**复印一份文件**。复印出的确是新文件（`p1 != p2`），但文件里如果夹着一张便签（引用字段），浅拷贝只复印了"这里夹着一张便签"这句说明，便签本身还是原来那张——所以改便签内容，两份文件看到的都变了。

```java
class Person implements Cloneable {
    String name;
    int[] scores;                      // 引用类型字段

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}

Person p1 = new Person();
p1.name = "张三";
p1.scores = new int[]{90, 80};
Person p2 = (Person) p1.clone();
p2.scores[0] = 100;
System.out.println(p1.scores[0]);    // 100：p1 和 p2 共享同一个数组！
```

浅拷贝下，`p1.scores` 和 `p2.scores` 指向**同一个数组**，改一个另一个也跟着变。若需要完全独立，要手动实现**深拷贝**——把便签也重新写一张：

```java
@Override
public Object clone() throws CloneNotSupportedException {
    Person copy = (Person) super.clone();   // 先浅拷贝
    copy.scores = scores.clone();           // 再逐个克隆可变字段
    return copy;
}
```

> 💡 **提示：** `clone()` 机制在 Java 中争议较多（要实现标记接口、处理受检异常、字段逐一复制）。实际项目中，复制对象更推荐**拷贝构造方法**或**静态工厂方法**，语义更清晰。

```java
// 拷贝构造方法：更推荐的替代方案
public Person(Person other) {
    this.name = other.name;
    this.scores = other.scores.clone();
}
Person p2 = new Person(p1);
```

## 五、getClass()

返回对象的**运行时类**，是 `final` 方法，不能重写。

```java
public final Class<?> getClass()
```

> 💡 **通俗理解：** `getClass` 就像查对象的**出生证明**——不管你用哪个声明类型去"申报"，它只认对象实际所属的那个类。

```java
// 示例省略 import，用到 ArrayList 时需 import java.util.ArrayList;
Object obj = new ArrayList<>();
System.out.println(obj.getClass());        // class java.util.ArrayList
System.out.println(obj.getClass().getName()); // java.util.ArrayList

Number n = 0;
Class<? extends Number> c = n.getClass();  // 声明类型是 Number，运行时是 Integer
System.out.println(c);                     // class java.lang.Integer
```

`getClass()` 常用于**反射**（获取字段、方法、注解等信息）和类型判断。注意它与 `instanceof` 的细微差别：`getClass() == X.class` 要求运行时类**恰好**是 `X`，而 `instanceof` 也匹配子类。

> ⚠️ **注意：** 由于返回的是运行时类，重写方法里用 `getClass() != o.getClass()` 做类型判断是"精确匹配"；如果希望子类也能相等，应改用 `instanceof`。

## 六、finalize()

垃圾回收器在对象被回收**之前**调用的清理钩子，已废弃，不建议在新代码中使用。

```java
@Deprecated(since = "9")
protected void finalize() throws Throwable
```

> 💡 **通俗理解：** `finalize` 像对象留给世界的**遗言**——但垃圾回收器并不保证会宣读它。

它自 Java 1.0 就存在，但因为**执行时机不确定、可能不被执行、拖慢 GC、容易引发死锁和资源泄漏**，早已不推荐使用：

- **Java 9**：被标记为 `@Deprecated`；
- **Java 18**：JEP 421 将其标记为 **for removal（预备移除）**，目前仍默认启用，未来版本会默认禁用并最终移除。

```java
// ❌ 不推荐：依赖 finalize 释放资源
class Resource {
    @Override
    protected void finalize() throws Throwable {
        close();      // 不保证执行，也不保证及时执行
    }
}
```

替代方案：

| 场景 | 推荐做法 |
| --- | --- |
| 释放文件 / 连接等资源 | 实现 `AutoCloseable`，配合 `try-with-resources` |
| 需要更灵活的清理 | `java.lang.ref.Cleaner` 或 `PhantomReference` |

除非维护老代码，否则**新代码不要使用 `finalize()`**。

## 七、wait() / notify() / notifyAll()

这三个方法用于**线程间协作**：一个线程等待条件成立，另一个线程在条件满足时唤醒它。它们**必须在 `synchronized` 方法或代码块内调用**，否则抛 `IllegalMonitorStateException`。

```java
public final void wait() throws InterruptedException                    // 无限等待
public final void wait(long timeoutMillis) throws InterruptedException  // 最多等 timeoutMillis 毫秒
public final void wait(long timeoutMillis, int nanos) throws InterruptedException
public final void notify()      // 唤醒一个等待的线程
public final void notifyAll()   // 唤醒所有等待的线程
```

> 💡 **通俗理解：** 把对象想象成餐厅后厨的**传菜口**。厨师（生产者）做好菜放上传菜口，再喊一嗓子（`notifyAll`）；服务员（消费者）没菜时就趴在窗口等（`wait`），被喊醒后再取菜。

### 1. 工作原理

- `wait()`：当前线程**释放对象锁**并进入等待，直到被 `notify` / `notifyAll` 唤醒或被中断；
- `notify()`：唤醒在该对象上等待的**任意一个**线程（具体哪个由 JVM 决定）；
- `notifyAll()`：唤醒在该对象上等待的**所有**线程，它们再去竞争锁。

> ⚠️ **注意：** `notify()` 本身**不会释放锁**——调用后当前线程仍持有锁，直到退出 `synchronized` 块，被唤醒的线程才能继续。

### 2. 经典示例：生产者 / 消费者

```java
class Buffer {
    private Integer data;                 // 共享数据

    // 生产者调用：放入数据并唤醒消费者
    public synchronized void put(Integer value) {
        data = value;
        notifyAll();                      // 通知所有等待的消费者
    }

    // 消费者调用：取数据，没数据就等待
    public synchronized Integer take() throws InterruptedException {
        while (data == null) {            // ⚠️ 必须用 while，不能用 if
            wait();
        }
        Integer result = data;
        data = null;
        notifyAll();                      // 通知生产者可以继续放
        return result;
    }
}
```

> ⚠️ **注意：** 等待条件必须放在 `while` 循环里判断，**不能用 `if`**。原因有二：一是可能存在**虚假唤醒**（线程没被 `notify` 就醒了）；二是 `notifyAll` 唤醒多个线程时，前面的线程可能已经把条件改变了，后面的线程必须重新检查。

## 八、关于 valueOf 的澄清

`Object` 类**没有** `valueOf` 方法。你平时见到的 `valueOf`，都是**包装类或 String 自己定义的静态方法**，不是从 `Object` 继承来的：

```java
Integer a = Integer.valueOf(10);          // 包装类的静态方法，还带缓存
String s = String.valueOf(123);           // 转成字符串 "123"
Double d = Double.valueOf("3.14");        // 按字符串解析
```

常见的几组 `valueOf`：

| 方法 | 说明 |
| --- | --- |
| `Integer.valueOf(int)` / `Long.valueOf(long)` 等 | 把基本类型 / 字符串转成包装类，部分带**缓存**（如 `Integer` 缓存 `-128~127`） |
| `String.valueOf(...)` | 把任意类型转成字符串，底层常调用对象的 `toString()` |
| `Boolean.valueOf(...)` | 转成 `boolean` 包装类，注意 `Boolean.valueOf("TRUE")` 返回 `true`（忽略大小写） |

把它和 `Object` 的方法放在一起记，是初学者常见的混淆点——`valueOf` 属于**各个类自己的静态工厂**，不是 `Object` 的通用能力。

## 九、总结

- `Object` 是所有类的根，共 11 个方法，覆盖相等判断、哈希、字符串化、克隆、回收和线程协作。
- **重写 `equals` 必须同时重写 `hashCode`**，否则 `HashMap` / `HashSet` 会行为异常。
- `toString` 默认输出 `类名@哈希十六进制`，调试中建议重写。
- `clone` 是浅拷贝，且要求实现 `Cloneable`；需要完全独立时手动深拷贝，或用拷贝构造方法替代。
- `getClass` 返回运行时类，是 `final` 方法，反射和类型判断常用。
- `finalize` 已废弃（Java 9）并预备移除（Java 18），用 `try-with-resources` / `Cleaner` 替代。
- `wait` / `notify` / `notifyAll` 必须在 `synchronized` 中使用，等待条件用 `while` 循环判断。
- `valueOf` 不是 `Object` 的方法，而是包装类 / `String` 的静态方法。

| 方法 | 是否常用 | 要点 |
| --- | --- | --- |
| `equals` | ⭐ 高频 | 重写时按字段比较，满足自反/对称/传递/一致 |
| `hashCode` | ⭐ 高频 | 与 `equals` 同改，相等对象哈希必同 |
| `toString` | ⭐ 高频 | 建议重写，便于日志与调试 |
| `clone` | 较少 | 浅拷贝，需 `Cloneable`；优先用拷贝构造 |
| `getClass` | 常用 | 运行时类，`final` 不可重写 |
| `finalize` | 已废弃 | Java 9 弃用、Java 18 预备移除 |
| `wait/notify/notifyAll` | 并发基础 | 必须在 `synchronized` 内，配合 `while` 使用 |
