# RUA Agent Lite

**从一句工单到一棵能改、能跑、能验收的行为树。** 在 Windows 上复现仓储搬运和 Unitree G1 工业任务。Agent 负责任务和改树，Skydive 负责仿真操作，两端分开运行。

[**下载 Windows x64 离线包**](https://github.com/G-SpaceFlow/RUA-Agent-Lite/releases/download/v1.0.0/RUA-Agent-Lite-Win64-v1.0.0.zip) · [版本与校验](https://github.com/G-SpaceFlow/RUA-Agent-Lite/releases/tag/v1.0.0) · [设计原理](docs/architecture.md) · [复现实验](docs/reproduce.md)

![MuJoCo 中的 Unitree G1 横向来料开箱工位](docs/g1-u1.png)

### 从这里开始

1. 从 Release 下载以 **Win64** 命名的 ZIP，右键全部解压到本地短路径，例如 `D:\RUA`。仓库首页的 Code → Download ZIP 用于阅读文档与示例，**完整仿真源码、机器人几何资源和离线运行时都在 Release 附件中**。
2. 双击 `06-SelfTest.cmd`。首次启动会在当前 Windows 用户目录准备 Python 和 MuJoCo。看到 `Simulation self-check passed.` 后关闭自检窗口。
3. 双击 `01-Agent.cmd`，输入 **把东侧的两个纸箱搬到西侧码垛区**，点「生成树」。确认树中只有一个任务，再点「自动执行」。允许打开本机 Skydive 页面，观察两个不同实例的交付回执。
4. 想先看原理，可以直接打开 `00-Guide.html`。展开 G1 的真实工单，逐次切换 QC-07 观测，看下一步命令怎样变动。

| 入口 | 可复现的内容 | 决策方式 |
| --- | --- | --- |
| 01-Agent / 02-Skydive | RB-Y1 M 仓储、节点编辑、交接、失败恢复、记录复用 | 本地语法与技能模板 |
| 03-G1-U1 | 横向纸箱、划带、开盖、验货与异常来料 | 预置工单与现场复核 |
| 04-G1-U2 | 地面抱取、搬到开箱工位、开箱、再抱到放置区 | 三地点技能序列与反馈控制 |
| 05-QC07 | 读标后目标不符、重新寻找移位纸箱、保留正确实例 | 已记录的模型回复与重新运行的 MuJoCo |
| 06-SelfTest / 07-Stop | 临时场景回归测试、关闭仓储与开箱服务 | 离线校验 |

### 为什么要分四层

“搬两个箱子”只有一个目标。地点决定在哪里能完成某个行为，行为决定哪些动作可以组合重复，动作负责报告是否生效。夹取失败时可以先调整抓取，保留已交付的第一个箱子。只有较低层的调整不足以恢复时，才需要扩大修改范围。详见[作者的拆分约定](docs/RUA.md)和[实现说明](docs/architecture.md)。

### 运行边界

- 适用于 Windows x64、有可用 OpenGL 驱动的图形桌面和现代浏览器。离线包带 Python 3.12.16、MuJoCo 3.10.0 和编译好的前端。日常运行无需 Node.js、CUDA、API 密钥或单独安装 Python。
- **无学习权重**。没有千问、LoRA、神经网络编码器或在线推理服务。保留仿真所需的机器人三维模型、物理参数、预设和少量示例决策。有限语法无法理解所有自然语言。
- **仅限仿真**。Skydive 是项目的执行工作台。实验结果描述指定场景下的行为，不代表实机性能、陌生指令泛化率或生产安全认证。
- [发布内容及第三方声明](docs/contents.md) · [SHA-256 文件](https://github.com/G-SpaceFlow/RUA-Agent-Lite/releases/download/v1.0.0/RUA-Agent-Lite-Win64-v1.0.0.sha256)
