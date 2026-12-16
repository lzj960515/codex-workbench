# 业务代码统一使用目标结构

[软件开发](../../skills/software-development/SKILL.md)将历史格式的处理归入数据迁移。先核对存量和真实写入方，优先一次性修正或随版本迁移。规模和运行代价要求渐进处理时，读取时转换并回写，分批处理剩余数据。

[设计与实现](../../skills/software-development/references/design-and-implementation.md#完整替换与兼容)说明发布顺序、回滚与清理条件。[独立审查](../../skills/software-development/references/review.md)同时检查迁移依据和临时逻辑的退出。
