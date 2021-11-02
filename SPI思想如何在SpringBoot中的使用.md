# 按照JAVA中spi的使用方式
1. 需要一个工具类ServiceLoader去帮助我们获得接口的实现
2. 需要一个配置文件去帮我标识有哪些实现

# 基于上述两步，在SpringBoot中我们也可以转换成对应的两步
1. 继承ApplicationContextAware接口（在SpringBoot中Aware后缀的都是对前面对象的创建完毕后的通知，帮助与获取前面的对象，格式xxxxAware，而xxxx就是你需要获取的对象，），而我们知道ApplicationContext就是spring的容器对象，帮助我们管理所有托管的对象，也就类比于上面的ServiceLoader。

2. 在对应实现上打上@Component（标识该对象需要托管给spring容器，@Service,@Repository,这些注解其实都继承@Component注解）

```java

@Service
public class MyService implements ApplicationContextAware {

    @Override
    public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
        //获取我们制定的SPI接口的实现对象
        //key:类名称,value:实现对象， 当前例子中key:MyASPI，MyBSPI
        Map<String, IMySPI> beansOfType = applicationContext.getBeansOfType(IMySPI.class);
    }
}


@Component
public class MyASPI implements IMySPI {
    @Override
    public void toDo() {
        System.out.println("你好，我是A SPI");
    }
}

@Component
public class MyBSPI implements IMySPI {
    @Override
    public void toDo() {
        System.out.println("你好，我是B SPI");
    }
}
```
# 对比
可以看到java中的SPI工具只能进行迭代获取，无法直接根据BeanName获取到想要的对象，而SpringBoot容器提供了更便捷的方式，帮助我们进行相应的获取。
