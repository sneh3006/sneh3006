<!-- ===== Animated header ===== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Sneh%20Jani&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Robotics%20%C2%B7%20Reinforcement%20Learning%20%C2%B7%20Safe%20Control&descAlignY=58&descSize=18" alt="header"/>
</p>

<!-- ===== Typing animation ===== -->
<p align="center">
  <a href="https://github.com/sneh3006">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=800&color=36BCF7&center=true&vCenter=true&width=620&lines=Teaching+a+Unitree+G1+humanoid+to+walk+%F0%9F%A6%BF;Keeping+it+from+crashing+with+CBF-QP+safety+filters+%F0%9F%9B%A1%EF%B8%8F;PPO+%2B+MuJoCo+%2F+MJX+on+the+GPU+%E2%9A%A1;M.Tech+%40+DIAT+Pune+%C2%B7+Research+%40+R%26DE+DRDO;Open+to+Robotics+%2F+RL+%2F+AI+roles+%F0%9F%9A%80" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sneh-jani/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://twitter.com/Dreamhead_1544"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
  <!-- Replace YOUR_EMAIL and uncomment -->
  <!-- <a href="mailto:YOUR_EMAIL"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a> -->
  <img src="https://komarev.com/ghpvc/?username=sneh3006&style=for-the-badge&color=2c5364&label=PROFILE+VIEWS" alt="profile views"/>
</p>

<p align="center">
  <a href="#-about-me">About</a> •
  <a href="#-what-im-building">Research</a> •
  <a href="#-projects">Projects</a> •
  <a href="#-publications">Publications</a> •
  <a href="#-tech-stack">Stack</a> •
  <a href="#-github-activity">Activity</a>
</p>

---

## 🤖 About me

<img align="right" width="320" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sneh3006&layout=compact&theme=tokyonight&hide_border=true&card_width=320" alt="Top languages"/>

```python
class SnehJani:
    role       = "Robotics & RL Researcher"
    education  = {"M.Tech": "Automation & Robotics, DIAT Pune",
                  "B.Tech": "Computer Engineering, CSPIT CHARUSAT"}
    research   = "Safe navigation for the Unitree G1 humanoid @ R&DE, DRDO"
    interests  = ["Reinforcement Learning", "Control Barrier Functions",
                  "Humanoid Locomotion", "Computer Vision"]
    awards     = ["🏆 Best Paper, ICIVC 2024"]
    open_to    = ["Robotics / RL Engineer", "AI/ML Research", "CV / DL"]
    locations  = ["Pune", "Bengaluru", "Ahmedabad", "Remote"]
```

<br clear="right"/>

---

## 🚀 What I'm building

<details open>
<summary><b>🦿 Safe navigation for the Unitree G1 humanoid</b> · M.Tech thesis, R&DE DRDO · <i>click to expand / collapse</i></summary>
<br>

> *Terrain-Aware Port-Hamiltonian CLF-CBF QP for Navigation and Dynamic Obstacle Avoidance of Unitree G1*

A learned **PPO walking policy** handles locomotion. On top of it, a **port-Hamiltonian collision-cone CBF-QP safety filter** running at **50 Hz** corrects commands so the robot steers clear of moving obstacles.

| Metric | Baseline | With safety filter |
|---|:---:|:---:|
| Collision rate (dynamic obstacles) | 60% | **22.5%** |
| RMS velocity tracking error | 0.056 m/s | **0.031 m/s** |

📄 First part accepted at **IEEE WCAISR-2027** · 🔜 Next: terrain-aware navigation

</details>

<details>
<summary><b>⚡ G1 locomotion on the GPU</b> · PPO + MuJoCo → MJX</summary>
<br>

- Training a **29-DoF Unitree G1** to walk with PPO
- Moved from MuJoCo to **MJX** so thousands of environments can train in parallel on the GPU
- Rewards for foot clearance, air time, gait phase, slip, energy and posture
- Next step: varied terrain, so one policy learns where it can and can't walk

</details>

---

## 📂 Projects

<details open>
<summary><b>Click a project for details</b></summary>
<br>

<details>
<summary>🩺 <b>Liver Tumor Segmentation</b> · Dice <b>0.7683</b></summary>

Segments liver tumors from CT scans with a deep learning model. Open source.
<br>🔗 <a href="https://github.com/sneh3006/Liver-Cancer-Segmentation-">Repository</a> · `Python` `Deep Learning` `Jupyter`
</details>

<details>
<summary>🛣️ <b>Lane Detection: e-Yantra Robotics Competition (Niti Vahan)</b> · <b>49.35 / 50</b></summary>

Lane and centre-line detection for an autonomous vehicle task; a Stanley controller for path tracking comes next.
<br>`Python` `OpenCV`
</details>

<details>
<summary>💬 <b>Sentiment Analysis</b> · 🏆 <b>Best Paper Award, ICIVC 2024</b></summary>

NLP research on sentiment classification, presented at ICIVC 2024.
<br>`Python` `NLP`
</details>

<details>
<summary>🤖 <b>Student Chatbot</b></summary>

Conversational assistant for student queries, built on Rasa 3.
<br>🔗 <a href="https://github.com/sneh3006/Student_Chatbot">Repository</a> · `Rasa` `Python`
</details>

</details>

---

## 📄 Publications

| Venue | Topic | Status |
|---|---|---|
| **IEEE WCAISR-2027** · Chandigarh University | Port-Hamiltonian CBF-QP safety filter for humanoid obstacle avoidance | ✅ Accepted |
| **ICIVC 2024** | Sentiment analysis | 🏆 Best Paper Award |

---

## 🛠 Tech stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,cpp,pytorch,opencv,linux,ubuntu,git,github,vscode,latex,notion&perline=11" alt="skills"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MuJoCo-1F2937?style=for-the-badge" />
  <img src="https://img.shields.io/badge/MJX%20%2F%20JAX-1F2937?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Stable--Baselines3-1F2937?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PPO-1F2937?style=for-the-badge" />
  <img src="https://img.shields.io/badge/CLF--CBF%20QP-1F2937?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Gymnasium-1F2937?style=for-the-badge" />
</p>

<details>
<summary>🌱 <b>Currently learning</b></summary>
<br>

- [ ] Writing clean, from-scratch RL environments and training code
- [ ] Data structures & algorithms: NeetCode 80, Dec 2026 – Jan 2027
- [ ] ROS 2 and sim-to-real deployment

</details>

---

## 📈 GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=sneh3006&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=sneh3006&theme=tokyo-night&hide_border=true&area=true" alt="Activity graph"/>
</p>

<!-- Snake animation: works after you add .github/workflows/snake.yml (see that file) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sneh3006/sneh3006/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sneh3006/sneh3006/output/github-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/sneh3006/sneh3006/output/github-snake.svg" />
  </picture>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" alt="footer"/>
</p>
