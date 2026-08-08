## Francisco Merchán Cordero

Computer Engineering graduate — University of Granada (ETSIIT). I work on **computer vision,
machine learning and robotics**, and I care most about the part where a model stops being a
benchmark number and has to run on a robot at 10 Hz without hitting anything.

Currently looking for my first role. Based near Granada, open to relocating within Spain and to
remote work.

---

### What I have built

**[Safe person-following for a mobile robot](https://github.com/bluefireF5ran/tfg-person-following)**
· `ROS 2 Jazzy` `Gazebo` `YOLO` `StrongSORT` `Python`

My final-year project. A TurtleBot 4 locks onto one person in a warehouse full of moving people
and follows them through a full circuit without colliding. Retrained YOLO11s to **mAP@0.5 =
0.913**, compared five multi-object trackers on real robot footage, and evaluated the whole
behaviour over **117 randomised runs** — target held end to end in **89 %** of them.

The tracker I shipped is not the one with the best MOTA. StrongSORT scored 0.930 against
ByteTrack's 0.935, but it had 19 ID switches instead of 28 — and for a robot that must keep
following *one specific person*, identity stability is the metric that matters. That trade is the
part of the project I most enjoy explaining.

**[COLMAP vs HLoc: classical and learned Structure from Motion](https://github.com/bluefireF5ran/sfm-colmap-vs-hloc)**
· `Python` `COLMAP` `SuperPoint` `SuperGlue` `PyTorch`

A controlled benchmark across **13 scenes** of *Tanks and Temples* and ETH3D, plus an SfM pipeline
written from first principles — epipolar geometry, triangulation, PnP registration and bundle
adjustment with a sparse Jacobian. The learned front-end registered **85 % of images against
39 %** for SIFT, at roughly double the runtime and double the reprojection error.

The write-up includes the bugs I found in my own pipeline, three of which turned out to be the
same mistake wearing different hats.

**[MCDB — a card evaluation model with a test suite around it](https://github.com/bluefireF5ran/mc_data_analysis)**
· `Python` `pandas` `pytest` `SQLAlchemy`

Not computer vision — this one is about keeping a model honest. It scores every card in a card
game on a common resource scale, and because the output is a float that nobody can eyeball,
**184 tests** guard it, including regression fixtures that pin the computed score of 18 reference
cards so no refactor can quietly move them.

---

### Toolbox

`Python` · `C++` · `PyTorch` · `OpenCV` · `ROS 2` · `Gazebo` · `NumPy` / `pandas` · `pytest` ·
`Git` · `Linux` · `JavaScript` / `React`

---

📫 **pacomerchanc@gmail.com**
