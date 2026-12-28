# 分发内容与来源

[返回首页](../README.md)

## 两种下载的差别

GitHub 主分支提供技术说明、交互导览、QC-07 示例和校验摘要。**带完整可运行源码的离线发行包**为 Release 中的 `RUA-Agent-Lite-Win64-v1.0.0.zip`。这样可以将 Windows 运行时、网格、依赖与预编译前端放在同一版本中。源码可在解压后直接阅读。

| 路径 | 用途 |
| --- | --- |
| 00-Guide.html、docs/ | 离线工单导览、原理与测试方法 |
| project/start.cmd | 设置独立端口、缓存与启动参数 |
| project/experiment/continuity/candidate54 | 仓储 Python、行为树、前端源码和静态页面、环境、离线运行时 |
| project/rua_g1、rua_relay | G1 U1、U2 仿真场景、双端服务和控制器 |
| project/rua_challenge、rua_showcase、examples | QC-07 仿真、读标控制与 12 组有限的示例回复 |
| SHA256SUMS.txt | ZIP 内文件清单及 SHA-256，不含清单自身 |

发行包没有基础大模型、LoRA、ONNX、训练集、用户数据库、历史相机帧、对话导出、竞赛视频和 API 配置。部分源码仍包含模型接口定义，用来说明完整系统如何分层。Lite 启动器使用本地模式，示例决策不需要联网。

## 第三方声明

- 仓储机器人来自 [MuJoCo Menagerie 中的 Rainbow Robotics RB-Y1](https://github.com/google-deepmind/mujoco_menagerie/tree/c78175e250ba36b0c131b8886bdce64eb77bb22a/rainbow_robotics_rby1)。在原始几何基础上调整了碰撞、夹持、驱动与相机配置。离线包中保留了 `candidate54/robot/upstream/LICENSE`、源文件和 `candidate54/NOTICE.md`。
- [Unitree G1 几何和关节资源](https://github.com/google-deepmind/mujoco_menagerie/tree/0b8773ab17a2472e819ac366cd9f73d4df352435/unitree_g1) 由项目工位代码装配，保留 `project/rua_g1/unitree_g1/LICENSE` 和 `source.json`。Unitree Robotics 的版权声明、再分发条件和免责声明见随附文本。
- Python 发行说明、依赖来源和固定摘要位于 `candidate54/runtime/`。MuJoCo、NumPy、Pillow 等依赖的授权信息随 wheel 分发。预编译网页的 bundled-licenses 中保留 React、Lucide、Three.js 等许可。
- 本次公开发布没有为项目自有代码另行指定开源许可证。第三方材料继续适用各自的许可。使用实机前需要独立的工程验证，此包没有实机接入流程。
