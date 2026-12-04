<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.svg">
  <img alt="Xiaowei Rong: robot software, control, experiments" src="assets/banner-en-light.svg" width="100%">
</picture>

<p align="center"><b>English</b> · <a href="https://github.com/feizaodemon/feizaodemon/blob/main/README.zh-CN.md">简体中文</a></p>

I build robot software end to end: recognition and supervision logic, Cartesian and torque controllers on Franka arms, and the experiments and tests that show whether they work.

**Case studies of all three projects, including the private ones:** [feizaodemon.github.io/feizaodemon](https://feizaodemon.github.io/feizaodemon/)

## Featured projects

### [MuJoCo Impedance Control: Franka FR3](https://github.com/feizaodemon/mujoco-impedance-control)

Torque-level Cartesian impedance control and damped-least-squares IK for a simulated 7-DOF Franka FR3, written from scratch in NumPy and MuJoCo, with no ROS.

<p align="center"><a href="https://github.com/feizaodemon/mujoco-impedance-control"><img src="assets/mujoco-impedance-eight.gif" alt="Simulated FR3 tracks a figure-eight under Cartesian impedance control and yields to a 15 N push" width="70%"></a></p>

<p>
  <img alt="Simulation: figure-eight RMS error 1.02 mm" src="https://img.shields.io/badge/sim%20%C2%B7%20figure--eight%20RMS-1.02%20mm-0f9488?style=flat-square">
  <img alt="Simulation: deflection under 15 N is 98% of the commanded compliance F/K" src="https://img.shields.io/badge/sim%20%C2%B7%2015%20N%20push-98%25%20of%20F%2FK-0f9488?style=flat-square">
  <img alt="Simulation: the DLS-IK baseline is about 12 times stiffer" src="https://img.shields.io/badge/sim%20%C2%B7%20DLS--IK%20baseline-~12%C3%97%20stiffer-0f9488?style=flat-square">
  <img alt="27 tests, ruff, CI on Python 3.10 to 3.13" src="https://img.shields.io/badge/CI-27%20tests%20%C2%B7%20ruff%20%C2%B7%20py3.10%E2%80%933.13-c47a00?style=flat-square">
</p>

- **Impedance from first principles.** Task-space inertia, damping scaled per axis, acceleration feedforward, a posture task in the dynamically consistent nullspace, and Coulomb friction feedforward, all at 1 kHz on the MuJoCo Menagerie FR3.
- **Compliance you can measure.** Pushed with 15 N, the hand yields 18.5 mm against a commanded F/K of 18.75 mm. A stiff DLS-IK + computed-torque baseline tracks about as well (1.21 mm RMS) but gives way only 1.5 mm.
- **Honest error budget.** Turning friction feedforward off raises the error to 10.4 mm, so joint friction is the main error source; the 1.0 mm result uses the model's exact friction values and is a best case.

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white">
  <img alt="MuJoCo" src="https://img.shields.io/badge/MuJoCo-4B5563?style=flat-square">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
</p>

<sub>All numbers are from MuJoCo simulation, not a real robot.</sub> [Results and method](https://github.com/feizaodemon/mujoco-impedance-control#results)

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

<p>
  <img alt="ROS / ROS 2" src="https://img.shields.io/badge/ROS%20%2F%20ROS%202-22314E?style=flat-square&logo=ros&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Gazebo" src="https://img.shields.io/badge/Gazebo-F58113?style=flat-square">
  <img alt="MuJoCo" src="https://img.shields.io/badge/MuJoCo-4B5563?style=flat-square">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
  <img alt="ros2_control" src="https://img.shields.io/badge/ros2__control-22314E?style=flat-square&logo=ros&logoColor=white">
  <img alt="Eigen" src="https://img.shields.io/badge/Eigen-5B6B8C?style=flat-square">
  <img alt="CMake" src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white">
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
</p>
