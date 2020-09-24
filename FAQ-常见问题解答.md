- [扩展点越来越多了，我怎么管理?](#扩展点越来越多了我怎么管理)
- [什么是具有中台特色的DDD?](#什么是具有中台特色的DDD)

## 扩展点越来越多了，我怎么管理?

扩展点的使用收敛在[DomainAbility](https://github.com/funkygao/cp-ddd-framework/blob/master/cp-ddd-runtime/src/main/java/org/cdf/ddd/annotation/DomainAbility.java)，通过其`tags`进行多级分类管理。

## 什么是具有中台特色的DDD?

- 在`DDD`分层架构的基础上，增加了一个`spec layer`，它是中台与前台协同包(层)
- 各层之间的数据转换，统一使用`MapStruct`