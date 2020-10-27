# DDDplus 的插件管理

基于`ClassLoader`实现的业务模块隔离，但底层的类加载机制对研发透明，由`DDDplus`框架实现。

## Plugin Jar

Plugin Jar是可以被动态加载的Jar，DDDplus里定义为“业务扩展包”，它有两种形式：
- (Pattern + Extension) 
- (Partner + Extension)

每个Plugin Jar可以有独立的Spring上下文，通过上下文的隔离，让不同模块之间的 Bean 的引用无法直接进行，达到模块在运行时的隔离。

![](https://github.com/funkygao/cp-ddd-framework/blob/master/doc/assets/img/plugin.png)

## 回滚速度

### 传统的回滚

```
构建
打包
发布
容器启动
组件加载
```

### 插件的回滚

```
Container常驻内存
Container.loadPlugin
```

TBD
