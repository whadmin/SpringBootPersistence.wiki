##  对象创建的过程

![image](https://raw.githubusercontent.com/whadmin/mydoc/master/jvm/%E5%AF%B9%E8%B1%A1%E7%9A%84%E5%88%9B%E5%BB%BA%E8%BF%87%E7%A8%8B%20.png)

### 分配内存

**jvm为实例对象分配空间主要有两种方法**

#### 指针碰撞

这种方法是在java堆中，将已用内存和未用的内存分开成两部分，两部分内存之间放这一个指针作为分界点，当有新的实例对象需要分配内存空间时，指针向未用内存一侧移动相应大小的距离，将新的实例对象存储在该内存空间上。这种方式需要内存是规整的。

![image](https://raw.githubusercontent.com/whadmin/mydoc/master/jvm/%E6%8C%87%E9%92%88%E7%A2%B0%E6%92%9E.jpg)

#### 空闲列表
这种方法分配空间是随机，每次分配内存空间都是从空闲的内存中选取一块分配给实例对象。那么就需要一个列表来存放这些空闲的内存空间地址，每当有实例对象需要空间，就从这个列表中选取出一块内存分配给实例对象。这种情况下内存是不规则的。

![image](https://raw.githubusercontent.com/whadmin/mydoc/master/jvm/%E7%A9%BA%E9%97%B2%E5%88%97%E8%A1%A8.jpg)

两种方法的选择取决于内存的结构是否规整，而内存结构是否规整则取决于采用的垃圾回收器是否带有压缩整理功能。

> Serial、ParNew等带有compact过程的收集器，就是带有压缩整理功能的
> CMS这种基于Mark—Sweep算法的收集器就是没有压缩整理功能的

#### 内存分配多线程问题

有些时候，创建对象操作很频繁，这样就有可能导致指针刚刚分配好，还没来得及创建对象，就被另一个线程抢先，先占用了指针，这时候就会产生问题，解决这种问题主要有两种办法：

- 一：对创建对象动作行为进行同步处理，这种同步处理实质是CAS配上失败重试的方式实现保证更新操作的原子性的。

- 二：把每一个创建对象的动作行为按照线程划分为不同的空间中进行，这种方式就是将创建对象行为放入到线程中，为每一个线程分配一小块内存空间（本地线程分配缓冲TLAB），每个线程要分配内存就在自己的TLAB上运行分配，只有当TLAB满了，需要重新分配TLAB时，才需要进行同步锁定。
        TLAB（Thread Local Allocation Buffer）方式的开启需要通过-XX:+/-UseTLAB参数设定。
        
![image](https://raw.githubusercontent.com/whadmin/mydoc/master/jvm/%E5%AF%B9%E8%B1%A1%E5%86%85%E5%AD%98%E5%88%86%E9%85%8D%E7%BA%BF%E7%A8%8B%E5%AE%89%E5%85%A8%E9%97%AE%E9%A2%98.jpg)

#### 字段分配内存
实例字段包括自身定义的和从父类继承下来的（即使父类的实例字段被子类覆盖或者被private修饰，都照样为其分配内存）

虚拟机就会为其分配内存来存放对象自己的实例变量及其从父类继承过来的实例变量(即使这些从超类继承过来的实例变量有可能被隐藏也会被分配空间)。在为这些实例变量分配内存的同时，这些**实例变量也会被赋予默认值(零值)**。

### Java 对象的创建<init>

```
父类的类构造器<clinit>() -> 子类的类构造器<clinit>() -> 父类的成员变量和实例代码块 -> 父类的构造函数 -> 子类的成员变量和实例代码块 -> 子类的构造函数。
```

在Java对象初始化过程中，主要涉及三种执行对象初始化的结构，分别是： 

```
实例变量初始化
实例代码块初始化
构造函数初始化
```

它们需要遵循如下原则

- 1 实例变量初始化与实例代码块初始化将在构造函数执行之前完成这些初始化操作。

- 2 Java是按照编程顺序来执行实例变量初始化器和实例初始化器中的代码的。

- 3 Java要求在实例化类之前，必须先实例化其父类，以保证所创建实例的完整性。 

```
package com.wuhao.jvm.object;

public class InstanceObject {
    public static void main(String[] args) {
        new Bar();
    }
}

class Foo {


    private int k = 0;
    {
        k = getI();   //跳过编译器检查，使用未被实例变量初始化的变量
        System.out.println(k);
    }

    private int i;


    private int getI() {
        return i;
    }

    {
        i ++;
    }
    public Foo() {
        System.out.println(i);
    }
}

class Bar extends Foo {
    {
        //j++;         // 编译器无法通过编译,使用未被实例变量初始化的变量
        j = 1;

    }
    private int j = 2;
    public Bar() {
        System.out.println(j);
    }
}


/* Output: 
0
1
2
*/
```
编译器不允许 实例代码块使用  未被赋值的实例变量【只能赋值不能使用】，但我们可以通过调用方法的方式跳过编译器检查。

```
{
  public com.wuhao.jvm.object.Bar();
    descriptor: ()V
    flags: ACC_PUBLIC
    Code:
      stack=2, locals=1, args_size=1
         0: aload_0                           // 将第一个引用类型本地变量推送至栈顶(实例方法默认会将当前对象作为第一个参数传入)
         1: invokespecial #1                  // 调用常量池中#1对应方法(Method com/wuhao/jvm/object/Foo."<init>":()V),出栈
         4: aload_0                           // 将第一个引用类型本地变量推送至栈顶(实例方法默认会将当前对象作为第一个参数传入)
         5: iconst_1                          // 将int型1推送至栈顶
         6: putfield      #2                  // 从栈顶出栈,赋值给常量池中#2对应的对象属性(com/wuhao/jvm/object/Bar.j:I) 对应代码j = 1;
         9: aload_0                           // 将第一个引用类型本地变量推送至栈顶(实例方法默认会将当前对象作为第一个参数传入)
        10: iconst_2                          // 将int型2推送至栈顶
        11: putfield      #2                  // 从栈顶出栈,赋值给常量池中#2对应的对象属性(com/wuhao/jvm/object/Bar.j:I) 对应代码j = 2;
        14: getstatic     #3                  // Field java/lang/System.out:Ljava/io/PrintStream;
        17: aload_0
        18: getfield      #2                  // Field j:I
        21: invokevirtual #4                  // Method java/io/PrintStream.println:(I)V
        24: return
      LineNumberTable:
        line 33: 0
        line 27: 4
        line 31: 9
        line 34: 14
        line 35: 24
}
```
编译器会将实例变量直接赋值或者使用实例代码块添加到构造函数中去，并且这些代码会被放在对超类构造函数的调用语句之后。Java要求在实例化类之前，必须先实例化其超类，
 
