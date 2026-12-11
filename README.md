<p align="center">
  <img src="assets/header.svg" alt="Francisco Merchán Cordero · Computer vision · Machine learning · Robotics" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/franciscomerchancordero"><img src="https://img.shields.io/badge/LinkedIn-franciscomerchancordero-0b1320?style=flat-square&logo=linkedin&logoColor=38bdf8&labelColor=0b1320" alt="LinkedIn"></a>
  <a href="mailto:pacomerchanc@gmail.com"><img src="https://img.shields.io/badge/Email-pacomerchanc%40gmail.com-0b1320?style=flat-square&logo=gmail&logoColor=fbbf24&labelColor=0b1320" alt="Email"></a>
  <img src="https://img.shields.io/badge/Based_in-Granada,_Spain-0b1320?style=flat-square&logo=googlemaps&logoColor=38bdf8&labelColor=0b1320" alt="Granada, Spain">
</p>

I build perception and decision-making software, and I care most about one habit: **measuring a model by the metric the task actually needs**, not the one that looks best in a table. Computer Engineering graduate from the University of Granada (specialisation in Computing and Intelligent Systems), looking for my first role in computer vision, machine learning or robotics.

## Featured work

<table>
  <tr>
    <td><a href="https://github.com/bluefireF5ran/tfg-person-following"><img src="assets/card-tfg.svg" alt="Safe person-following robot" width="100%"></a></td>
    <td><a href="https://github.com/bluefireF5ran/sfm-colmap-vs-hloc"><img src="assets/card-sfm.svg" alt="Classical vs learned Structure from Motion" width="100%"></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/bluefireF5ran/darkest-dungeon-rl-sim"><img src="assets/card-rl.svg" alt="Darkest Dungeon combat agents" width="100%"></a></td>
    <td><a href="https://github.com/quincarter/marvel-champions-digital-game/pulls?q=is%3Apr+author%3AbluefireF5ran"><img src="assets/card-oss.svg" alt="Marvel Champions rules engine, open source" width="100%"></a></td>
  </tr>
</table>

<details>
<summary><b>The story behind each one</b></summary>

**Safe person-following robot** · my final-year project, graded 9.8/10. A TurtleBot 4 in Gazebo locks onto one person in a warehouse full of moving people. I compared five multi-object trackers on four real recorded sequences and chose StrongSORT, even though ByteTrack had the better MOTA (0.935 against 0.930): it switched identity 19 times instead of 28, and a robot that must follow *one specific person* needs identity stability more than anything. I also trained a YOLO11s detector on images generated and auto-labelled in Gazebo (mAP@0.5 = 0.913). Built and validated in simulation.

**Classical vs learned SfM** · a controlled benchmark across 13 scenes of *Tanks and Temples* and ETH3D, plus a pipeline written from first principles: epipolar geometry, triangulation, PnP and bundle adjustment. SuperGlue registered 85 % of the images against 39 % for SIFT, at about 50 % more runtime and twice the reprojection error.

**Darkest Dungeon agents** · the game's combat rules as a Gymnasium environment, MaskablePPO with invalid-action masking and parallel environments, and an advisor that reads the live game's save files. A custom policy head meant to generalise to unseen heroes did not, and the changelog says why.

**Marvel Champions rules engine** · I am the second contributor, after the maintainer, of an open-source, rules-accurate TypeScript engine and its extensions repository: 63 pull requests merged after review, 50 issues filed from auditing the engine against the rulebook, and credited in 26 of its last 50 releases, including 1.0. I work on it with Claude Code.

</details>

## In progress

- **A bot for Arkham Horror: The Card Game**, playing on the game's open-source engine. First I made it measurable: fixed seeds, paired comparisons and games cut from about 4 minutes to 13 seconds, so each change is judged on 120 games. That took its win rate from 9 % to 15 %. An evolutionary search over its parameters did not help; now I am training a value function on 111,765 states from 2,878 games. Private for now: the project folder includes rules text I cannot redistribute.
- **[MCDB](https://github.com/bluefireF5ran/mc_data_analysis)**, a card evaluation model whose rules reference is turned into a structured knowledge base with an LLM, pinned by regression tests.

## Toolbox

`Python` · `C++` · `PyTorch` · `OpenCV` · `YOLO / Ultralytics` · `ROS 2` · `Gazebo` · `Gymnasium` · `stable-baselines3` · `NumPy / pandas` · `pytest` · `Git` · `Linux` · `Claude Code`
