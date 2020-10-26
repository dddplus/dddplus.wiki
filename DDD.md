## Why DDD matters?

GoF Design Pattern、EIP、Refactoring、P of EAA等，它们的理念是通过技术手段解决技术问题，并没有根本上解决业务的问题。

DDD是真正解决业务问题的架构思想：
- 业务和技术解耦
   - 控制软件的复杂性
   - 避免业务逻辑的复杂度与技术实现的复杂度混淆在一起
- 统一并一致的领域建模和代码实现
   - 分析模型和设计模型不再割裂
   - 以领域为核心的分层架构
- 改变过去`Service + 数据库`技术驱动开发模式
   - 回归业务本质，代码有更强的业务表达能力
   - 沉淀出反映领域知识并聚集于关键概念的模型
- 统一语言，代码的业务表达能力高

>Domain Driven Design (DDD) is about mapping business domain concepts into software artifacts.

## 为什么DDD难落地？

由于DDD不是一套框架，而是一种架构思想，所以在代码层面缺乏了足够的约束，导致DDD在实际应用中上手门槛很高，甚至可以说绝大部分人都对它的理解有所偏差。

绝大部分人在实际应用当中仅仅用到了DDD的建模的思想，而其对于整个架构体系的思想无法落地。

- 框架易学，思想难学
- DDD的最佳实践太少，没有标准
   - 在实践落地过程中，会发现很多空白需要自己摸索解决，但又不知道是否合理
- DDD中出现了很多的概念和术语
- DDD需要我们在领域建模花费很多的时间和精力

## 中台特色的DDD

在中台场景下，仅靠DDD是不够的，需要针对中台的特色进行架构补充。

除了DDD解决的业务模型和分层架构外，还需要解决：
- 扩展机制
   - 业务逻辑扩展
   - 业务模型扩展
   - 业务流程扩展
- 业务的多态
- 前中台业务解耦，隔离机制
- 能力的上浮和下沉机制


## Why framework matters?

>If every developer is allowed to implement their own architecture, you can easily end up with lots of optimised but fragmented ideas in the code base. Over time this becomes unmaintainable. It is better to have guidance and direction on how the software should be built into a single defined vision.

>There should be one-- and preferably only one --obvious way to do it.

## 业务开发框架现状

市场上有很多技术框架，也有一些`low code`甚至`codeless`框架来满足简单业务场景，但开源的解决复杂业务场景问题的业务开发框架，目前是空白。

中台架构，更多停留在思想和方法论上，具体在代码层面如何落地，目前是空白。

DDDplus，一套轻量级业务中台开发框架，填补了这些空白。

## DDDplus

- 以DDD架构思想为本
   - 弱化了一些价值不大的概念和术语
   - 降低落地成本，为研发减负
- DDD之上提炼出复杂业务场景的核心抽象
- 全方位解决复杂业务场景的扩展问题
- 它本身也可以再次扩展
   - 该框架提供了为外部输出内部状态机制
   - 之上建立：业务可视化平台
   - 之上建立：监控，服务治理等
- 提供了前、中台解耦的开发和运营模式
- 此外，提供了完整解决方案，持续保证落地质量
