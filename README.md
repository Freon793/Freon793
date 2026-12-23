[![Freon · Java / Linux / Security](./freon.png)](https://1ov3.me/)

我是 **Freon**，软件工程（安全软件方向）在读。最近在用 Java 写服务端，也在用三台 openEuler 虚拟机搭建网站，练习部署和故障排查。

[个人小站](https://1ov3.me/) · [算法题解](https://1ov3.me/solutions/) · [旅行影像](https://1ov3.me/posts/)

## 公开项目

### [ExamFlow](https://github.com/Freon793/ExamFlow) · 局域网考试系统

两台客户端同时提交同一个激活码，怎样保证只有一次成功？服务端先校验学生信息，再用一条带条件的 SQL 更新账号状态并清空激活码。只有更新了恰好一行，客户端才会收到成功响应。

这是我的 Java 课程设计。目前完成了账号管理和 TCP 通信，组卷与答题还在计划中。

[Java 账号服务](https://github.com/Freon793/ExamFlow/blob/8697199ac8357ce08a1b8672c67789c5f6f676d7/exam-server/src/main/java/examflow/server/service/AccountService.java#L62-L75) · [MyBatis 条件更新](https://github.com/Freon793/ExamFlow/blob/8697199ac8357ce08a1b8672c67789c5f6f676d7/exam-server/src/main/resources/examflow/server/dao/AccountMapper.xml#L28-L33)

### [moonopt](https://github.com/Freon793/moonopt) · MoonBit 线性与整数规划求解器

运价变了，原来的运输路线还划算吗？在[两家工厂、两个客户的示例](https://github.com/Freon793/moonopt/blob/main/examples/scenarios/README.md)里，按新运价走原路线要花 20，重新分配运量后只要 18。示例里有模型、运行命令和预期结果。

### [AutoTyper](https://github.com/Freon793/AutoTyper) · Windows 文本输入工具

我和朋友偶尔需要在不支持粘贴的输入框里录入长文本。我提出了逐字输入的需求，用 AI 生成了主要代码。当前版本用 Rust 实现。[使用手册](https://github.com/Freon793/AutoTyper/blob/main/docs/USAGE.md)

### [word-frequency-search](https://github.com/Freon793/word-frequency-search) · C++ 英文词频统计与检索

同样从头查找，为什么顺序表比较了 391 次，链表却用了 566 次？在这份 49 词的样例里，最常见的 `the` 很早就出现了。顺序表把新词追加到末尾，`the` 一直靠前。链表把新词插到表头，`the` 就越来越靠后。

这份数据结构课设用 6 种策略统计同一段英文，得到的词频表完全一致。[查看实测对比](https://github.com/Freon793/word-frequency-search#六种策略的实测结果) · [自动化测试](https://github.com/Freon793/word-frequency-search/blob/main/tests/check.py)

## 最近在学

- **MailVela** · 用 Spring Boot 重构外贸函电平台的账号模块。管理员被降权后，下一次请求就会重新校验权限。已通过 8 项异常处理测试和 5 项 MySQL 数据访问测试。
- **Sentinel** · 为管理、Web 和数据库分别搭建了独立节点。已验证重启后的网络连通性和节点时钟同步，正在配置 MySQL。

## 算法笔记

我先写出解题思路和代码，再用 AI 协助整理成文章。

- [归并排序为什么可以一次数出一批逆序对？](https://1ov3.me/solutions/p1774/) · P1774
- [最少插入多少个字符才能得到回文串？](https://1ov3.me/solutions/p1435/) · P1435
- [分组背包的三层循环，换个顺序会怎样？](https://1ov3.me/solutions/p1757/) · P1757
