# 元注解的含义
元注解主要是用来说明该注解针对的目标，保持的时期等其他说明。
# 元注解类型
## @Taget
该注解的主要作用是用来标识该注解的使用位置（比如说针对于类，接口，成员变量，方法参数，注解等）
1. 使用方式:
```java
@Target(ElementType.TYPE)
public @interface MyComponent {
}
```
2.ElementType枚举包含的类型 
```java
public enum ElementType {
    /** 类, 接口 (包含注解接口), 或者是枚举类 */
    TYPE,

    /** 成员变量 (包含枚举值) */
    FIELD,

    /** 方法 */
    METHOD,

    /** 方法的入参中 */
    PARAMETER,

    /** 构造方法 */
    CONSTRUCTOR,

    /** 局部变量 */
    LOCAL_VARIABLE,

    /** 注解 */
    ANNOTATION_TYPE,

    /** 包 */
    PACKAGE,

    /**
     * 类型上
     *
     * @since 1.8
     */
    TYPE_PARAMETER,

    /**
     * 以上所有类型
     *
     * @since 1.8
     */
    TYPE_USE
}
```

## @Retention

@Retention注解的作用是标识该注解信息保留到什么时期为止，
* 可以只保留到源文件中(.java)，lombok的@Data等注解，使用的是该级别，因为在编译期就已经帮助我们生产了构造方法，set，get方法，不需要在把该注解的信息带入到后续流程中。
* 或者字节码（.class）中。
* 或者允许加载进虚拟机，在运行时可以读取该注解信息（@Service，@Controller等日常使用都是这个级别，这些注解在运行时需要读取信息并做相关处理）。

1. 使用方式
```java
@Retention(RetentionPolicy.RUNTIME)
public @interface MyComponent {
}
```
2. RetentionPolicy枚举包含的类型

```java
public enum RetentionPolicy {
    /**
     * 注解信息只会在编译前有用，后续将会丢弃.
     */
    SOURCE,

    /**
     * 注解信息将会保存在class文件中，但不会加载到vm中。
     */
    CLASS,

    /**
     * 注解信息在运行时是可见的，可以在程序运行时读取注解中的信息
     */
    RUNTIME
}
```

## @Documented
该注解的作用是允许使用的注解能通过javadoc工具文档化

## @Inherited
子类将自动继承其父类包含该元注解的注解