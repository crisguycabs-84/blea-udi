<p align="center">
  <img src="./logo-udi.png" alt="Logo UDI" width="442"/>
</p>

# BLEA Motion Library (BML-v1)
 
### A Multi-Actor Colombian Sign Language Motion Library for GR00T-Compatible Humanoid Imitation: Ready-to-Use Motion Capture for Sim-to-Sim and Sim-to-Real
 
**Crisóstomo Barajas-Solano, Ph.D.**, Brayan Mantilla, Bladimir Orduz, Ángel Rodríguez
Department of Systems Engineering, Universidad de Investigación y Desarrollo (UDI), Bucaramanga, Colombia
Contact: cbarajas@udi.edu.co
 
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24696479.svg)](https://doi.org/10.5281/zenodo.24696479)
[![arXiv](https://img.shields.io/badge/arXiv-pending-lightgrey)](#citation)
[![Data: CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-blue)](#license)
[![Code: Apache 2.0](https://img.shields.io/badge/code-Apache%202.0-blue)](#license)
 
---
 
## TL;DR
 
You do **not** need to capture motion yourself. We did it for you.
 
This repository holds clean, curated, ready-to-use motion capture of **seven Colombian Sign Language (LSC) signs** for the **Unitree G1 humanoid (29 DOF)**, already retargeted and converted to the motion-library PKL format used by **NVIDIA GR00T-SONIC**.
 
- No G1? Use the motions in your own **sim-to-sim** experiments.
- Have a compatible G1? Use them for **sim-to-real**, and run GR00T yourself with the configuration that suits your hardware.
---
 
## Abstract
 
We present a multi-actor, multi-speed library of Colombian Sign Language (LSC) motion capture for the Unitree G1 humanoid (29 degrees of freedom, DOF), intended for sim-to-sim experiments and, for those with a compatible G1, for sim-to-real. BML-v1, the first release, contains seven LSC signs (52 recordings, about 85 minutes at 50 Hz) performed by four actors at four speed variants (slow, normal, fast, sustained), curated and converted to the motion-library PKL format required by NVIDIA's GR00T-SONIC framework. We document the data format, including the Isaac Lab ↔ MuJoCo 29-DOF joint permutation (`IL↔MJ`), which we identify as a critical correctness gate for any PKL-based pipeline, and we release notebooks with a gated sim-to-sim-to-real runbook. This release provides data and tooling only; it reports no policy-training or physical-deployment results on the signs, which we leave to future work.
 
## Contents
 
1. [Motivation](#1-motivation)
2. [What is in the release](#2-what-is-in-the-release)
3. [Recording setup](#3-recording-setup)
4. [Data format](#4-data-format)
5. [The IL↔MJ joint permutation](#5-the-ilmj-joint-permutation)
6. [Processing pipeline](#6-processing-pipeline)
7. [Quick start](#7-quick-start)
8. [Gated runbook (notebooks)](#8-gated-runbook-notebooks)
9. [Lessons learned](#9-lessons-learned)
10. [Limitations and roadmap](#10-limitations-and-roadmap)
11. [Citation](#citation) · [License](#license) · [Acknowledgements](#acknowledgements)
---
 
## 1. Motivation
 
Humanoid whole-body imitation has advanced quickly with large motion-capture datasets and simulation-based reinforcement learning. Frameworks such as GR00T-SONIC show that policies trained in simulation can run on real 29-DOF humanoids. Yet the motion libraries available for these frameworks are mostly general-purpose or laboratory-grade, with little coverage of culturally situated, communicative movement. Sign-language gestures are a demanding test of upper-body motion, and to our knowledge no public GR00T-compatible library covers them for the G1.
 
Most public datasets (AMASS, CMU MoCap, HumanML3D) come in SMPL or BVH and must be retargeted to each robot, with quality that varies across body proportions and DOF configurations. BML-v1 ships motions **already retargeted** to the G1 29-DOF skeleton, in the PKL format GR00T-SONIC consumes, so the retargeting step is already done for this platform.
 
## 2. What is in the release
 
Seven LSC signs, all in the communicative category. Each sign was recorded in four speed variants per actor.
 
| Sign (LSC) | Gloss | Actors | PKLs | Frames | Minutes |
|---|---|---|---:|---:|---:|
| `amor` | love | A.R., B.M. | 8 | 33,850 | 11.3 |
| `deCorazon` | heartfelt | A.R., B.M. | 8 | 35,199 | 11.7 |
| `gracias` | thank you | B.M., J.B. | 8 | 39,898 | 13.3 |
| `hola` | hello | A.R., B.O. | 8 | 37,685 | 12.6 |
| `ladrillo` | brick | A.R., B.M. | 8 | 55,069 | 18.4 |
| `parar` | stop | A.R., B.M. | 8 | 38,696 | 12.9 |
| `trabajar` | to work | A.R. | 4 | 14,412 | 4.8 |
| **Total** | | | **52** | **254,809** | **84.9** |
 
Actors: **A.R.** Ángel Rodríguez, **B.M.** Brayan Mantilla, **B.O.** Bladimir Orduz, **J.B.** Joel Buitrago.
Recordings per actor: 24 (A.R.), 20 (B.M.), 4 (B.O.), 4 (J.B.). Individual recordings last from 26 s to 209 s.
 
**Repository layout**
 
```
blea-udi/
├── amor/ deCorazon/ gracias/ hola/ ladrillo/ parar/ trabajar/
│   └── <Actor Name>/
│       └── <speed>/                  # lento | normal | rapido | sostenido
│           ├── <sign>_<speed>_<actorCamelCase>.pkl
│           └── CSV/                  # accompanying robot-state logs + metadata.json
├── sim2sim_v2.ipynb                  # gated sim-to-sim runbook
├── sim2real_v2.ipynb                 # gated sim-to-real runbook
└── README.md
```
 
Example: `hola/Angel Rodriguez/normal/hola_normal_angelRodriguez.pkl`.
 
**Accompanying logs.** Each recording comes with CSV logs of the robot state (joint positions, velocities, actions, motor temperature and torque, base and torso kinematics) and of the hands (left and right hand state, velocity and action), plus a metadata file.
 
## 3. Recording setup
 
- **Capture:** PICO 4 Ultra headset plus three PICO Motion Trackers (one per ankle, one at the waist) for full-body tracking.
- **Streaming:** the tracking stream was received on an Ubuntu workstation through [XRoboToolkit](https://arxiv.org/abs/2508.00097) (Zhao et al., 2025) and processed with the GR00T tooling.
- **Retargeting:** the retargeting module of the GR00T tooling (version built in August 2026), without custom modifications.
- **Workstation:** Alienware desktop, Intel Core Ultra 7, 32 GB RAM, NVIDIA GeForce RTX 5060 Ti (8 GB VRAM).
- **Protocol:** four actors in total, four speed variants per sign: slow (*lento*), normal, fast (*rápido*) and sustained (*sostenido*).
## 4. Data format
 
Each PKL has the following top-level schema (T = number of frames at 50 Hz):
 
```python
{
  "skill_name": {
      "dof": np.ndarray,                 # (T, 29), MuJoCo joint order
      "root_trans_offset": np.ndarray,   # (T, 3)
      "root_rot": np.ndarray,            # (T, 4), wxyz quaternion
      "pose_aa": ..., "smpl_joints": ...,  # SMPL-format fields, unused by the G1 pipeline
      "fps": 50
  }
}
```
 
The released PKLs are in **motionlib** format (`dof` in MuJoCo order), which is what the IsaacLab motion-library loader expects.
 
## 5. The IL↔MJ joint permutation
 
GR00T-SONIC uses two 29-DOF joint orderings: **Isaac Lab (IL)**, used internally by the encoder and decoder networks, and **MuJoCo (MJ)**, used in simulation files and in the PKL `dof` field.
 
```python
import numpy as np
 
IL_TO_MJ = np.array([
     0,  3,  6,  9, 13, 17,
     1,  4,  7, 10, 14, 18,
     2,  5,  8, 11, 15, 19,
    21, 23, 25, 27, 12, 16, 20, 22, 24, 26, 28,
])
MJ_TO_IL = np.argsort(IL_TO_MJ)
```
 
- The **vis PKL** (deploy branch) stores `dof` in **IL order**, pre-applying `dof_il = dof_mj[:, MJ_TO_IL]`, because the deployment binary (`g1_deploy_onnx_ref`) applies IL→MJ internally at runtime.
- The **motionlib PKL** (training branch) stores `dof` in **MJ order**.
Mixing the two branches is the most common source of correctness failures in the pipeline. See [Lessons learned](#9-lessons-learned).
 
## 6. Processing pipeline
 
Raw captures are processed into two parallel artefacts that serve different purposes:
 
```
                         ┌── vis PKL (dof in IL order) ──► reference CSVs ──► g1_deploy_onnx_ref ──► real G1
Raw capture ─► retarget ─┤        (deploy branch)        (convert_motions.py)
  (PICO)     (GR00T, G1  │
              29-DOF)    └── motionlib PKL (dof in MJ order) ──► IsaacLab-SONIC training ──► trained policy
                                  (training branch)
```
 
The reference-conversion script, the reference CSV format and the MuJoCo scene used for validation are those provided by the GR00T tooling. Reference CSVs for the deploy branch look like this:
 
```
reference/{MOTION_NAME}/{SKILL_KEY}/
    body_ang_vel.csv  body_lin_vel.csv  body_pos.csv  body_quat.csv
    joint_pos.csv     joint_vel.csv     info.txt      metadata.txt
```
 
**Validation gate.** A necessary (though not sufficient) check is to replay the deploy PKL in MuJoCo with gravity disabled and a free-floating base (`scene_29dof_freebase.xml`) and confirm visually that limb positions match the recorded motion **before** any physical deployment.
 
## 7. Quick start
 
**Get one sign only** (the full repository is about 2 GB):
 
```bash
git clone --filter=blob:none --sparse https://github.com/crisguycabs-84/blea-udi.git
cd blea-udi
git sparse-checkout set hola
```
 
**Load a motion and convert to IL order** (needed only for the deploy branch):
 
```python
import joblib
import numpy as np
 
IL_TO_MJ = np.array([0,3,6,9,13,17, 1,4,7,10,14,18, 2,5,8,11,15,19,
                     21,23,25,27,12,16,20,22,24,26,28])
MJ_TO_IL = np.argsort(IL_TO_MJ)
 
data = joblib.load("hola/Angel Rodriguez/normal/hola_normal_angelRodriguez.pkl")
key  = next(iter(data))
clip = data[key]
 
dof_mj = clip["dof"]                  # (T, 29), as released (motionlib, MJ order)
dof_il = dof_mj[:, MJ_TO_IL]          # (T, 29), IL order, for the deploy branch
print(key, dof_mj.shape, clip["fps"])
```
 
**Typical use**
 
1. Load the PKLs of the signs you care about with `joblib`.
2. Replay them in MuJoCo to inspect the motion and run the gated sim-to-sim runbook.
3. Train and deploy with GR00T-SONIC in your own configuration, using the *vis* or *motionlib* branch as appropriate.
We do not distribute trained policies or converted models, because G1 hardware configurations may differ.
 
## 8. Gated runbook (notebooks)
 
| Notebook | Purpose |
|---|---|
| `sim2sim_v2.ipynb` | Sim-to-sim stages with explicit validation gates |
| `sim2real_v2.ipynb` | Sim-to-real stages; Section 2 is the MuJoCo visual-replay gate that must pass before any physical deployment |
 
## 9. Lessons learned
 
**A concrete failure: arm spasticity.** In an early physical deployment test of a gesture policy, the robot showed rapid, short, involuntary-looking arm movements while keeping its balance. Post-hoc analysis showed that the deploy reference CSVs had been generated from *motionlib* PKLs (MJ order) instead of *vis* PKLs (IL order). Because the deployment binary applies IL→MJ internally, feeding it MJ-ordered data applies the permutation twice and scrambles the joint trajectory.
 
1. **Branch integrity.** The motionlib PKL and the vis PKL are incompatible inputs to their consumers. Enforce branch identity explicitly, and require a visual replay gate before physical deployment.
2. **Validation granularity.** Our first gate was arm-level (is the raised arm right?) and did not check individual DOFs such as the wrists. Add a per-DOF deviation metric between the PKL and the replay trajectory.
3. **Backup discipline.** Several configuration errors came from one session in which multiple deployment files were modified without versioning. Hash-check model files against known-good checksums before deploying.
## 10. Limitations and roadmap
 
- **No learning or deployment evaluation.** This release provides data and tooling only. We report no policy-training metrics and no physical-deployment results on the signs, so the library is not yet certified as learnable. Both are planned for BML-v2.
- **Library size and actor balance.** Seven signs and four actors, with strongly unbalanced contributions (24, 20, 4 and 4 recordings per actor). Fine as a proof of concept, not for large-scale curriculum training or for conclusions about actor effects. BML-v2 plans more signs and at least five actors.
- **Speed labels.** Frame counts depend on both the sign and the speed variant, so lengths are not comparable across signs. Within a sign, *fast* recordings are shorter than *normal* in 12 of 13 actor–sign pairs, but *slow* are shorter than *normal* in 4 of 13. The labels describe the instructed variant, not a controlled speed variable.
- **Format lock-in.** The PKL format is specific to the GR00T-SONIC motionlib loader. Conversion utilities to BVH and SMPL are planned.
---
 
## Citation
 
If you use BML-v1, please cite it. Replace the placeholders once the arXiv ID and the Zenodo DOI exist.
 
```bibtex
@misc{barajas2026bml,
  title        = {A Multi-Actor Colombian Sign Language Motion Library for
                  GR00T-Compatible Humanoid Imitation: Ready-to-Use Motion
                  Capture for Sim-to-Sim and Sim-to-Real},
  author       = {Barajas-Solano, Crisóstomo and Mantilla, Brayan and
                  Orduz, Bladimir and Rodríguez, Ángel},
  year         = {2026},
  howpublished = {\url{https://github.com/crisguycabs-84/blea-udi}},
  note         = {arXiv:XXXX.XXXXX. DOI: 10.5281/zenodo.XXXXXXX}
}
```
 
Please also cite the works this library builds on: SONIC (arXiv:2511.07820) and XRoboToolkit (arXiv:2508.00097).
 
## License
 
- **Motion data** (PKL and CSV files): [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Free to use, share and adapt, including commercially, **as long as you give credit** and indicate changes.
- **Code** (notebooks and scripts): [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Free to use, with the copyright and license notice preserved.
GR00T, SONIC, Isaac Lab and MuJoCo are subject to their own licenses, which apply to those tools and not to this data.
 
## Acknowledgements
 
We thank the Directorate of Innovation and the Directorate of Research of Universidad de Investigación y Desarrollo (UDI) for promoting the BLEA project, and Joel Buitrago for his participation as a motion actor. The remaining actors are among the authors.
 
