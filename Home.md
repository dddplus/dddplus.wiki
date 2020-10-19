# How to use this framework?

## 推荐步骤

- 🎈 了解 [Why we need this framework](https://github.com/funkygao/cp-ddd-framework/wiki/Why-we-need-this-framework)
   - 该框架产生的背景，解决的痛点
   - 了解它的来龙去脉，你会更理解其背后的设计逻辑
   - 快速识别你是否需要它
- 🎈 学习 [快速理解DDD](https://github.com/funkygao/cp-ddd-framework/wiki/DDD)
   - DDD核心价值，为什么落地难，我们如何解决的
- 🎈 知晓 [DDDplus框架本质](https://github.com/funkygao/cp-ddd-framework/wiki/Framework)
- 🎈 阅读 [Quickstart](https://github.com/funkygao/cp-ddd-framework/wiki/Quickstart)
   - 核心逻辑和背后的设计思想
   - 懵懵懂懂是正常的，此时还没有形成系统性认知
- 🎈 掌握 [核心抽象类图](http://www.plantuml.com/plantuml/svg/XLHDRnCn4BtxLunwQW-fn3LQLIq4f1v0LSiTJUn9rehNZkpPfAZqlpDE7DWF8tAAvxrvyxttYJ5otpcLTjRlCM87BNfpZ9QPF6pG9HfWgKKJZjPlc-PekVrnVj_T0SUUbACD0mU8Tjio61j9imrUgJtg7Mu9dbo_jHwQvek8aRYzAP2VzKnnWvhWyT6GPyi_doa5Tw0unLUXG-i_lpBv9D9JE0V0jQEf_Mimv1wOKRSTUHR_cJ1fQ-Y5QPykg7QO4ZmX2ycFB94zHVMkb0zCSDK6XaWkeCcnhm0JVFkWIh6tj_cXPZMyK3nOJHL0Sb23_x04UYNTCrtV3DdFT0Yx773eLZ6AVmpEhMK68l2dHT3yMYnc3PtXiu5KUddASEz4HmBKyKZUK1GOruaZQeRIQjBVgHDVfh_GHqmb_uUrTH9SpImYkIM-f2rngvIDZUc_94CRxDs8DijjD8FLQYNljyJ8LhzB46-AMXqygGaqsR4SkXWAFksrC3fatLwNAPqwUwFKU8FAeEhBKy3ghinLAfrNqmqfYkDQwgpgtStBF7FBdVqJBaTN6M4ZiBHzN7QnLHAhbRa45pGoLVYBnTqbjoMiPPnrIiclKDIdu5au525BeybNbSzZY6ItixsGb2egyjR1a2fnotCUkDWh-vgr1_rOGeYwfSHHG7LFtkHl_cy0)
   - 掌握这个框架的世界观，心智模型
   - 结合前几步的积累，再看这个类图应该产生共鸣
- 🎈 运行 [使用该框架实现的一套订单履约中台](https://github.com/dddplus/dddplus-demo)
   - 先了解 [示例项目说明](https://github.com/funkygao/cp-ddd-framework/wiki/The-Demo)
   - 把它跑起来，观察日志，也可以设断点单步跟踪
- 🎈 参考 [FAQ](https://github.com/funkygao/cp-ddd-framework/wiki/FAQ)
- 🎈 深入 [最佳实践](https://github.com/funkygao/cp-ddd-framework/wiki/Best-practice)
- 🎈 预知 [架构演进](https://github.com/funkygao/cp-ddd-framework/wiki/Evolvement)
   - 运筹帷幄

至此，你应该对该框架有了50%的认知，可以用它来为你服务了！

关于扩展点，还想[多说一句](https://github.com/funkygao/cp-ddd-framework/wiki/Extension)。

## 为你所用

接下来，是你需要做的工作：
- 梳理业务
- 业务抽象
   - 提炼扩展点 `IDomainExtension`
   - 领域步骤 `IDomainStep`
   - 模型扩展 `IModelAttachmentExt`
- 实现自己的`IDomainModel`，建立自己业务的领域模型
   - 异常机制
   - 错误码规范
   - 核心域和支撑域及交互
   - `IDomainService`体系
- 实现类似 [Demo项目](https://github.com/dddplus/dddplus-demo) 的分层架构
- 建立自己的平台规范，赋能前中台协同
- 如果需要
   - Plugin治理：灰度，版本，回滚，审计，追溯，etc
   - 业务模型的可视化和配置化

这样，通过该框架的抽象、规范、机制和支撑，就能够搭建起属于你的复杂多变的业务中台。

Yes! 该框架的目标就是让你的业务开发始终有个顶层设计指导，让业务开发变成填空题，而不是综合题。

## Soon later

经过一段时间，你通过这个框架把业务系统建起来了，也跑得不错，但马上你会遇到一些新的问题。

是时候看看 [完整解决方案](https://github.com/funkygao/cp-ddd-framework/wiki/Total-solution) 了。。。

Good luck!
