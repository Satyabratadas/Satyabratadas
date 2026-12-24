<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img src="./assets/header-dark.svg" width="100%" alt="Satyabrata Das. Computer vision and AI systems that ship." />
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/satyabrata-lm10/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://satyabratadas.github.io/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://devpost.com/satyabratadas996"><b>Devpost</b></a> &nbsp;·&nbsp;
  <a href="https://www.kaggle.com/satyabratadas10"><b>Kaggle</b></a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/Satyabratadas10/"><b>LeetCode</b></a> &nbsp;·&nbsp;
  <a href="https://x.com/Satyabrata_13"><b>X</b></a> &nbsp;·&nbsp;
  <a href="mailto:satyabrata.das1312@gmail.com"><b>Email</b></a>
</p>

I build computer vision and AI agent systems that run in real time on ordinary hardware. I'm finishing an M.S. in AI Systems at the University of Florida, after 2+ years as a software engineer shipping production iOS apps.

**Open to full-time ML, computer vision and AI engineering roles from May 2027.** Remote works, and I'm happy to relocate.

### Now

- **Evy**, Software Engineer, Machine Learning. I own the eye-tracking system: 40 FPS on consumer webcams, tested across 50 setups of glare, head pose and low light.
- **TEA Lab, University of Florida**, Graduate Research Assistant. I work on guaranteed error bounds for camera poses in 3D reconstruction. On our benchmark, coverage of the true pose went from under 10% to over 90%.

### Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://youtu.be/28D1QIcsdzI"><img src="https://img.youtube.com/vi/28D1QIcsdzI/maxresdefault.jpg" width="100%" alt="Albie demo video: a green 3D alligator standing on a round desk" /></a>
      <h4><a href="https://github.com/builtbyd3v/Albie">Albie</a></h4>
      <p>A mixed-reality engineering desk on Meta Quest 3. You talk, and an AI gator writes code, edits CAD and trains models around you. By voice alone it took a CIFAR-10 model from 60.6% to 79.0%.</p>
      <p>I designed the voice architecture and built the ML desk.</p>
      <p>🏆 <b>1st place and MLH Best Open Source, Gator Hack V</b></p>
      <p><a href="https://youtu.be/28D1QIcsdzI">Video</a> · <a href="https://devpost.com/software/albie">Devpost</a> · <a href="https://github.com/builtbyd3v/Albie">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://youtu.be/-sQQZBR6b8Q"><img src="https://img.youtube.com/vi/-sQQZBR6b8Q/maxresdefault.jpg" width="100%" alt="PatchWarden demo video: a red stack trace on the left, a green verified shield on the right" /></a>
      <h4><a href="https://github.com/AIForge10/patchwarden">PatchWarden</a></h4>
      <p>An incident-response agent. It reproduces a crash in a sandbox, writes the fix, and opens a pull request only after tests prove it. Then it looks for a second bug nobody reported.</p>
      <p>32 live runs, 0 false positives, on NVIDIA Nemotron.</p>
      <p><a href="https://p01--patchwarden-api--smbsdvp245v8.code.run/ui/"><b>Try it live</b></a> · <a href="https://youtu.be/-sQQZBR6b8Q">Video</a> · <a href="https://github.com/AIForge10/patchwarden">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Satyabratadas/orchard-sam-prompt-study"><img src="./assets/orchard-sam.svg" width="100%" alt="Line chart. When the prompt is off by half the apple radius, click plus background click keeps a mean IoU of 0.69 while a bounding box falls to 0.42." /></a>
      <h4><a href="https://github.com/Satyabratadas/orchard-sam-prompt-study">How to prompt SAM in an orchard</a></h4>
      <p>A study of how little human guidance Segment Anything needs. I tested SAM and SAM 2.1 on 5,293 apples. One click on the apple plus one on the background holds up when the prompt is careless; a box does not.</p>
      <p><a href="https://github.com/Satyabratadas/orchard-sam-prompt-study#key-findings">Findings</a> · <a href="https://github.com/Satyabratadas/orchard-sam-prompt-study">Code and data tables</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://youtu.be/x_zTx4f8rk4"><img src="./assets/pharmaguard.jpg" width="100%" alt="PharmaGuard: five hospitals on a 3D map of Arizona, linked by transfer routes" /></a>
      <h4><a href="https://github.com/AIForge10/PharmaGuard">PharmaGuard</a></h4>
      <p>When a drug shortage hits, it shows which hospital runs out first and plans stock transfers inside Jira. A solver does the math, and nothing is written until a pharmacist approves.</p>
      <p>I built the Rovo agent, its actions and the MCP tools. Entered in Atlassian Codegeist 2026.</p>
      <p><a href="https://youtu.be/x_zTx4f8rk4">Video</a> · <a href="https://devpost.com/software/pharmaguard-a9hxbf">Devpost</a> · <a href="https://github.com/AIForge10/PharmaGuard">Code</a></p>
    </td>
  </tr>
</table>

#### More builds

- **[CypressWatch](https://github.com/AIForge10/CypressWatch)**: daily hazard score for 60 Florida power-plant sites, with lightning stop-work alerts. 0.889 ROC AUC against 0.664 for a month-only baseline. LightGBM, SHAP, FastAPI. [Crew app](https://cypresswatch-crew.app.space)
- **[BackFill](https://github.com/AIForge10/BackFill)**: tests whether companies that can still supply a drug beat the market during an FDA shortage. Rules, inputs and results are anchored on Solana. 🏆 **Solana Track winner, Gator Quant Hacks**
- **[Bend With Us](https://github.com/AIForge10/RehabBuddy)**: physical-therapy coach that measures joint angles from any webcam and counts reps out loud. Video never leaves the device. MediaPipe Pose, React, FastAPI.
- **[JuggleIQ](https://github.com/SportsAnalytics10/JuggleIQ)**: finds every touch in a soccer-juggling video and coaches rhythm, height and drift. YOLO, Kalman filter, MediaPipe. [Video](https://youtu.be/s3JzzzPyIjI)
- **[SummarIQ](https://github.com/Satyabratadas/SummarIQ)**: shows what changed between the equations of two arXiv papers, with the evidence for each match. In progress.

### Awards

- **Gator Hack V** (Oct 2026): 1st place overall and MLH Best Open Source, for Albie
- **Gator Quant Hacks** (Oct 2026): Solana Track winner, for BackFill
- **NASA EMERGE Data Hackathon** (Jan 2026): Data Analysis Recognition, Intermediate Track

### Tools I use

| Area | Tools |
| :--- | :--- |
| **Vision and ML** | PyTorch, TensorFlow, OpenCV, MediaPipe, YOLO, SAM, scikit-learn, LightGBM |
| **LLMs and agents** | Claude Agent SDK, MCP, LangChain, RAG, FAISS, Hugging Face Transformers |
| **Production** | FastAPI, Docker, WebSockets, GitHub Actions, Prometheus, Grafana, AWS, GCP, PostgreSQL |
| **Languages** | Python, C++, TypeScript, JavaScript, SQL, Swift |

### Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-rainbow.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile-3d-contrib/profile-season.svg" />
    <img src="./profile-3d-contrib/profile-night-rainbow.svg" width="100%" alt="3D graph of my GitHub contributions over the past year, with a language breakdown" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Satyabratadas/Satyabratadas/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Satyabratadas/Satyabratadas/output/github-snake.svg" />
    <img src="https://raw.githubusercontent.com/Satyabratadas/Satyabratadas/output/github-snake.svg" width="100%" alt="Animated snake eating my GitHub contribution graph" />
  </picture>
</p>

<details>
<summary>GitHub and LeetCode stats</summary>
<br />

<!-- Stats served from my own Vercel instance (github-readme-stats fork, PAT_1 env var). -->
<p align="center">
  <img src="https://github-readme-stats-steel-kappa-65.vercel.app/api?username=Satyabratadas&show_icons=true&hide_border=true&bg_color=0b1012&title_color=ff8a3d&icon_color=ff8a3d&text_color=aab1af&count_private=true&include_all_commits=true" height="180" alt="GitHub stats for Satyabratadas" />
  <img src="https://github-readme-stats-steel-kappa-65.vercel.app/api/top-langs/?username=Satyabratadas&layout=compact&hide_border=true&bg_color=0b1012&title_color=ff8a3d&text_color=aab1af&count_private=true&langs_count=10" height="180" alt="Most used languages" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Satyabratadas&hide_border=true&background=0b1012&ring=ff8a3d&fire=ff8a3d&currStreakLabel=ff8a3d&sideLabels=aab1af&currStreakNum=f3f1ea&sideNums=f3f1ea&dates=aab1af" alt="GitHub contribution streak" />
</p>
<p align="center">
  <a href="https://leetcode.com/u/Satyabratadas10/"><img src="https://leetcard.jacoblin.cool/Satyabratadas10?theme=dark&font=Nunito&ext=heatmap" alt="LeetCode problems solved and activity heatmap" /></a>
</p>

</details>

<p align="center">
  Gainesville, Florida · <a href="mailto:satyabrata.das1312@gmail.com">satyabrata.das1312@gmail.com</a>
</p>
