[![Freon · Java / Linux / Security](./freon.png)](https://1ov3.me/)

**Freon · 软件工程（安全软件方向）在读**

关注 Java 后端开发与应用安全。近期的工程实践集中在并发请求下的数据一致性、网络中断后的状态恢复，以及权限变更后的会话管理。

[个人网站](https://1ov3.me/)　·　[算法题解](https://1ov3.me/solutions/)　·　[摄影记录](https://1ov3.me/posts/)

## [ExamFlow](https://github.com/Freon793/ExamFlow)　局域网考试与题库系统

`Java 17`　`TCP Socket`　`JDBC`　`MySQL 8`　`JUnit 5`

在这项 Java 课程设计中，我负责系统架构设计与核心模块开发。系统将通信协议、客户端和服务端拆分为三个 Maven 模块，覆盖教师组卷、学生作答、收卷判分和成绩复核。

- **[多约束组卷](https://github.com/Freon793/ExamFlow/blob/main/exam-server/src/main/java/examflow/server/service/RandomPaperGenerator.java)**　优先为题源较少的知识点分配题位。启用难度分布、章节占比等优化目标后，生成 5 份候选卷，推荐得分最高的一份并展示各项偏差。
- **[断线续考](https://github.com/Freon793/ExamFlow/blob/main/exam-client/src/main/java/examflow/client/view/AnswerView.java)**　客户端在本地暂存答案，断网期间仍可作答。重新登录后仅补传较新版本，避免迟到的更新覆盖最新答案。
- **[交卷幂等性](https://github.com/Freon793/ExamFlow/blob/main/exam-server/src/main/java/examflow/server/service/SubmissionService.java)**　主动交卷和定时收卷按相同顺序加锁，在同一事务内写入得分与提交状态。两者同时触发时只判分一次，重复请求返回原回执。

[演示题库与运行说明 →](https://github.com/Freon793/ExamFlow/blob/main/demo/README.md)

## 其他公开项目

**[moonopt](https://github.com/Freon793/moonopt)　·　MoonBit 线性与整数规划求解器**

支持 MPS / LP 模型与求解结果的独立校验。[运输示例](https://github.com/Freon793/moonopt/blob/main/examples/scenarios/README.md)对比了运价调整后的两种方案。在同一组新运价下，重新分配运量将运输成本从 20 降至 18。

**[AutoTyper](https://github.com/Freon793/AutoTyper)　·　Rust / Windows 文本输入工具**

针对部分输入框无法粘贴长文本的限制，我提出可调速的逐字符录入方案，主要代码由 AI 生成。[使用手册](https://github.com/Freon793/AutoTyper/blob/main/docs/USAGE.md)提供图形界面和命令行操作示例。

**[word-frequency-search](https://github.com/Freon793/word-frequency-search)　·　C++ 英文词频统计与检索**

对比 6 种检索策略的建表成本。相同样例下，顺序表和单链表分别比较了 391 次和 566 次，差异来自新词插入位置与词频分布。[实测分析](https://github.com/Freon793/word-frequency-search#六种策略的实测结果) · [自动化测试](https://github.com/Freon793/word-frequency-search/blob/main/tests/check.py)

## 在研项目

- **MailVela · Java 后端**　使用 Spring Boot 与 MyBatis 重构员工账号模块。管理请求按用户 ID 重新核验权限，确保账号降权后，原会话无法继续执行管理操作。
- **Sentinel · Linux 运维**　在 openEuler 上搭建管理、Web 和数据库三个节点，完成网络连通性与时钟同步验证，正在部署网站及其数据库。

## 算法笔记

根据个人解题思路与代码撰写，由 AI 辅助整理。

[归并排序与逆序对](https://1ov3.me/solutions/p1774/)　·　[回文串与区间动态规划](https://1ov3.me/solutions/p1435/)　·　[分组背包的状态转移](https://1ov3.me/solutions/p1757/)
