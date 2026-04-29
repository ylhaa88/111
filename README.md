# 111
我构建了一个“代码仓库技术债考古与自动修复 Agent”，用于解决项目中技术债发现慢、修复分散、人工 Review 成本高的问题。系统会自动扫描 GitHub 仓库中的历史代码、依赖文件、测试覆盖情况和 issue 记录，识别重复逻辑、过期依赖、低覆盖模块、复杂函数和潜在坏味道。  整个工作流包含 5 个核心模块：Repo Scanner Agent 负责读取仓库结构并定位高风险代码；Debt Analyst Agent 根据复杂度、依赖版本、测试缺口等维度生成技术债报告；Refactor Planner Agent 将问题拆成可执行修复步骤；Code Writer Agent 自动修改代码、补充类型标注和单元测试；
