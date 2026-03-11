

## Java 基础语法设计
### 1. 数据类型 `日期标注：1.29`

| 类型分类 | 具体类型 | 占用空间 | 取值范围 | 设计目的 |
|----------|----------|----------|----------|----------|
| 基本类型 | byte     | 1 字节   | -128~127 | 节省内存，适用于小数值场景 |
|          | short    | 2 字节   | -32768~32767 | 中等整数场景 |
|          | int      | 4 字节   | -2³¹~2³¹-1 | 默认整数类型，覆盖绝大多数场景 |
|          | long     | 8 字节   | -2⁶³~2⁶³-1 | 大整数场景 |
|          | float    | 4 字节   | 单精度浮点 | 轻量级浮点计算 |
|          | double   | 8 字节   | 双精度浮点 | 默认浮点类型，更高精度 |
|          | char     | 2 字节   | Unicode 字符 | 支持多语言字符 |
|          | boolean  | 1 字节   | true/false | 逻辑判断 |
| 引用类型 | 类（Class） | 引用大小（4/8 字节） | 指向对象内存地址 | 面向对象核心，封装数据和行为 |
|          | 接口（Interface） | - | 定义行为规范 | 解耦实现与规范 |
|          | 数组（Array） | - | 同类型数据集合 | 批量数据处理 |

#### 代码：数据类型使用
```java
public class DataTypeDemo {
    public static void main(String[] args) {
        // 基本类型声明与使用
        byte age = 25;
        int score = 95;
        double pi = 3.1415926;
        char ch = '中';
        boolean isPass = score >= 60;

        // 引用类型（数组）
        int[] nums = {1, 2, 3, 4, 5};

        // 输出验证
        System.out.println("字节类型：" + age);
        System.out.println("浮点类型：" + pi);
        System.out.println("字符类型：" + ch);
        System.out.println("布尔类型：" + isPass);
        System.out.println("数组第3个元素：" + nums[2]);
    }
}
```
**输出结果**：
```
字节类型：25
浮点类型：3.1415926
字符类型：中
布尔类型：true
数组第3个元素：3
```

### 2. 变量与常量 `日期标注：1.29`
- **变量**：先声明、后初始化、再使用。
- **常量**：用 `final` 修饰，数据不可篡改（如π、常量配置）。

#### 代码：变量与常量
```java
public class VarConstDemo {
    // 类常量（全局常量），设计为public static final便于全局访问
    public static final double PI = 3.1415926;

    public static void main(String[] args) {
        // 局部变量
        int a = 10;
        a = 20; // 变量可修改

        // 局部常量
        final int MAX_SCORE = 100;
        // MAX_SCORE = 99; // 报错：常量不可修改

        System.out.println("变量a：" + a);
        System.out.println("常量PI：" + PI);
        System.out.println("圆面积（半径5）：" + PI * 5 * 5);
    }
}
```

### 3. 运算符`日期标注：1.30`
分类：
- 算术运算符：`+ - * / % ++ --`
- 关系运算符：`> < >= <= == !=`
- 逻辑运算符：`&& || !`（短路特性，提高性能）
- 赋值运算符：`= += -= *= /=`
- 三元运算符：`条件 ? 表达式1 : 表达式2`（简化分支逻辑）

#### 代码：运算符综合使用
```java
public class OperatorDemo {
    public static void main(String[] args) {
        int x = 10, y = 3;

        // 算术运算
        System.out.println("x + y = " + (x + y));
        System.out.println("x / y = " + (x / y)); // 整数除法，结果3
        System.out.println("x % y = " + (x % y)); // 取余，结果1

        // 逻辑运算（短路特性：x>5为true，不会执行y++）
        boolean result = (x > 5) || (y++ > 0);
        System.out.println("逻辑运算结果：" + result);
        System.out.println("y的值（验证短路）：" + y); // y仍为3

        // 三元运算符
        String grade = (x >= 90) ? "优秀" : "良好";
        System.out.println("等级：" + grade);
    }
}
```

## Java 流程控制`日期标注：1.31`
###选择结构

### . 循环结构
- `for`：适合已知循环次数的场景（经典 for / 增强 for）。
- `while`：适合未知循环次数，先判断后执行。
- `do-while`：至少执行一次，先执行后判断。

#### 代码练习：流程控制综合
```java
public class FlowControlDemo {
    public static void main(String[] args) {
        // 分支结构
        int score = 85;
        if (score >= 90) {
            System.out.println("优秀");
        } else if (score >= 80) {
            System.out.println("良好");
        }

        // 循环结构：计算1-10偶数和
        int sum = 0;
        for (int i = 1; i <= 10; i++) {
            if (i % 2 == 0) sum += i;
        }
        System.out.println("1-10偶数和：" + sum);
    }
}
```

## Java 面向对象设计\
### 1. 封装（Encapsulation） `日期标注：2.1`
**概念**：将数据和操作数据的方法封装在类中，隐藏内部实现，仅通过公开接口访问

#### 代码：封装设计
```java
public class User {
    private String username;
    private int age;

    public User(String username, int age) {
        this.username = username;
        setAge(age);
    }

    public String getUsername() { return username; }
    public int getAge() { return age; }

    public void setAge(int age) {
        if (age < 0 || age > 150) {
            throw new IllegalArgumentException("年龄必须在0-150之间");
        }
        this.age = age;
    }
}
```

### 2. 继承（Inheritance） `日期标注：2.2`
**概念**：复用已有类的属性和方法，通过 `extends` 关键字实现（Java 单继承）。

#### 代码：继承设计
```java
class Animal {
    protected String name;
    public Animal(String name) { this.name = name; }
    public void eat() { System.out.println(name + "在吃东西"); }
}

class Dog extends Animal {
    public Dog(String name) { super(name); }
    @Override
    public void eat() { System.out.println(name + "在啃骨头"); }
}
```

### 3. 多态 `日期标注：2.3`
**概念**：同一行为在不同对象上表现出不同形式，实现条件：继承/实现、方法重写、父类引用指向子类对象。

#### 代码练习：多态设计
```java
abstract class Shape {
    public abstract double getArea();
}

class Circle extends Shape {
    private double radius;
    public Circle(double radius) { this.radius = radius; }
    @Override
    public double getArea() { return Math.PI * radius * radius; }
}

public class PolymorphismDemo {
    public static void printArea(Shape shape) {
        System.out.println("面积：" + shape.getArea());
    }

    public static void main(String[] args) {
        Shape circle = new Circle(5);
        printArea(circle);
    }
}
```

### 4. 接口（Interface） `日期标注：2.4`
**作用**：解决 Java 单继承的局限性。

#### 代码练习：接口设计
```java
interface Flyable {
    void fly();
    default void showAbility() { System.out.println("具备飞行能力"); }
}

class Bird implements Flyable {
    @Override
    public void fly() { System.out.println("鸟类飞行"); }
}
```

## 五、Java 泛型设计 `日期标注：2.5`

### 泛型分类
- 泛型类/接口：类名后加 `<T>`（T 为类型参数，可自定义）。
- 泛型方法：方法返回值前加 `<T>`，支持独立的类型参数。
- 通配符：`?`（无界通配符）、`? extends T`（上界通配符）、`? super T`（下界通配符）。

#### 代码练习：泛型综合使用
```java
// 1. 泛型类
class GenericClass<T> {
    private T data;
    public GenericClass(T data) { this.data = data; }
    public T getData() { return data; }
}

// 2. 泛型方法
class GenericMethod {
    public static <T> void printData(T data) {
        System.out.println("数据类型：" + data.getClass().getName() + "，值：" + data);
    }
}

// 3. 通配符使用
class WildcardDemo {
    // 上界通配符：只能接收Number及其子类
    public static void printNumberList(List<? extends Number> list) {
        for (Number num : list) {
            System.out.println(num);
        }
    }
}

// 测试泛型
public class GenericDemo {
    public static void main(String[] args) {
        // 泛型类：类型安全，无需强制转换
        GenericClass<String> strObj = new GenericClass<>("Java泛型");
        GenericClass<Integer> intObj = new GenericClass<>(100);

        // 泛型方法
        GenericMethod.printData("字符串");
        GenericMethod.printData(3.14);

        // 通配符
        List<Integer> intList = Arrays.asList(1,2,3);
        WildcardDemo.printNumberList(intList);
    }
}
```

## Java 反射设计 `日期标注：2.6`
### 反射核心类
- `Class`：代表类的字节码对象，获取方式：`类名.class`、`对象.getClass()`、`Class.forName("全类名")`。
- `Field`：代表类的属性，支持获取/设置属性值。
- `Method`：代表类的方法，支持动态调用方法。
- `Constructor`：代表类的构造器，支持动态创建对象。

#### 代码练习：反射综合使用
```java
import java.lang.reflect.Constructor;
import java.lang.reflect.Field;
import java.lang.reflect.Method;

// 目标类
class ReflectTarget {
    private String name;
    public int age;

    public ReflectTarget() {}
    public ReflectTarget(String name, int age) {
        this.name = name;
        this.age = age;
    }

    private void privateMethod() {
        System.out.println("私有方法被调用：name=" + name);
    }

    public void publicMethod(String msg) {
        System.out.println("公有方法被调用：" + msg);
    }
}

// 反射测试
public class ReflectionDemo {
    public static void main(String[] args) throws Exception {
        // 1. 获取Class对象
        Class<?> clazz = Class.forName("ReflectTarget");

        // 2. 动态创建对象（无参构造）
        Object obj = clazz.newInstance();

        // 3. 获取并设置公有属性
        Field ageField = clazz.getField("age");
        ageField.set(obj, 25);
        System.out.println("公有属性age：" + ageField.get(obj));

        // 4. 获取并设置私有属性
        Field nameField = clazz.getDeclaredField("name");
        nameField.setAccessible(true); // 突破封装限制
        nameField.set(obj, "张三");
        System.out.println("私有属性name：" + nameField.get(obj));

        // 5. 调用私有方法
        Method privateMethod = clazz.getDeclaredMethod("privateMethod");
        privateMethod.setAccessible(true);
        privateMethod.invoke(obj);

        // 6. 调用公有方法
        Method publicMethod = clazz.getMethod("publicMethod", String.class);
        publicMethod.invoke(obj, "反射调用");

        // 7. 通过有参构造创建对象
        Constructor<?> constructor = clazz.getConstructor(String.class, int.class);
        Object obj2 = constructor.newInstance("李四", 30);
        System.out.println("有参构造创建的对象age：" + ((ReflectTarget)obj2).age);
    }
}
```

## 七、Java 注解设计 `日期标注：2.7`
###  注解分类
- 内置注解：`@Override`、`@Deprecated`、`@SuppressWarnings`。
- 元注解：修饰注解的注解（`@Target`、`@Retention`、`@Documented`、`@Inherited`）。
- 自定义注解：通过 `@interface` 定义，配合反射解析。

#### 代码练习：自定义注解与解析
```java
import java.lang.annotation.*;
import java.lang.reflect.Method;

// 1. 自定义注解
@Target(ElementType.METHOD) // 注解作用于方法
@Retention(RetentionPolicy.RUNTIME) // 运行时保留，可通过反射获取
@interface MyAnnotation {
    String value() default "默认值";
    int num() default 0;
}

// 2. 使用注解
class AnnotationUser {
    @MyAnnotation(value = "测试注解", num = 10)
    public void testMethod() {
        System.out.println("注解标注的方法");
    }
}

// 3. 解析注解
public class AnnotationDemo {
    public static void main(String[] args) throws Exception {
        Class<?> clazz = AnnotationUser.class;
        Method method = clazz.getMethod("testMethod");

        // 判断方法是否有注解
        if (method.isAnnotationPresent(MyAnnotation.class)) {
            MyAnnotation annotation = method.getAnnotation(MyAnnotation.class);
            System.out.println("注解value：" + annotation.value());
            System.out.println("注解num：" + annotation.num());
        }
    }
}
```

## Java 高级特性设计
### 1. 异常处理设计 `日期标注：2.8`
**设计**：处理程序运行时的错误，避免程序崩溃，核心关键字：`try`、`catch`、`finally`、`throw`、`throws`。

#### 代码练习：异常处理
```java
public class ExceptionDemo {
    public static void main(String[] args) {
        try {
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("除数不能为0");
        } finally {
            System.out.println("无论是否异常都会执行");
        }
    }
}
```

### 2. 集合框架设计 `日期标注：2.9`
**设计**：提供统一的容器来存储、操作一组对象，替代数组的局限性，核心接口：`Collection`、`Map`。

#### 代码练习：常用集合
```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class CollectionDemo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("Java");

        Map<String, Integer> map = new HashMap<>();
        map.put("Java", 95);
    }
}
```

### 3. IO 设计 `日期标注：2.10`
**设计理念**：通过流（Stream）的方式处理输入输出，分为字节流（处理二进制文件）和字符流（处理文本文件）。

#### 代码练习：文件读写
```java
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;

public class IODemo {
    public static void main(String[] args) {
        try (FileWriter writer = new FileWriter("test.txt")) {
            writer.write("Java IO");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### 4. 并发编程设计 `日期标注：2.11`
**设计**：支持多线程同时执行任务，提高程序效率，核心类：`Thread`、`Runnable`、`Callable`。

#### 代码练习：多线程
```java
class MyRunnable implements Runnable {
    @Override
    public void run() {
        System.out.println(Thread.currentThread().getName() + "运行中");
    }
}

public class ThreadDemo {
    public static void main(String[] args) {
        new Thread(new MyRunnable(), "线程1").start();
    }
}
```

### 5. 动态代理`日期标注：2.12`

#### 代码练习：JDK 动态代理
```java
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.Method;
import java.lang.reflect.Proxy;

// 目标接口
interface UserService {
    void addUser();
}

// 目标类
class UserServiceImpl implements UserService {
    @Override
    public void addUser() {
        System.out.println("添加用户");
    }
}

// 代理处理器
class ProxyHandler implements InvocationHandler {
    private Object target;
    public ProxyHandler(Object target) { this.target = target; }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println("方法执行前：日志记录");
        Object result = method.invoke(target, args);
        System.out.println("方法执行后：事务提交");
        return result;
    }
}

// 测试动态代理
public class ProxyDemo {
    public static void main(String[] args) {
        UserService target = new UserServiceImpl();
        UserService proxy = (UserService) Proxy.newProxyInstance(
            target.getClass().getClassLoader(),
            target.getClass().getInterfaces(),
            new ProxyHandler(target)
        );
        proxy.addUser();
    }
}
```

### 观察者模式 `日期标注：2.15`
**设计理念**：定义对象间的一对多依赖，当一个对象状态改变时，所有依赖者都会收到通知。
```java
import java.util.ArrayList;
import java.util.List;

interface Observer {
    void update(String msg);
}

class ConcreteObserver implements Observer {
    @Override
    public void update(String msg) {
        System.out.println("收到通知：" + msg);
    }
}

class Subject {
    private List<Observer> observers = new ArrayList<>();
    public void addObserver(Observer observer) { observers.add(observer); }
    public void notifyObservers(String msg) {
        for (Observer o : observers) o.update(msg);
    }
}
```

## Java 模块化 `日期标注：3.1`
**设计目的**：
- 明确模块间的依赖关系。
- 实现代码隔离，提高安全性和可维护性。
- 核心文件：`module-info.java`（定义模块名、依赖、导出包）。

#### 代码练习：模块化基础
```java
// module-info.java（模块定义文件）
module com.example.demo {
    requires java.base; // 依赖基础模块（默认自动依赖）
    exports com.example.demo.service; // 导出包，供其他模块访问
}

// 模块内的类
package com.example.demo.service;
public class DemoService {
    public void sayHello() {
        System.out.println("模块化设计示例");
    }
}
```

## Java 函数式编程 `日期标注：3.5`
- 核心特性：Lambda 表达式、函数式接口、Stream API。

#### 代码练习：函数式编程
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class FunctionalDemo {
    public static void main(String[] args) {
        // Lambda 表达式
        Runnable runnable = () -> System.out.println("Lambda 运行");
        new Thread(runnable).start();

        // Stream API
        List<Integer> list = Arrays.asList(1,2,3,4,5);
        List<Integer> evenList = list.stream()
                                     .filter(i -> i % 2 == 0)
                                     .collect(Collectors.toList());
        System.out.println("偶数列表：" + evenList);
    }
}
```

## Java 性能优化 `日期标注：3.10`
- 优化集合使用（如 ArrayList 初始化指定容量）。
- 避免频繁 GC（如减少临时对象、使用基本类型）。

#### 代码练习：性能优化示例
```java
public class PerformanceDemo {
    public static void main(String[] args) {
        // 优化1：ArrayList 初始化指定容量，避免扩容
        ArrayList<String> list = new ArrayList<>(1000);

        // 优化2：字符串拼接使用 StringBuilder
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 1000; i++) {
            sb.append(i);
        }
        String result = sb.toString();
    }
}
```

## Java 安全设计 `日期标注：3.11`
- 沙箱机制：限制程序的访问权限，防止恶意代码破坏系统。
- 字节码校验：JVM 加载类时校验字节码合法性。
- 权限控制：通过 `SecurityManager` 控制资源访问。

#### 代码练习：安全管理器示例
```java
public class SecurityDemo {
    public static void main(String[] args) {
        // 设置安全管理器
        System.setSecurityManager(new SecurityManager());
        try {
            // 尝试访问文件（会触发安全检查）
            new java.io.FileWriter("test.txt");
        } catch (SecurityException e) {
            System.out.println("权限不足：" + e.getMessage());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

##一些练习（
###验证码（数字＋大写字母＋小写字母）
```java
public class VerifyCodeGenerator {
    public static String getCode(int n) {
        // 定义空字符串存储验证码
        String code = "";
        
        // 循环 n 次，生成 n 位验证码
        for (int i = 0; i < n; i++) {
            // 随机生成类型：0=数字，1=大写字母，2=小写字母
            int type = (int) (Math.random() * 3); // [0,1)*3 → [0,3) → 强转后为 0,1,2
            
            // 根据类型生成对应字符
            switch (type) {
                case 0:
                    // 生成 0-9 的数字
                    int num = (int) (Math.random() * 10);
                    code += num;
                    break;
                    
                case 1:
                    // 生成 A-Z 的大写字母（ASCII 65~90）
                    int num1 = (int) (Math.random() * 26); // [0,25]
                    char ch = (char) (65 + num1);
                    code += ch;
                    break;
                    
                case 2:
                    // 生成 a-z 的小写字母（ASCII 97~122）
                    int num2 = (int) (Math.random() * 26); // [0,25]
                    char ch1 = (char) (97 + num2);
                    code += ch1;
                    break;
            }
        }
        return code;
    }

    // 测试入口
    public static void main(String[] args) {
        // 生成 4 位验证码
        String code = getCode(4);
        System.out.println("生成的验证码：" + code);
    }
}


###手机隐私保护
```java
public static String hidePhone(String phone) {
    if (phone == null || phone.length() != 11) return phone;
    return phone.substring(0,3) + "****" + phone.substring(7);
}



###颜色（随机）
```java
/**
 * 生成随机颜色
 * @return 形如 #a1b2c3 的颜色字符串
 */
public static String getRandomColor() {
    // 红、绿、蓝 0~255
    int r = (int) (Math.random() * 256);
    int g = (int) (Math.random() * 256);
    int b = (int) (Math.random() * 256);

    // 转成十六进制，不足两位前面补0
    String rStr = String.format("%02x", r);
    String gStr = String.format("%02x", g);
    String bStr = String.format("%02x", b);

    return "#" + rStr + gStr + bStr;
}

public static void main(String[] args) {
    String color = getRandomColor();
    System.out.println("随机颜色：" + color);
}

