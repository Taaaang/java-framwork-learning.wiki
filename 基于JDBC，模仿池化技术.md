在现有框架下（JDBC），如果基于此进行扩张，进行池化。

# 原始管理模式（非池化）

## 思路步骤
<div align="center"><img src="http://assets.processon.com/chart_image/6180c990637689574e8f4bce.png" /></div>

1. 创建DriverManager驱动管理器，用于管理所有的驱动，并统一对外提供服务,提供两种功能，第一获取连接，第二根据SPI按需加载驱动，也就是根据是否引入的厂商的包，比如说引入Mysql的驱动包，Oracle的驱动包，那么就会根据这两个提供的配置文件加载驱动。

```java
/**
 * 驱动管理器，提供统一的获取连接入口
 */
public class MyDriverManager {

    /**
     * 驱动容器，用于存放注册的驱动
     */
    private final static CopyOnWriteArrayList<IMyDriver> registeredDrivers = new CopyOnWriteArrayList<>();

    static {
        //加载引入的驱动
        loadInitialDrivers();
    }

    //禁止创建实例
    private MyDriverManager(){};

    /**
     * 获取连接
     * @param url
     * @return 连接对象
     * @throws SQLException
     */
    public static Connection getConnection(String url) throws SQLException {
        SQLException sqlException=null;
        for (IMyDriver registeredDriver : registeredDrivers) {
            try {
                if(registeredDriver.acceptsURL(url)){
                    return registeredDriver.connect(url);
                }
            } catch (SQLException e) {
                sqlException=e;
            }
        }
        if(sqlException!=null){
            throw sqlException;
        }
        throw new RuntimeException(String.format("no suitable driver found for url:%s!",url));
    }

    /**
     * 注册驱动
     * @param driver 各种厂商的驱动实现
     */
    public static void registerDriver(IMyDriver driver){
        if(driver!=null){
            registeredDrivers.addIfAbsent(driver);
        }else {
            throw new NullPointerException();
        }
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

2. 定义驱动的相应规范,具体实现由对应厂商去实现，这样对于使用方来说就避免了硬编码，在更换对应数据源时只需要引入相应的数据包就可以完成了。

```java

/**
 * 定义连接对象的规范
 */
public interface IMyDriver {

    /**
     * 提供连接方法，
     * @param url
     * @return 连接对象
     * @throws SQLException
     */
    Connection connect(String url)
            throws SQLException;

    /**
     * 判断该url是否是连接对象可以处理的
     * @param url
     * @return true：可以连接，false：不可以连接
     * @throws SQLException
     */
    boolean acceptsURL(String url) throws SQLException;

}

```

3.厂商具体实现自己的驱动，并写入配置文件
在示例中，有A1，B1两个厂商，提供自己的驱动

```java 

/**
 * A1厂商提供的驱动
 */
public class MyA1Driver implements IMyDriver {
    //定义协议的标识符
    private static final String ACCEPT_PREFIX="a1";

    static {
        MyDriverManager.registerDriver(new MyA1Driver());
    }


    @Override
    public Connection connect(String url) throws SQLException {
        /**
         * 这里主要分析，jdbc的池化方案，就简化为获取连接就行了。
         */
        System.out.println("获取A1驱动！");
        return new MyA1Connection();
    }

    @Override
    public boolean acceptsURL(String url) throws SQLException {
        String[] split = url.split(":");
        if(split.length<3){
            return false;
        }
        return split[1].equals(ACCEPT_PREFIX);
    }
}

/**
 * B1厂商提供的驱动
 */
public class MyB1Driver implements IMyDriver {
    //定义协议的标识符
    private static final String ACCEPT_PREFIX="b1";

    static {
        MyDriverManager.registerDriver(new MyB1Driver());
    }

    @Override
    public Connection connect(String url) throws SQLException {
        /**
         * 这里主要分析，jdbc的池化方案，就简化为获取连接就行了。
         */
        System.out.println("获取B1驱动！");
        return new MyA1Connection();
    }

    @Override
    public boolean acceptsURL(String url) throws SQLException {
        String[] split = url.split(":");
        if(split.length<3){
            return false;
        }
        return split[1].equals(ACCEPT_PREFIX);
    }
}

```
在Resources的META-INF.services.接口中配置自己的实现
```java
per.java.jdbc.standalone.MyA1Driver
per.java.jdbc.standalone.MyB1Driver
```
这里我将厂商的实现放在了统一个文件中，实际上会由各自包内自己引入

## 使用

```java
public class Starter {
    
    public static void main(String[] args) throws SQLException {
        String a1Url="jdbc:a1:xxxxxxx";
        String b1Url="jdbc:b1:xxxxxxx";

        Connection a1Con = MyDriverManager.getConnection(a1Url);
        Connection b1Con = MyDriverManager.getConnection(b1Url);

    }
    
}

```
通过统一入口MyDriverManager.getConnection(url)去获取连接对象。
到此，原始的管理方案已完毕，后续将在其基础上进行池化（参照Druid）
