<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-zh-dark.svg">
  <img alt="Xiaowei Rong：机器人软件、控制、实验" src="assets/banner-zh-light.svg" width="100%">
</picture>

<p align="center"><a href="https://github.com/feizaodemon">English</a> · <b>简体中文</b></p>

专注端到端机械臂软件开发：覆盖识别与监督逻辑、Franka 机械臂的笛卡尔与力矩控制，以及用于定量验证的仿真测试与真机实验。

**项目案例详解（含两项私有项目）：** [feizaodemon.github.io/feizaodemon/zh/](https://feizaodemon.github.io/feizaodemon/zh/)

## 代表项目

### [MuJoCo 阻抗控制：Franka FR3](https://github.com/feizaodemon/mujoco-impedance-control)

基于纯 NumPy 与 MuJoCo，从零实现 7 自由度 Franka FR3 仿真机械臂的力矩级笛卡尔阻抗控制与阻尼最小二乘逆运动学（无 ROS 依赖）。

<p align="center"><a href="https://github.com/feizaodemon/mujoco-impedance-control"><img src="assets/mujoco-impedance-eight.gif" alt="仿真 FR3 在笛卡尔阻抗控制下跟踪八字轨迹，并在 15 N 推力下柔顺让开" width="75%"></a></p>

<p>
  <img alt="仿真：八字轨迹 RMS 误差 1.02 mm" src="https://img.shields.io/badge/%E4%BB%BF%E7%9C%9F%20%C2%B7%20%E5%85%AB%E5%AD%97%E8%BD%A8%E8%BF%B9%20RMS-1.02%20mm-0f9488?style=flat-square">
  <img alt="仿真：15 N 推力下的位移为设定柔顺度 F/K 的 98%" src="https://img.shields.io/badge/%E4%BB%BF%E7%9C%9F%20%C2%B7%2015%20N%20%E6%8E%A8%E5%8A%9B-F%2FK%20%E7%9A%84%2098%25-0f9488?style=flat-square">
  <img alt="仿真：DLS-IK 基线刚度约为 12 倍" src="https://img.shields.io/badge/%E4%BB%BF%E7%9C%9F%20%C2%B7%20DLS--IK%20%E5%9F%BA%E7%BA%BF-%E5%88%9A%E5%BA%A6%E7%BA%A6%2012%20%E5%80%8D-0f9488?style=flat-square">
  <img alt="27 个测试、ruff、Python 3.10 到 3.13 的 CI" src="https://img.shields.io/badge/CI-27%20%E4%B8%AA%E6%B5%8B%E8%AF%95%20%C2%B7%20ruff%20%C2%B7%20py3.10%E2%80%933.13-c47a00?style=flat-square">
</p>

- **从原理实现阻抗控制**：包含任务空间惯量、按轴缩放阻尼、加速度前馈、动力学一致零空间姿态任务与库仑摩擦前馈，在 MuJoCo Menagerie FR3 模型上以 1 kHz 运行。
- **可量化的柔顺行为**：末端受 15 N 外力推挤时让位 18.5 mm（理论设定 F/K = 18.75 mm）；作为对照，刚性 DLS-IK + 计算力矩基线的轨迹跟踪误差相近（RMS 1.21 mm），但仅让位 1.5 mm。
- **透明的误差拆解**：关闭摩擦前馈后跟踪误差升至 10.4 mm，表明关节摩擦是主要误差来源；1.02 mm 的结果依赖模型精确摩擦参数，属于仿真最优边界。

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white">
  <img alt="MuJoCo" src="https://img.shields.io/badge/MuJoCo-4B5563?style=flat-square">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
</p>

[结果与方法（英文）](https://github.com/feizaodemon/mujoco-impedance-control#results) · <sub>以上数据均来自 MuJoCo 仿真，尚未在真机上运行。</sub>

### [磁性轨迹机器人交互系统（Magnetic Trajectory Robot Interface）](https://github.com/feizaodemon/magnetic-trajectory-robot-interface)

在磁性画板或鼠标上绘制符号：系统识别轨迹并等待操作员明确确认，确认后才向机器人下发对应任务。

<p align="center"><a href="https://github.com/feizaodemon/magnetic-trajectory-robot-interface"><img src="assets/mtri-task-gazebo.gif" alt="画符号、识别、确认，Gazebo 中的机器人执行任务" width="100%"></a></p>

<p>
  <img alt="留一法 Top-1：100%" src="https://img.shields.io/badge/%E7%95%99%E4%B8%80%E6%B3%95%20Top--1-100%25-0f9488?style=flat-square">
  <img alt="单次识别约 83 ms" src="https://img.shields.io/badge/%E5%8D%95%E6%AC%A1%E8%AF%86%E5%88%AB-~83%20ms-0f9488?style=flat-square">
  <img alt="模板库：124 个模板、8 个符号" src="https://img.shields.io/badge/%E6%A8%A1%E6%9D%BF%E5%BA%93-124%20%E4%B8%AA%E6%A8%A1%E6%9D%BF%20%C2%B7%208%20%E4%B8%AA%E7%AC%A6%E5%8F%B7-0f9488?style=flat-square">
  <img alt="CI：8 个任务，含无界面 Gazebo 冒烟测试" src="https://img.shields.io/badge/CI-8%20%E4%B8%AA%E4%BB%BB%E5%8A%A1%EF%BC%88%E5%90%AB%20Gazebo%20%E5%86%92%E7%83%9F%E6%B5%8B%E8%AF%95%EF%BC%89-c47a00?style=flat-square">
</p>

- **从手势到任务**：基于 DTW 模板库对笔迹与鼠标轨迹排序，通过置信度与间距门限过滤模糊输入，并在噪声、旋转与截断扰动下与 5 种备选识别器做了基准对比。
- **确认门控执行**：识别、确认、调度与执行拆分为四个独立 ROS 节点；仅调度节点拥有下发指令的权限，且必须经过操作员显式确认。
- **一套核心，双后端适配**：基于阻尼最小二乘逆运动学的 C++ 笛卡尔控制核心，同时适配 Gazebo Panda 仿真与 Franka FR3 实机后端。

<p>
  <img alt="ROS Noetic" src="https://img.shields.io/badge/ROS%20Noetic-22314E?style=flat-square&logo=ros&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="Gazebo" src="https://img.shields.io/badge/Gazebo-F58113?style=flat-square">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

[在浏览器里试用识别器](https://feizaodemon.github.io/magnetic-trajectory-robot-interface/) · [设计决策（英文）](https://github.com/feizaodemon/magnetic-trajectory-robot-interface/blob/main/docs/DESIGN_DECISIONS.md)

## 其他项目

<sub>以下项目为私有仓库（团队科研与课程项目），因此在此仅作文字简介，不提供仓库链接。两项均有完整的[项目案例页](https://feizaodemon.github.io/feizaodemon/zh/)。</sub>

<table>
<tr>
<td width="50%" valign="top">

**高斯过程力矩补偿**<br>
<sub>团队科研项目 · 私有仓库</sub><br>
<img alt="ROS 2 Humble" src="https://img.shields.io/badge/ROS%202%20Humble-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"> <img alt="Franka Panda" src="https://img.shields.io/badge/Franka%20Panda-374151?style=flat-square">

用高斯过程学习 Franka Panda 的关节力矩残差，将经缩放与限幅后的补偿量反馈至阻抗控制器。

**个人负责：**
- 核心代码开发，实现支持冻结 GP（frozen GP）对照实验的运行开关
- 分阶段实验室真机测试，编写各阶段测试方案与实验报告
- 离线对比分析，评估在线 GP 与历史残差数据库的补偿效果

</td>
<td width="50%" valign="top">

**机器人操作课程项目**<br>
<sub>4 人小组项目 · 私有仓库</sub><br>
<img alt="ROS 2 Humble" src="https://img.shields.io/badge/ROS%202%20Humble-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white"> <img alt="ros2_control" src="https://img.shields.io/badge/ros2__control-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white">

四项基于 Franka（FR3 / Panda）与 UR5e 的机械臂项目，均参与代码开发与真机测试：

- FR3 实机远心点（RCM）约束下的任务优先级逆运动学
- 手动示教轨迹的自定义关节阻抗力矩控制器回放
- 基于视觉触发的按钮按压任务
- SVG 绘图节拍分析，定位仿真 77 s 与实机约 180 s 的耗时差异原因

</td>
</tr>
</table>

## 技术栈

| 领域 | 工具 |
| --- | --- |
| **机器人与仿真** | <img alt="ROS / ROS 2" src="https://img.shields.io/badge/ROS%20%2F%20ROS%202-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="ros2_control" src="https://img.shields.io/badge/ros2__control-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="MuJoCo" src="https://img.shields.io/badge/MuJoCo-4B5563?style=flat-square"> <img alt="Gazebo" src="https://img.shields.io/badge/Gazebo-F58113?style=flat-square"> |
| **语言与数值计算** | <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="Eigen" src="https://img.shields.io/badge/Eigen-5B6B8C?style=flat-square"> <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"> <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"> |
| **构建、测试与环境** | <img alt="CMake" src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white"> <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"> <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"> <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"> <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"> |
