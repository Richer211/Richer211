# Hi, I'm Richard Wang

**Software Engineer | Computer Vision | Robotics Perception**

I build perception software that runs on real sensors and robots, and the backend systems around it. Recent work covers GPU scene flow on a conveyor, RGB-D SLAM on a mobile robot, Unity 3D replay of both, and a kitchen system tied to live Square orders.

---

## Featured Projects

### [DeGraF Flow GPU](https://github.com/Richer211/DegrafFlowGPU)

GPU sparse-to-dense scene flow for a real conveyor, built from a CUDA DeGraF detector, RAFT, and InterpoNet.

**Highlights**
- Export RAFT and InterpoNet to ONNX and run them with TensorRT inside a C++ process, with CUDA feature extraction in the same binary.
- On KITTI 2015, optical-flow EPE dropped from 3.23 to 2.64, and scene-flow EPE3D from 0.257 m to 0.160 m.
- RealSense D435i on a fixed-speed belt: live status on CPU, offline scene flow on GPU, one shared IDLE/MOVING view. Empty belt stays IDLE; an object stays MOVING on the belt and returns to IDLE about 0.4 s after it drops into the bin.
- Exports alarm point clouds with per-point scene flow, masked to objects on the belt, for 3D replay in Unity.

### [PuzzleBot RGB-D SLAM](https://github.com/Richer211/puzzlebot-rgbd-slam)

Offline RGB-D SLAM on a PuzzleBot with a RealSense D435i and a Jetson Nano 2GB, plus an earlier monocular VO baseline.

**Highlights**
- Capture on the Nano, convert to depth-aligned ROS 2 bags, and map with RTAB-Map in a fixed ROS 2 Humble Docker image. Mapping stays on the host because 2GB cannot hold the live pipeline.
- On-robot loop at 424×240 / 15 FPS: 202 s, 70 linked poses, 5.14 m path, loop closure from t = 183 s back to t = 21 s, start and end about 5 cm apart.
- Monocular baseline in Python and OpenCV: Zhang calibration at about 0.32 px reprojection error, FAST and Lucas–Kanade tracking, RANSAC pose recovery, tested on KITTI and indoor robot video.

### [Vision Unity Showcase](https://github.com/Richer211/vision-unity-showcase)

Unity 6 viewers that replay the exports of the two projects above in 3D. Nothing is recomputed in Unity.

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Richer211/vision-unity-showcase/main/docs/media/puzzlebot_trajectory.gif" alt="PuzzleBot trajectory replay" width="400"></td>
    <td><img src="https://raw.githubusercontent.com/Richer211/vision-unity-showcase/main/docs/media/degraf_alarm_cloud.gif" alt="Degraf alarm point-cloud replay" width="400"></td>
  </tr>
</table>

**Highlights**
- PuzzleBot scene: the 70-pose trajectory with the loop-closure link and a robot following the poses, viewed from orbit, top-down, or chase cameras.
- Degraf scene: 46 RealSense point clouds (~190k points each) with IDLE/MOVING status, and a scene-flow overlay that colors points by |SF| and draws arrows only on the moving object.
- Both scenes check the camera-to-Unity conversion against reference points on load and validate the data package before playback.

### [Restaurant Kitchen Pass](https://github.com/Richer211/restaurant-kitchen-pass)

Kitchen pass for a real restaurant. Square orders land on a shared pickup list; waiters mark dishes taken on the pass screen.

**Highlights**
- Square OAuth and order sync by Square id, including incremental pulls, merges, cancellations, and business filters.
- Dish state is stored in SQLite and pushed to the ops page and the pass screen. Paid Square tickets are closed on sync so finished orders leave the active board.
- Ran the loop in the restaurant: Square ticket, kitchen, pickup, waiter collection.

---

## Technical Focus

- **Languages:** Python, C++, C#, JavaScript / TypeScript
- **Perception:** OpenCV, camera calibration, visual odometry, RGB-D SLAM (RTAB-Map), RealSense D435i, ROS 2, Jetson Nano, scene flow, RAFT, InterpoNet
- **Inference:** CUDA, ONNX, TensorRT, Docker
- **3D visualization:** Unity 6, point-cloud rendering, trajectory replay
- **Backend:** FastAPI, REST APIs, SQLite, MySQL, Redis, WebSocket, JWT
- **Delivery:** Docker, GitHub Actions, Linux

---

## Background

- MSc Scientific Computing and Data Analysis (Computer Vision and Robotics), Distinction — Durham University
- Backend and platform work on SaaS and private-cloud systems before the MSc

---

## Connect

- GitHub: [github.com/Richer211](https://github.com/Richer211)
- LinkedIn: [linkedin.com/in/richard-wong-b42b462b6](https://www.linkedin.com/in/richard-wong-b42b462b6/)
