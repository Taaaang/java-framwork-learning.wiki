# 完成Bean扫描的support
 该类的主要目的在于提供统一的路径扫描方式
```java
public class MyDefinitionScanner {

    //java的源文件后缀
    private static final String CLASS_FILE_SUFFIX="class";

    /**
     * 扫描指定包路径集合下的文件
     * @param basePackages 包路径集合
     * @return 生成bean定义
     */
    public Set<MyBeanDefinition> doScan(String... basePackages){
        Assert.notEmpty(basePackages,"at least one base package must be specified");
        Set<MyBeanDefinition> myBeanDefinitions=new HashSet<MyBeanDefinition>();
        String[] packages=basePackages;
        int packageLength=packages.length;
        for (int i = 0; i < packageLength; i++) {
            String pkg=packages[i];
            try {
                myBeanDefinitions.addAll(scanPackage(pkg,myBeanDefinitions));
            } catch (IOException e) {
                throw new RuntimeException(String.format("In base package [%s] To load java file failed !",pkg));
            }
        }
        return myBeanDefinitions;
    }

    private Set<MyBeanDefinition> scanPackage(String basePackage,Set<MyBeanDefinition> myBeanDefinitions) throws IOException {
        //查找basePackage下所有的文件路径
        Enumeration<URL> resources = this.getClass().getClassLoader().getResources(basePackage.replace(".", "/"));
        //循环查找路径下所有的java文件并构建成BeanDefinition
        while(resources.hasMoreElements()){
            URL url = resources.nextElement();
            File basePackageFiles=new File(url.getPath());
            File[] files = basePackageFiles.listFiles();
            for (File file : files) {
                //如果是文件夹，则继续向下扫描
                if(file.isDirectory()){
                    scanPackage(basePackage+"."+file.getName(),myBeanDefinitions);
                }else if(file.isFile()){
                    //如果是java文件,则装配为BeanDefinition对象
                    String[] split = file.getName().split("\\.");
                    if(split[split.length-1].equals(CLASS_FILE_SUFFIX)) {
                        myBeanDefinitions.add(buildBeanDefinition(basePackage + "." + split[0]));
                    }
                }
            }
        }

        return myBeanDefinitions;
    }

    public Set<MyBeanDefinition> loadClass(String path){
        Set<MyBeanDefinition> beanDefinitions=new HashSet<>();
        beanDefinitions.add(buildBeanDefinition(path));
        return beanDefinitions;
    }

    /**
     * 扫描指定全限定名的文件
     * @param path 全限定名
     * @return 生成bean定义
     */
    public Set<MyBeanDefinition> loadClass(String... path){
        Set<MyBeanDefinition> beanDefinitions=new HashSet<>();
        for (String s : path) {
            beanDefinitions.add(buildBeanDefinition(s));
        }
        return beanDefinitions;
    }

    /**
     * 根据全限定名,组装bean定义
     * @param clazzName
     * @return
     */
    private MyBeanDefinition buildBeanDefinition(String clazzName){
        try {
            Class<?> aClass = Class.forName(clazzName);
            Annotation[] annotations = aClass.getAnnotations();
            MyBeanDefinition beanDefinition=new MyBeanDefinition(clazzName,annotations,false);
            return beanDefinition;
        } catch (ClassNotFoundException e) {
            throw new RuntimeException(String.format("not found class [%s]",clazzName));
        }
    }

}
```
# 完成注解的定义
这里我提供了两个注解，
```java
一个负责标识哪些类需要生成单例并托管给容器@MyComponent,
/**
 * 参考spring的component注解，主要是标注哪些类是需要被托管的
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface MyComponent {
}
```
```java
另一个负责标识成员变量需要自动装配@MyAutowire,

@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface MyAutowire {
}
```

# 完成BeanDefinition的封装
这里的定义类主要目的是提供一种统一的方式去记录创建bean需要的东西或者是自身属性
```java

/**
 * bean的定义类，主要是用于在运行前期准备时，解析后续创建实例Bean需要的一些信息，类似于Bean的模板信息
 */
@Data
@NoArgsConstructor
@AllArgsConstructor
public class MyBeanDefinition {

    /**
     * Bean的类信息
     * 1.String，类的权限定名
     * 2.Class对象
     */
    private Object beanClass;

    /**
     * 类所拥有的注解
     */
    private Annotation[] annotations;

    /**
     * 是否是托管给容器的Bean信息
     */
    private boolean containsMyComponent;

}

```

# 完成相关PostProcessor的实例化
postProcessor这类SPI接口主要是在程序启动的各个时间去切入做相应的扩展，这里我主要定义两类接口

1.MyBeanFactoryAware接口，功能是在BeanFactory创建完毕后，通知到实例中。
```java
/**
 * beanFactory的通知接口
 */
public interface MyBeanFactoryAware {
    /**
     * 在BeanFactory容器创建完毕后，调用该方法传入容器
     * @param beanFactory
     */
    void setBeanFactory(MyBeanFactory beanFactory);
}
```

2.MySmartBeanPostProcessor接口,功能是在Bean创建完毕后，将bean通知到该实例中。
```java
public interface MySmartBeanPostProcessor {

    /**
     * 在bean创建完毕后，调用该方法，并传入此前创建的bean
     * @param bean
     */
    void postProcessProperties( Object bean);

}
```


# 完成Bean创建流程
创建Bean的方式主要是beanFactory容器提供（根据容器中的BeanDefinition定义去创建Bean）
```java

public Object getBean(String beanName){
        Object o = beanMap.get(beanName);
        //如果为空，代表容器中没有，需要走创建流程
        if(o==null){
            //获取bean定义
            MyBeanDefinition beanDefinition = beanDefinitionConcurrentHashMap.get(beanName);
            if(beanDefinition==null){
                throw new RuntimeException(String.format("not found bean definition [%s]",beanName));
            }
            //构造Bean对象
            Object beanClass = beanDefinition.getBeanClass();
            Class<?> aClass=null;
            if(beanClass instanceof String){
                try {
                    aClass = Class.forName((String) beanDefinition.getBeanClass());
                } catch (ClassNotFoundException e) {
                    throw new RuntimeException(String.format("can not found class [%s] , beanName [%s]",(String)beanDefinition.getBeanClass(),beanName));
                }
            }else if(beanClass instanceof Class){
                aClass= ((Class) beanClass);
            }else {
                throw new RuntimeException(String.format("beanClass type error ! beanName [%s]",beanName));
            }

            if(aClass!=null){
                try {
                    o = aClass.newInstance();
                } catch (InstantiationException e) {
                    throw new RuntimeException(String.format("class[%s] constructed failed!",beanName));
                } catch (IllegalAccessException e) {
                    throw new RuntimeException(String.format("class[%s] constructed failed!",beanName));
                }
                beanMap.put(beanName,o);
                putByClass(o,beanDefinition);
            }
        }
        return o;
    }
```
# 启动的整体流程

```flow
   st=>start: Start
   i=>inputoutput: 输入年份n
   cond1=>condition: n能否被4整除？
   cond2=>condition: n能否被100整除？
   cond3=>condition: n能否被400整除？
   o1=>inputoutput: 输出非闰年
   o2=>inputoutput: 输出非闰年
   o3=>inputoutput: 输出闰年
   o4=>inputoutput: 输出闰年
   e=>end
   st->i->cond1
   cond1(no)->o1->e
   cond1(yes)->cond2
   cond2(no)->o3->e
   cond2(yes)->cond3
   cond3(yes)->o2->e
   cond3(no)->o4->e
```


```java
public MyBeanFactory run(){
        //创建扫描器
        MyDefinitionScanner scanner=new MyDefinitionScanner();
        //创建对应的容器信息
        MyBeanFactory beanFactory=new MyBeanFactory(scanner);
        //准备
        prepareContext(beanFactory);
        //创建
        createContext(beanFactory);
        //通知容器创建完毕
        prepareBeanDefinitionPostProcessor(beanFactory);
        //刷新容器
        refreshContext(beanFactory);

        return beanFactory;
    }

```