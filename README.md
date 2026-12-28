<div align="center">

<img src="./assets/banner.svg" alt="Tloml — 具身智能 · 嵌入式 · 桌面光伏电站" width="100%"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2600&pause=900&color=FFB02E&center=true&vCenter=true&width=760&lines=%E6%84%9F%E7%9F%A5+%E2%86%92+%E9%A2%84%E6%B5%8B+%E2%86%92+%E5%AD%AA%E7%94%9F+%E2%86%92+%E8%A1%8C%E5%8A%A8;ESP32-S3+%C2%B7+SolarMind+%C2%B7+Embodied+Intelligence;%E6%83%B3%E6%B3%95%E5%BE%88%E5%A4%9A%EF%BC%8C%E5%B0%B1%E4%B8%80%E4%B8%AA%E4%B8%80%E4%B8%AA%E6%8A%8A%E5%AE%83%E4%BB%AC%E5%81%9A%E6%88%90%E7%9C%9F%E7%9A%84" alt="Typing SVG"/>

</div>

---

## 🤖 我在做什么

我是一名物联网方向的大学生，长期主线是 **曜巡 SolarMind**：用一座桌面光伏电站，串联大学期间的研究与动手实践。

```mermaid
flowchart LR
    A["☀️ 光伏板<br/>桌面电站"] --> B["📡 ESP32-S3<br/>传感器感知"]
    B --> C["🧠 PG-BRF-TCN<br/>算法预测发电量"]
    C --> D["🪞 三维孪生<br/>预测 vs 实测"]
    D --> E["🚗 巡检小车<br/>到现场查原因"]
    E -.->|"反馈修正"| B
    style A fill:#ffb02e,color:#07182e,stroke:#ff7a1a
    style B fill:#123a5e,color:#fff,stroke:#7fd4ff
    style C fill:#123a5e,color:#fff,stroke:#35e0c2
    style D fill:#123a5e,color:#fff,stroke:#7fd4ff
    style E fill:#35e0c2,color:#07182e,stroke:#35e0c2
```

## 🌱 想法与进展

| 方向 | 进展 |
| --- | --- |
| 📄 PG-BRF-TCN 论文 | 轻量化日前光伏预测，稿件已迭代到 Rev13；ESP32-S3 同板实测 **7.723 ms**（对比 57.568 ms）。证据归档见 [pg-brf-tcn-evidence](https://github.com/12345asdfghhhj/pg-brf-tcn-evidence) |
| 🤖 具身智能 | MediaPipe + ESP32 机械手、Wi-Fi CSI 无接触感知、四足机器人与 ROS 2 小车等一系列动手实验 |
| ⚡ 嵌入式 | ESP32 / ESP32-S3、STM32、PCA9685 舵机控制、Wi-Fi 感知 |
| 🌱 SolarMind | 路线已定：先论文，再软件，长期做三维孪生 |

<details>
<summary><b>🔍 点开看我的实验清单</b></summary>

<br/>

- 🦾 **机械手**：MediaPipe 手势识别 → ESP32 执行
- 🐕 **四足机器人**：8 自由度舵机四足，MuJoCo + PPO 强化学习沙盒
- 🚗 **智能小车**：差速驱动、ROS 2 Humble、Gazebo 孪生、PID 固件
- 📡 **无接触感知**：Wi-Fi CSI 老年照护感知管线（ESP32-S3 + Android + Python）
- ❤️ **生命体征监测**：STM32F103 + 三轴云台固件
- ☀️ **光伏预测**：1,348 参数轻量模型，ESP32-S3 边缘部署实测

</details>

## ⭐ 代表作

<div align="center">

<a href="https://github.com/12345asdfghhhj/pg-brf-tcn-evidence"><img src="https://github-readme-stats.vercel.app/api/pin/?username=12345asdfghhhj&repo=pg-brf-tcn-evidence&theme=tokyonight&hide_border=true" alt="pg-brf-tcn-evidence"/></a>
<a href="https://github.com/12345asdfghhhj/MediaPipe-"><img src="https://github-readme-stats.vercel.app/api/pin/?username=12345asdfghhhj&repo=MediaPipe-&theme=tokyonight&hide_border=true" alt="MediaPipe-"/></a>

<a href="https://github.com/12345asdfghhhj/RUVIEW-WIFI-ESPectre"><img src="https://github-readme-stats.vercel.app/api/pin/?username=12345asdfghhhj&repo=RUVIEW-WIFI-ESPectre&theme=tokyonight&hide_border=true" alt="RUVIEW-WIFI-ESPectre"/></a>
<a href="https://github.com/12345asdfghhhj/origincar"><img src="https://github-readme-stats.vercel.app/api/pin/?username=12345asdfghhhj&repo=origincar&theme=tokyonight&hide_border=true" alt="origincar"/></a>

</div>

## 🛠️ 技术栈

<div align="center">

![ESP32](https://img.shields.io/badge/ESP32--S3-embedded-E7352C?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-Humble-22314E?style=for-the-badge&logo=ros&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-RL-FFB02E?style=for-the-badge)

<br/><br/>

<img src="https://github-readme-stats.vercel.app/api?username=12345asdfghhhj&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="GitHub stats" height="165"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=12345asdfghhhj&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" height="165"/>

<br/><br/>

<img src="https://streak-stats.demolab.com?user=12345asdfghhhj&theme=tokyonight&hide_border=true" alt="GitHub streak"/>

</div>

---

<div align="center">

*想法很多，就一个一个把它们做成真的。*

</div>
