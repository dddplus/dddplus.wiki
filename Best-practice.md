TBD

扩展点对入参、出参、异常等没有规定，但在具体项目里也应充分考虑当前业务抽象度和稳定性。

如果扩展点接口定义了多个方法，那么前台中台的耦合性就增加了，一个方法的接口耦合度低。

业务测试

[如何组织代码的module和package](Package-layout)

最佳实践，不是停留在文档、培训等约束性弱的体系，而是通过[ddd-archetype](https://github.com/dddplus/dddplus-archetype)直接落地到代码。