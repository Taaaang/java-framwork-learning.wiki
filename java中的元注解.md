# 元注解类型
## @Taget
该注解的主要作用是用来标识该注解的使用位置（比如说针对于类，接口，成员变量，方法参数，注解等）
1. 使用方式:
```java
@Target(ElementType.TYPE)
public @interface MyComponent {
}
```java
2.ElementType枚举包含的类型 
```java
public enum ElementType {
    /** Class, interface (including annotation type), or enum declaration */
    TYPE,

    /** Field declaration (includes enum constants) */
    FIELD,

    /** Method declaration */
    METHOD,

    /** Formal parameter declaration */
    PARAMETER,

    /** Constructor declaration */
    CONSTRUCTOR,

    /** Local variable declaration */
    LOCAL_VARIABLE,

    /** Annotation type declaration */
    ANNOTATION_TYPE,

    /** Package declaration */
    PACKAGE,

    /**
     * Type parameter declaration
     *
     * @since 1.8
     */
    TYPE_PARAMETER,

    /**
     * Use of a type
     *
     * @since 1.8
     */
    TYPE_USE
}
```java

## @Retention