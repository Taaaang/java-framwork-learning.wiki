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

