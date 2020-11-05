# DDDplus 的集成

DDDplus，本身是可以再次扩展的，可以在此基础上继续开发自己的上层框架。

## 集成机制

- [IStartupListner](https://github.com/funkygao/cp-ddd-framework/blob/master/dddplus-runtime/src/main/java/io/github/dddplus/runtime/IStartupListener.java)
   - DDDplus启动的监听机制，可以在此实现你自己的逻辑
- [DomainArtifacts](https://github.com/funkygao/cp-ddd-framework/blob/master/dddplus-runtime/src/main/java/io/github/dddplus/runtime/registry/DomainArtifacts.java)
   - DDDplus把内部的领域抽象，统一通过`DomainArtifacts`对外暴露

## 使用示例

Please visit the [startup demo](https://github.com/dddplus/dddplus-demo/blob/master/order-center-cp/cp-oc-domain/src/main/java/org/example/cp/oms/domain/StartupListener.java).
