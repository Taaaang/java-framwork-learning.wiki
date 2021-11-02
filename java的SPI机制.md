# 什么是SPI
SPI机制(Service Provider Interface)主要目的开发者，根据自身需求定义一些规范接口提供给第三方去实现，这样就可以动态扩展组件，实现可插拔式接入。


# 使用方式
1.主要工具类ServiceLoader，通过该工具类可以获取到SPI的实现集合
2.在META-INF.services下记录的SPI实现全限定名

**注意:ServiceLoader中使用的集合是非线程安全的，紧慎使用**
```java
    // Cached providers, in instantiation order
    private LinkedHashMap<String,S> providers = new LinkedHashMap<>();
```


# 范例
该范例在My-jdbc中,涉及的类IMyDriver接口，MyDriverManager类，resources中的META-INF.services文件

```java
public class MyDriverManager {
    static {
        //加载引入的驱动
        loadInitialDrivers();
    }

    /**
     * 基于SPI机制加载引入的驱动
     */
    private static void loadInitialDrivers(){
        ServiceLoader<IMyDriver> load = ServiceLoader.load(IMyDriver.class);
        Iterator<IMyDriver> iterator = load.iterator();
        while (iterator.hasNext()){
            iterator.next();
        }
    }
}

```

META-INF.services.per.java.jdbc.standalone.IMyDriver文件
```java
per.java.jdbc.standalone.MyA1Driver
per.java.jdbc.standalone.MyB1Driver
```


