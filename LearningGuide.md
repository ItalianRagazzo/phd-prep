# PhD Pre-Arrival Learning Guide

## Context
Nathan is preparing for a Fall 2026 PhD in robotics/perception (applied to Colorado School of Mines, CU Boulder, Georgia Tech, Oregon State, RIT, SUNY Buffalo). He has dual B.S. degrees in CS and Math, a published paper (MobileCLIP + VLIDA at AGI 2025), and hands-on robotics experience (DOFBOT-Pi). He wants to strengthen **math foundations** and **robotics theory** before arriving, with ~6-7 months to prepare (Feb-Aug 2026).

---

## Phase 1: Math Foundations (Feb-Apr 2026, ~10 weeks)

The goal is to move from "I took these courses" to "I can wield these tools fluently in a research context."

### 1A. Linear Algebra (Weeks 1-3)
**Why:** Underpins everything — state estimation, control, SLAM, computer vision.

| Resource | Type | Focus |
|----------|------|-------|
| 3Blue1Brown — *Essence of Linear Algebra* (YouTube) | Video | Geometric intuition for transforms, eigenvalues, SVD |
| Gilbert Strang — *Linear Algebra and Its Applications* (Ch. 6-8) | Textbook | SVD, positive definiteness, matrix factorizations |
| Strang's MIT 18.06 lectures (OCW) | Video | Full course if you want deeper review |

**Key topics to nail:** SVD and its applications, eigendecomposition, positive-definite matrices, matrix calculus (Jacobians, Hessians), least squares.

**Practice:** Implement SVD from scratch in Python/NumPy. Use it to solve a least-squares problem (e.g., line fitting with noisy data).

---

### 1B. Probability & Bayesian Inference (Weeks 3-6)
**Why:** Foundation for Kalman filters, particle filters, SLAM, and probabilistic robotics broadly.

| Resource | Type | Focus |
|----------|------|-------|
| *Probabilistic Robotics* by Thrun, Burgard, Fox — **Ch. 2** | Textbook | Recursive Bayesian estimation (the core framework) |
| Bertsekas & Tsitsiklis — *Introduction to Probability* (Ch. 1-4, 8) | Textbook | Rigorous probability, conditional expectation, Bayesian inference |
| StatQuest (YouTube) | Video | Intuition for Bayes, distributions, MLE vs MAP |

**Key topics to nail:** Bayes' rule and its recursive application, Gaussian distributions (multivariate), marginalization and conditioning, maximum likelihood estimation (MLE), conjugate priors.

**Practice:** Derive the Kalman filter update equations from Bayes' rule applied to Gaussians (this bridges directly into Phase 2).

---

### 1C. Optimization (Weeks 6-10)
**Why:** Every estimation and control problem is an optimization problem underneath.

| Resource | Type | Focus |
|----------|------|-------|
| Boyd & Vandenberghe — *Convex Optimization* (Ch. 1-5, 9-10) | Textbook (free PDF) | Convex sets/functions, duality, gradient descent, Newton's method |
| Boyd's Stanford EE364a lectures (YouTube) | Video | Accompanies the textbook |
| Nocedal & Wright — *Numerical Optimization* (Ch. 2-3, 6) | Textbook | Line search, trust regions, quasi-Newton (for non-convex) |

**Key topics to nail:** Gradient descent and convergence, Newton's method and Gauss-Newton, convexity and when it matters, Lagrange multipliers and constrained optimization, least-squares as optimization.

**Practice:** Implement gradient descent and Gauss-Newton for a nonlinear least-squares problem (e.g., circle fitting). Compare convergence.

---

## Phase 2: Robotics Theory Core (Apr-Jun 2026, ~10 weeks)

### 2A. Rigid Body Mechanics & Kinematics (Weeks 11-13)
**Why:** You need to be fluent in representing poses, transforms, and robot geometry.

| Resource | Type | Focus |
|----------|------|-------|
| Lynch & Park — *Modern Robotics* (Ch. 3-6) | Textbook (free PDF) | Rotation matrices, SE(3), forward/inverse kinematics, Jacobians |
| Lynch & Park Coursera course | Video | Companion videos to the textbook |
| *Lie Groups for Computer Vision* (Ethan Eade, tech report) | Short paper | Concise intro to SO(3)/SE(3) Lie group representations |

**Key topics to nail:** SO(3) and SE(3) representations (rotation matrices, quaternions, homogeneous transforms), exponential/logarithmic maps, forward kinematics, Jacobians and velocity kinematics, screw theory basics.

**Practice:** Implement forward kinematics for your DOFBOT arm using SE(3) matrix exponentials instead of DH parameters.

---

### 2B. State Estimation (Weeks 14-17)
**Why:** This is the core of SLAM and perception — directly relevant to nearly every lab you applied to.

| Resource | Type | Focus |
|----------|------|-------|
| *Probabilistic Robotics* (Ch. 3-4, 7) | Textbook | KF, EKF, particle filters |
| *State Estimation for Robotics* by Tim Barfoot (free PDF) | Textbook | Modern treatment: batch estimation, factor graphs, Lie groups |
| Cyrill Stachniss — SLAM course (YouTube) | Video | Excellent lecture series covering EKF-SLAM, graph-SLAM |

**Key topics to nail:** Kalman Filter (derivation, assumptions, limitations), Extended Kalman Filter (linearization, Jacobians), Unscented Kalman Filter (sigma points), particle filters (importance sampling, resampling), factor graphs and batch estimation (connects to Dellaert's GTSAM).

**Practice:**
- Implement an EKF for 2D robot localization with landmark observations.
- Then implement the same problem as a factor graph using GTSAM (Python wrapper). Compare results.

---

### 2C. Control Theory (Weeks 17-20)
**Why:** Closes the perception-action loop. You'll need this for any system that moves.

| Resource | Type | Focus |
|----------|------|-------|
| *Modern Robotics* (Ch. 11) | Textbook | Feedback control for manipulators |
| Steve Brunton — *Control Bootcamp* (YouTube) | Video | Linear systems, stability, controllability, LQR |
| Tedrake — *Underactuated Robotics* (Ch. 1-4, free online textbook) | Textbook | Nonlinear dynamics, trajectory optimization, LQR |

**Key topics to nail:** Linear systems (state-space, transfer functions), stability (Lyapunov), PID control (tuning, limitations), LQR (optimal control, cost functions, Riccati equation), Model Predictive Control (MPC) concepts.

**Practice:** Simulate a cart-pole system. Implement PID, then LQR. Compare performance and understand why LQR is better.

---

## Phase 3: Bridging to Research (Jul-Aug 2026, ~6 weeks)

### 3A. SLAM Deep Dive (Weeks 21-23)
**Why:** SLAM appears in almost every SOP you wrote. Get ahead of it.

| Resource | Type | Focus |
|----------|------|-------|
| Stachniss SLAM lectures (continued) | Video | Full SLAM pipeline |
| Cadena et al. — *Past, Present, and Future of SLAM* (2016) | Survey paper | Landscape overview |
| Barfoot Ch. 8-10 | Textbook | Visual odometry, bundle adjustment |

**Practice:** Run ORB-SLAM3 or RTAB-Map on a public dataset (e.g., TUM RGB-D, KITTI). Understand the pipeline end-to-end.

---

### 3B. Paper Reading Practice (Weeks 21-26, ongoing)
**Why:** The #1 skill in a PhD. Start building the habit now.

**Method — 3-pass approach:**
1. **Pass 1** (5 min): Title, abstract, figures, conclusions. Decide if it's worth reading.
2. **Pass 2** (30 min): Read fully but skip proofs/details. Understand the contribution.
3. **Pass 3** (1-2 hrs): Reproduce the key result mentally or on paper.

**Suggested reading list (2-3 papers per week):**
- Dellaert & Kaess — *Factor Graphs for Robot Perception* (2017) — directly relevant to Georgia Tech
- Mur-Artal et al. — *ORB-SLAM* (2015) — foundational visual SLAM
- Wang et al. — *PyPose* (2023) — relevant to SUNY Buffalo / Prof. Chen Wang
- Heckman et al. — relevant papers from ARPG lab (CU Boulder)
- Forster et al. — *SVO: Semi-Direct Visual Odometry* (2014)
- Engel et al. — *LSD-SLAM* (2014) — direct methods vs. feature-based

---

### 3C. Tools & Software Fluency (Weeks 24-26)
**Why:** Hit the ground running in lab.

| Tool | What to learn | Resource |
|------|--------------|----------|
| ROS2 | Nodes, topics, transforms (tf2), launch files | Official ROS2 tutorials + "ROS2 for Beginners" (Udemy/YouTube) |
| GTSAM | Factor graphs, iSAM2 | GTSAM examples repo on GitHub |
| OpenCV + Open3D | Camera models, point clouds, ICP | Official docs + tutorials |
| PyTorch | If rusty: review autograd, dataloaders, training loops | PyTorch official tutorials |
| Linux/Docker | Comfortable with Ubuntu, Docker containers for robotics | Practice daily driving Ubuntu |

---

## Weekly Schedule Template

| Day | Activity | Hours |
|-----|----------|-------|
| Mon-Fri | Focused study (textbook + video) | 1.5-2 hrs/day |
| Saturday | Implementation / coding practice | 3-4 hrs |
| Sunday | Paper reading (Phase 3 onward) or rest | 1-2 hrs |

**Total: ~12-15 hours/week** — sustainable alongside other commitments.

---

## Milestone Checkpoints

| Date | Milestone |
|------|-----------|
| End of March | Can derive Kalman filter from Bayes' rule; comfortable with SVD, eigendecomposition |
| End of April | Solved a nonlinear least-squares problem with Gauss-Newton; understand convexity |
| End of May | Implemented EKF localization; can explain factor graphs vs. filtering |
| End of June | Comfortable with LQR derivation; simulated a controlled dynamical system |
| End of July | Ran a SLAM system on real data; reading 2-3 papers/week fluently |
| Mid-August | Comfortable with ROS2 basics; have a GitHub repo of all practice implementations |

---

## Output: Build a Portfolio Repo

Create a GitHub repo (e.g., `phd-prep`) with your implementations:
- `linear-algebra/` — SVD, least squares
- `estimation/` — KF, EKF, particle filter, factor graph examples
- `control/` — PID, LQR, cart-pole
- `slam/` — ORB-SLAM experiments, your own mini visual odometry
- `paper-notes/` — 1-page summaries of papers you read

This serves double duty: learning reinforcement + demonstrating initiative to your future advisor.
