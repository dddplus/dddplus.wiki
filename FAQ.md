- [什么是具有中台特色的DDD?](#什么是具有中台特色的DDD)
- [我的项目不是中台，能使用吗?](#我的项目不是中台能使用吗)
- [如何对扩展点进行统一拦截?](#如何对扩展点进行统一拦截)
- [无法查看首页的中台全景图怎么办?](#无法查看首页的中台全景图怎么办)
- [扩展点越来越多了，我怎么管理?](#扩展点越来越多了我怎么管理)
- [为什么没有监控和治理机制](#为什么没有监控和治理机制)

## 什么是具有中台特色的DDD?

- 在`DDD`分层架构的基础上，增加了一个`spec layer`，它是中台与前台协同包(层)，是`shared kernel`在中台架构下的演进
- 扩展点机制，以及由此基础上构建的步骤编排、个性化属性等机制
- 领域服务，按照粒度大小，被分为3层：
   - IDomainService
   - IDomainStep
   - BaseDomainAbility
- 各层之间的数据转换，统一使用`MapStruct`

## 我的项目不是中台，能使用吗?

如果你的项目复杂，业务场景多，流程长，完全可以使用。但如果只是CRUD操作，那`DDDplus`不能给你带来收益。

## 如何对扩展点进行统一拦截?

典型场景：
- 统一日志记录
- 统计监控

解决方案：
- 自己使用AOP机制，对扩展点的方法进行拦截
- 为扩展点的实现建立base class，通过继承，把统一拦截写到base class里

## 无法查看首页的中台全景图怎么办?

这是因为 `raw.githubusercontent.com` 被墙了，解决办法：

修改hosts文件，添加如下内容：
```
199.232.4.133 raw.githubusercontent.com
```

## 扩展点越来越多了，我怎么管理?

扩展点的使用收敛在[DomainAbility](https://github.com/funkygao/cp-ddd-framework/blob/master/cp-ddd-runtime/src/main/java/org/cdf/ddd/annotation/DomainAbility.java)，通过其`tags`进行多级分类管理。

也有的开发可视化平台进行管理，不过本项目的可视化平台部分不提供开源。

## 为什么没有监控和治理机制

监控和服务治理，不同企业下有自己专有的系统实现，DDDplus没有进行额外工作。

用户可以很容易地通过例如AOP等机制，把监控和治理在DDDplus上层进行扩展。
