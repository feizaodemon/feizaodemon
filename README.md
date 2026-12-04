<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.svg">
  <img alt="Xiaowei Rong: robot software, control, experiments" src="assets/banner-en-light.svg" width="100%">
</picture>

<p align="center"><b>English</b> · <a href="https://github.com/feizaodemon/feizaodemon/blob/main/README.zh-CN.md">简体中文</a></p>

I build robot software end to end: recognition and supervision logic, Cartesian and torque controllers on Franka arms, and the experiments and tests that show whether they work.

**Case studies of all three projects, including the private ones:** [feizaodemon.github.io/feizaodemon](https://feizaodemon.github.io/feizaodemon/)

## Featured project

### [Magnetic Trajectory Robot Interface](https://github.com/feizaodemon/magnetic-trajectory-robot-interface)

Draw a symbol on a magnetic board or with the mouse. The system recognizes it, the operator confirms it, and only then does the robot run the matching task.

<a href="https://github.com/feizaodemon/magnetic-trajectory-robot-interface"><img src="assets/mtri-task-gazebo.gif" alt="Draw a symbol, recognize it, confirm it, and the Gazebo robot runs the task" width="100%"></a>

<p>
  <img alt="Leave-one-out Top-1: 100%" src="https://img.shields.io/badge/leave--one--out%20Top--1-100%25-0f9488?style=flat-square">
  <img alt="Recognition: about 83 ms per query" src="https://img.shields.io/badge/recognition-~83%20ms%20%2F%20query-0f9488?style=flat-square">
  <img alt="Template bank: 124 templates, 8 symbols" src="https://img.shields.io/badge/bank-124%20templates%20%C2%B7%208%20symbols-0f9488?style=flat-square">
  <img alt="CI: 8 jobs including a headless Gazebo smoke test" src="https://img.shields.io/badge/CI-8%20jobs%20incl.%20Gazebo%20smoke-c47a00?style=flat-square">
</p>

- **Gesture to task.** A DTW template bank ranks pen or mouse strokes, with confidence and margin gates that reject unclear input. Five alternative recognizers are benchmarked against it under noise, rotation and truncation.
- **Confirmation-gated control.** Recognition, confirmation, dispatch and execution are separate ROS nodes. Only the dispatcher can command the robot, and only after an explicit confirm.
- **One teleop core, two backends.** A C++ Cartesian core with damped-least-squares IK is shared by a Gazebo Panda and a Franka FR3 adapter.

<p>
  <img alt="ROS Noetic" src="https://img.shields.io/badge/ROS%20Noetic-22314E?style=flat-square&logo=ros&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="Gazebo" src="https://img.shields.io/badge/Gazebo-F58113?style=flat-square">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

[Try the recognizer in your browser](https://feizaodemon.github.io/magnetic-trajectory-robot-interface/) · [Design decisions](https://github.com/feizaodemon/magnetic-trajectory-robot-interface/blob/main/docs/DESIGN_DECISIONS.md)

## More work

<sub>These repositories are private (team work and coursework), so they are described here instead of linked. Each one has a longer [case study](https://feizaodemon.github.io/feizaodemon/).</sub>

<table>
<tr>
<td width="50%" valign="top">

**GP torque compensation**<br>
<sub>Team research project</sub><br>
<img alt="ROS 2 Humble" src="https://img.shields.io/badge/ROS%202%20Humble-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"> <img alt="Franka Panda" src="https://img.shields.io/badge/Franka%20Panda-374151?style=flat-square">

Learning the residual joint torque of a Franka Panda with Gaussian processes and feeding a small, clipped share back into an impedance controller.

My part: code development, including the experiment switches that made frozen-GP tests possible; real-robot testing in the lab; a staged test programme with a plan and report for each stage; and the offline analysis that compared the online GPs with a historical residual database.

</td>
<td width="50%" valign="top">

**Robot manipulation coursework**<br>
<sub>Group projects</sub><br>
<img alt="ROS 2 Humble" src="https://img.shields.io/badge/ROS%202%20Humble-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white"> <img alt="ros2_control" src="https://img.shields.io/badge/ros2__control-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white">

Four Franka and UR5e projects. In each one I worked on the code and on the real-robot tests.

- task-priority IK under a remote-center-of-motion constraint, run on a real FR3
- hand-taught trajectories replayed by a custom joint-impedance torque controller
- a vision-triggered button press
- an SVG drawing study explaining 77 s simulated vs. about 180 s real cycle time

</td>
</tr>
</table>

## Toolbox

<p align="center">
  <img alt="ROS, C++, Python, PyTorch, OpenCV, CMake, Docker, Linux, Ubuntu, Git, GitHub Actions, Bash" src="https://skillicons.dev/icons?i=ros,cpp,py,pytorch,opencv,cmake,docker,linux,ubuntu,git,githubactions,bash&perline=12">
</p>

<table>
<tr><td><b>Robotics</b></td><td>

<img alt="ROS Noetic" src="https://img.shields.io/badge/ROS%20Noetic-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="ROS 2 Humble" src="https://img.shields.io/badge/ROS%202%20Humble-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="ros2_control" src="https://img.shields.io/badge/ros2__control-22314E?style=flat-square&logo=ros&logoColor=white"> <img alt="Franka FR3 · Panda" src="https://img.shields.io/badge/Franka%20FR3%20%C2%B7%20Panda-374151?style=flat-square"> <img alt="UR5e" src="https://img.shields.io/badge/UR5e-374151?style=flat-square"> <img alt="Gazebo" src="https://img.shields.io/badge/Gazebo-F58113?style=flat-square"> <img alt="MuJoCo" src="https://img.shields.io/badge/MuJoCo-4B5563?style=flat-square">

</td></tr>
<tr><td><b>Languages & libraries</b></td><td>

<img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="Eigen" src="https://img.shields.io/badge/Eigen-5B6B8C?style=flat-square"> <img alt="CMake" src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white"> <img alt="Bash" src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white">

</td></tr>
<tr><td><b>Data & learning</b></td><td>

<img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"> <img alt="GPyTorch" src="https://img.shields.io/badge/GPyTorch-8B5CF6?style=flat-square"> <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"> <img alt="SciPy" src="https://img.shields.io/badge/SciPy-0C55A5?style=flat-square&logo=scipy&logoColor=white"> <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"> <img alt="Matplotlib" src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white">

</td></tr>
<tr><td><b>Engineering</b></td><td>

<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"> <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"> <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"> <img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white"> <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">

</td></tr>
</table>
