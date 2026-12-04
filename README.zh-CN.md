<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-zh-dark.svg">
  <img alt="Xiaowei Rong：机器人软件、控制、实验" src="assets/banner-zh-light.svg" width="100%">
</picture>

<p align="center"><a href="https://github.com/feizaodemon">English</a> · <b>简体中文</b></p>

我做端到端的机器人软件：识别与监督逻辑、Franka 机械臂上的笛卡尔控制和力矩控制，以及验证它们是否真正有效的实验和测试。

**三个项目（包括私有项目）的案例介绍：** [feizaodemon.github.io/feizaodemon/zh/](https://feizaodemon.github.io/feizaodemon/zh/)

## 代表项目

### [磁性轨迹机器人交互系统（Magnetic Trajectory Robot Interface）](https://github.com/feizaodemon/magnetic-trajectory-robot-interface)

在磁性画板上或用鼠标画一个符号，系统识别后由操作员确认，确认之后机器人才执行对应任务。

<a href="https://github.com/feizaodemon/magnetic-trajectory-robot-interface"><img src="assets/mtri-task-gazebo.gif" alt="画符号、识别、确认，Gazebo 中的机器人执行任务" width="100%"></a>

<p>
  <img alt="留一法 Top-1：100%" src="https://img.shields.io/badge/%E7%95%99%E4%B8%80%E6%B3%95%20Top--1-100%25-0f9488?style=flat-square">
  <img alt="单次识别约 83 ms" src="https://img.shields.io/badge/%E5%8D%95%E6%AC%A1%E8%AF%86%E5%88%AB-~83%20ms-0f9488?style=flat-square">
  <img alt="模板库：124 个模板、8 个符号" src="https://img.shields.io/badge/%E6%A8%A1%E6%9D%BF%E5%BA%93-124%20%E4%B8%AA%E6%A8%A1%E6%9D%BF%20%C2%B7%208%20%E4%B8%AA%E7%AC%A6%E5%8F%B7-0f9488?style=flat-square">
  <img alt="CI：8 个任务，含无界面 Gazebo 冒烟测试" src="https://img.shields.io/badge/CI-8%20%E4%B8%AA%E4%BB%BB%E5%8A%A1%EF%BC%88%E5%90%AB%20Gazebo%20%E5%86%92%E7%83%9F%E6%B5%8B%E8%AF%95%EF%BC%89-c47a00?style=flat-square">
</p>

- **从手势到任务**：DTW 模板库对笔迹或鼠标轨迹排序，置信度和差距门限会拒绝不清楚的输入；另外在噪声、旋转、截断扰动下与 5 种替代识别器做了对比评测。
- **确认后才执行**：识别、确认、调度、执行是四个独立的 ROS 节点。只有调度节点能给机器人下指令，而且必须在操作员明确确认之后。
- **一套遥操作核心，两个后端**：基于阻尼最小二乘逆运动学的 C++ 笛卡尔核心，由 Gazebo 中的 Panda 和 Franka FR3 适配器共用。

<p>
  <img alt="ROS Noetic" src="https://img.shields.io/badge/ROS%20Noetic-22314E?style=flat-square&logo=ros&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="Gazebo" src="https://img.shields.io/badge/Gazebo-F58113?style=flat-square">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

[在浏览器里试用识别器](https://feizaodemon.github.io/magnetic-trajectory-robot-interface/) · [设计决策（英文）](https://github.com/feizaodemon/magnetic-trajectory-robot-interface/blob/main/docs/DESIGN_DECISIONS.md)

## 其他项目

<sub>以下仓库是私有的（团队项目、课程作业或含个人数据），所以这里只做文字介绍，不放链接。每个项目都有更详细的[案例页](https://feizaodemon.github.io/feizaodemon/zh/)。</sub>

<table>
<tr>
<td width="50%" valign="top">

**高斯过程力矩补偿**<br>
<sub>团队科研项目</sub><br>
<img alt="ROS 2 Humble" src="https://img.shields.io/badge/ROS%202%20Humble-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"> <img alt="Franka Panda" src="https://img.shields.io/badge/Franka%20Panda-374151?style=flat-square">

用高斯过程学习 Franka Panda 的关节力矩残差，并把经过缩放和限幅的一小部分预测反馈给阻抗控制器。

我负责的部分：代码开发（包括让 frozen GP 实验成为可能的实验开关）、实验室真机测试、分阶段实验计划（每个阶段都有计划和报告），以及对比在线 GP 与历史残差数据库的离线分析。

</td>
<td width="50%" valign="top">

**机器人操作课程项目**<br>
<sub>小组项目</sub><br>
<img alt="ROS 2 Humble" src="https://img.shields.io/badge/ROS%202%20Humble-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white"> <img alt="ros2_control" src="https://img.shields.io/badge/ros2__control-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white">

四个 Franka 与 UR5e 项目，每个项目我都参与了代码开发和真机测试：

- 远心点（RCM）约束下的任务优先级逆运动学，已在 FR3 实机上运行
- 手动示教轨迹，由自定义关节阻抗力矩控制器回放
- 视觉触发的按钮按压
- SVG 绘图实验，分析仿真 77 s 与实机约 180 s 节拍差异的原因

</td>
</tr>
</table>

## 技术栈

<p align="center">
  <img alt="ROS, C++, Python, PyTorch, OpenCV, CMake, Docker, Linux, Ubuntu, Git, GitHub Actions, Bash" src="https://skillicons.dev/icons?i=ros,cpp,py,pytorch,opencv,cmake,docker,linux,ubuntu,git,githubactions,bash&perline=12">
</p>

<table>
<tr><td><b>机器人</b></td><td>

<img alt="ROS Noetic" src="https://img.shields.io/badge/ROS%20Noetic-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="ROS 2 Humble" src="https://img.shields.io/badge/ROS%202%20Humble-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="ros2_control" src="https://img.shields.io/badge/ros2__control-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="Franka FR3 · Panda" src="https://img.shields.io/badge/Franka%20FR3%20%C2%B7%20Panda-374151?style=flat-square"> <img alt="UR5e" src="https://img.shields.io/badge/UR5e-374151?style=flat-square"> <img alt="Gazebo" src="https://img.shields.io/badge/Gazebo-F58113?style=flat-square"> <img alt="MuJoCo" src="https://img.shields.io/badge/MuJoCo-4B5563?style=flat-square">

</td></tr>
<tr><td><b>语言与库</b></td><td>

<img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="Eigen" src="https://img.shields.io/badge/Eigen-5B6B8C?style=flat-square"> <img alt="CMake" src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white"> <img alt="Bash" src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white">

</td></tr>
<tr><td><b>数据与学习</b></td><td>

<img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"> <img alt="GPyTorch" src="https://img.shields.io/badge/GPyTorch-8B5CF6?style=flat-square"> <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"> <img alt="SciPy" src="https://img.shields.io/badge/SciPy-0C55A5?style=flat-square&logo=scipy&logoColor=white"> <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"> <img alt="Matplotlib" src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white">

</td></tr>
<tr><td><b>工程</b></td><td>

<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"> <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"> <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"> <img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white"> <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">

</td></tr>
</table>
