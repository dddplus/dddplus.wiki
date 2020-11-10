## Why DDD matters?

Note: 本文只讨论DDD的战术层面，BC/ContextMap等战略层面不在本文范围内。

目标场景：你已经明确了要建设XXX中心，如何使用DDD把它建好的问题。


GoF Design Pattern、EIP、Refactoring、P of EAA等，它们的理念是通过技术手段解决技术问题，并没有根本上解决业务的问题。

DDD是真正解决业务问题的架构思想：
- 把业务设计和业务开发统一，产品同学和研发同学统一
   - 统一在domain层，DDD的精华在这一层
   - 业务专家角色，在互联网领域大部分是缺失的，实际上是谁更懂谁就专家
- 业务和技术解耦
   - 本质上，DDD是把技术从业务中剥离：让业务成为中心，技术成为附属品
      - 技术是为业务服务的
      - 业务是业务，技术是技术，不要搅在一起
      - domain层，是业务核心：不要把业务模型和规则逃逸、泄露到其他层
      - 以领域为核心的分层架构，技术手段通过倒置依赖进行隔离
   - 是面向业务的设计和编程，不是面向数据库的编程，也不是面向技术实现的编程
   - 客观上起到了控制软件复杂度的作用
      - 避免业务逻辑的复杂度与技术实现的复杂度混淆在一起，因为他们的变化维度和关注点不同
   - 把业务逻辑集中到domain一层，使得产品和研发能有一个共同的代码交流场所
      - UL落地到这一层
      - 前提是代码的业务表达力
- 统一并一致的领域建模和代码实现
   - 分析模型和设计模型不再割裂
   - 降低了出现不一致的可能性
- 改变过去`Service + 数据库`技术驱动开发模式
   - 回归业务本质，代码有更强的业务表达能力
   - 沉淀出反映领域知识并聚焦于关键概念的模型
   - 激发研发同学热情，解放研发生产力，不再束手束脚，可以充分发挥面向对象的优势写业务代码
      - OO思想在解决业务问题上是非常理想的不二选择

>Domain Driven Design (DDD) is about mapping business domain concepts into software artifacts.

## 为什么DDD难落地？

由于DDD不是一套框架，而是一种架构思想，所以在代码层面缺乏了足够的约束，导致DDD在实际应用中上手门槛很高，理解上容易产生偏差。

>DDD既不是完全抽象的玄学概念，也不是能够无脑落地的现成公式。

- 框架易学，思想难学
- DDD的最佳实践太少，没有标准
   - DDD给出是结果指导，没有给出过程指导，缺乏可操作性
   - 在实践落地过程中，会发现很多空白需要自己摸索解决，但又不知道是否合理
   - 市场上几乎看不到DDD框架，有的只是一些教学示例
   - 如果你来设计一个DDD框架，你要如何设计呢？
      - DDD，是个思想；落实到框架，你的框架带来哪些价值？
      - 了解一下DDD蓝皮书作者的履历，更能体会DDD的背后逻辑
- DDD核心诉求是业务架构和系统架构形成绑定关系，但它缺乏面向领域的架构体系
   - 不足以支撑复杂项目需求
- DDD落实到代码考验的是研发的面向对象思维
   - DDD其实是OO done right
   - 但长期的面向数据库编程思维，造成书本里学到的面向对象思维能力退化严重
   - 研发落地，很容易走回到老路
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

and

>There should be one-- and preferably only one --obvious way to do it.

## 业务开发框架现状

市场上有很多技术框架，也有一些`low code`甚至`codeless`框架来满足简单业务场景，但开源的解决复杂业务场景问题的业务开发框架，目前是空白。

中台架构，更多停留在思想和方法论上，具体在代码层面如何落地，目前是空白。

DDDplus，一套轻量级业务中台开发框架，填补了这些空白。

## DDDplus

- 以DDD架构思想为本，面向复杂业务场景架构设计
   - 通过代码框架提供足够约束，让DDD不再仅停留在思想层面
   - 降低DDD上手门槛，为研发减负，防止落地偏差
   - 降低复杂度，持续保障业务资产的可沉淀可传承
   - 提供[dddplus-archetype](https://github.com/dddplus/dddplus-archetype)，把最佳实践送到距离研发同学最近的地方
- 14个核心业务抽象(常用的9个)，勾勒出业务中台骨架
   - 中台架构的顶层设计
   - 以不变应万变
   - 研发填空式开发
- 全方位解决业务的不确定性
   - 业务逻辑、流程、逻辑模型、数据模型的扩展、多态体系
   - 框架本身支持再次扩展
   - 扩展业务包，框架底层通过`ClassLoader`机制进行业务隔离，支持不重启热更新
- 支撑中台战略的复杂生态协作
   - 前台、中台解耦
   - 业务隔离
   - InnerSource协同机制
- 完整的解决方案
   - 业务能力演化，业务测试，最佳实践，架构持续防腐，重构的导流验证，绞杀者落地方案等
   - 提供[一套完整的Demo工程](https://github.com/dddplus/dddplus-demo)，手把手真实场景教学

