<img alt="Free Palestine" src="./resources/fbm_banner.jpg">

<div align="center">
<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Maple+Mono+NF+CN&weight=900&size=24&duration=4200&pause=800&color=FF770F&center=true&vCenter=true&random=true&width=435&lines=Bonjour%F0%9F%91%8B;%F0%9F%92%A1Apportez+de+la+Cr%C3%A9ativit%C3%A9" alt="Typing SVG" /></a>
</div>

<div align="center" style="display: flex; gap: 16px;">
    <img alt="dancing-snoopy" height=64 src="./resources/dancing-snoopy.gif" />
    <img alt="dancing-snoopy" height=64 src="./resources/checking-out-the-gift-snoopy.gif" />
    <img alt="dancing-snoopy" height=64 src="./resources/giving-gift-snoopy.gif" />
    <img alt="dancing-snoopy" height=64 src="./resources/snoopy-woodstock-christmas.gif" />
    <img alt="dancing-snoopy" height=64 src="./resources/beer-snoopy.gif" />
</div>

<p align="center">
    <b> 
        🧑‍🎓 University Undergraduate / 💻 Open Source Developer / 🔬 Junior Researcher / 🎥 Weekend Photographer
    </b>
</p>

<div align="center" style="display: flex; gap: 20px;">
    <img alt="Status" height=188 src="./profile/stats.svg" />
    <img alt="Top Languages" height=188 src="./profile/top-langs.svg" />
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cle2ment/Cle2ment/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Cle2ment/Cle2ment/output/github-snake.svg" />
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/Cle2ment/Cle2ment/output/github-snake.svg" />
  </picture>
</div>

```rust
use std::future::Future;
use std::task::{Context, Poll, Waker};

fn block_on<T>(f: impl Future<Output = T>) -> T {
    let waker = Waker::noop();
    let mut f = Box::pin(f);
    match f.as_mut().poll(&mut Context::from_waker(&waker)) {
        Poll::Ready(v) => v,
        Poll::Pending => unreachable!(),
    }
}

async fn hello() -> String {
    "👋 Bienvenue sur ma page d'accueil ~".into()
}

fn main() {
    println!("{}", block_on(hello()));
}
```

> _"👋 Bienvenue sur ma page d'accueil ~"_

## About ME

- 🏫 University Undergraduate in _Mechanical Engineering_
- 🐕‍🦺 Outstanding Individual in Youth Volunteer Service
- 🔬 Junior Researcher in _Machanical Engineering_ & _Intelligent Manufacturing Engineering_
- 💻 Open Source Developer & Maintainer
- 🧑‍🏫 University Peer Academic Mentor
- 🏡 Snoopy Fan!
- 📷 Amateur Photographer
- ✈️ Sparetime UAV Pilot
- 🥉 Bronze Medalist of the Advantech® National AIoT Competition

## Tech Stack

### 💻 Develop

<div style="display: flex; justify-content: left; gap: 8px;">
    <img alt="c" height=32 src="https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoSize=auto&logoColor=white" />
    <img alt="cpp" height=32 src="https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoSize=auto&logoColor=white" />
    <img alt="rust" height=32 src="https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoSize=auto&logoColor=white" />
    <img alt="zig" height=32 src="https://img.shields.io/badge/Zig-F7A41D?style=flat&logo=zig&logoSize=auto&logoColor=white" />
</div>
<div style="display: flex; justify-content: left; gap: 8px;">
    <img alt="python" height=32 src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoSize=auto&logoColor=white" />
    <img alt="typescript" height=32 src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoSize=auto&logoColor=white" />
    <img alt="javascript" height=32 src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoSize=auto&logoColor=white" />
    <img alt="lua" height=32 src="https://img.shields.io/badge/Lua-000080?style=flat&logo=lua&logoSize=auto&logoColor=white" />
</div>
<div style="display: flex; justify-content: left; gap: 8px;">
    <img alt="cuda" height=32 src="https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoSize=auto&logoColor=white" />
    <img alt="vulkan" height=32 src="https://img.shields.io/badge/Vulkan-A41E22?style=flat&logo=vulkan&logoSize=auto&logoColor=white" />
    <img alt="ispc" height=32 src="https://img.shields.io/badge/ISPC-0071C5?style=flat&logo=intel&logoSize=auto&logoColor=white" />
</div>
<div style="display: flex; justify-content: left; gap: 8px;">
    <img alt="threejs" height=32 src="https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoSize=auto&logoColor=white" />
</div>

### 🔬 Research

<div style="display: flex; justify-content: left; gap: 8px;">
    <img alt="latex" height=32 src="https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoSize=auto&logoColor=white" />
    <img alt="typst" height=32 src="https://img.shields.io/badge/Typst-239DAD?style=flat&logo=typst&logoSize=auto&logoColor=white" />
</div>
<div style="display: flex; justify-content: left; gap: 8px;">
    <img alt="cad" height=32 src="https://img.shields.io/badge/CAD-E51050?style=flat&logo=autocad&logoSize=auto&logoColor=white" />
    <img alt="eda" height=32 src="https://img.shields.io/badge/EDA-1765F6?style=flat&logo=easyeda&logoSize=auto&logoColor=white" />
    <img alt="3dprint" height=32 src="https://img.shields.io/badge/3D_Printing-00AE42?style=flat&logo=bambulab&logoSize=auto&logoColor=white" />
</div>
<div style="display: flex; justify-content: left; gap: 8px;">
    <img alt="pytorch" height=32 src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=numpy&logoSize=auto&logoColor=white" />
    <img alt="scipy" height=32 src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=numpy&logoSize=auto&logoColor=white" />
    <img alt="numpy" height=32 src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoSize=auto&logoColor=white" />
</div>
<div style="display: flex; justify-content: left; gap: 8px;">
    <img alt="arduino" height=32 src="https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoSize=auto&logoColor=white" />
    <img alt="keil" height=32 src="https://img.shields.io/badge/Keil-394049?style=flat&logo=armkeil&logoSize=auto&logoColor=white" />
    <img alt="stm" height=32 src="https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoSize=auto&logoColor=white" />
</div>

## Connect

- 📫 For Research Cooperation & Develop Contact: yikun.chen@njust.edu.cn
- 💾 Open Source Entrance: https://github.com/Cle2ment

## Activities

<a href="https://github.com/ashutosh00710/github-readme-activity-graph">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-activity-graph-drab.vercel.app/graph?username=Cle2ment&theme=github-dark" />
    <img alt="Cle2ment's github activity graph" src="https://readme-activity-graph-drab.vercel.app/graph?username=Cle2ment&theme=github-light" />
  </picture>
</a>

<!---
BoningtonChen/BoningtonChen is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.

Powered by:
    Readme Typing SVG
    Shields.io
    Simple-Icons
    GitHub Readme Stats
    GitHub Readme Activity Graph
--->
