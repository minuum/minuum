### Minwoo Lee (이민우)

B.S. Candidate in Artificial Intelligence, Kangnam University (Expected Feb. 2027, GPA 4.27 / 4.5)  
**Research Interests:** Vision-Language-Action (VLA) Models, Mobile Robot Navigation, On-Device Embodied AI  
**Stack & Hardware:** `PyTorch` · `ROS2` · `Jetson Orin NX` · `Serbot 2` · `LIBERO` · `Habitat`

<p>
  <a href="https://minuum.github.io/"><img src="https://img.shields.io/badge/Homepage-minuum.github.io-24292f?style=flat-square" alt="Homepage" /></a>
  <a href="https://minuum.github.io/CV_MinwooLee.pdf"><img src="https://img.shields.io/badge/CV-PDF-0969da?style=flat-square" alt="CV PDF" /></a>
  <a href="https://minuum.github.io/EdgeGroundVLA/"><img src="https://img.shields.io/badge/Project-EdgeGround--VLA-1f883d?style=flat-square" alt="EdgeGround-VLA" /></a>
  <a href="https://scholar.google.com/citations?user=vXjVaH4AAAAJ"><img src="https://img.shields.io/badge/Google_Scholar-Profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white" alt="Google Scholar" /></a>
  <a href="mailto:minwool0357@gmail.com"><img src="https://img.shields.io/badge/Email-minwool0357%40gmail.com-57606a?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

I focus on deploying lightweight grounding-to-action policies on embedded hardware (`Jetson Orin NX` + `ROS2`) and diagnosing why policies that look accurate offline fail during closed-loop execution, including background sensitivity and goal-proximity stopping errors.

---

#### Real-Robot VLA Progression (`Serbot 2` + `Jetson Orin NX`)

- **Stage 1 · EdgeGround-VLA** *(JKSCI Nov. 2026)*  
  Dual frozen grounding encoders (OWLv2 + Kosmos-2) with a 0.866M-parameter 3-DoF action head (1.128M trained / 459M total, 10 Hz ROS2 ZOH). Achieved 95.0% seen-start (100 trials) and 92.0% across 300 real-robot trials (basket FPE 37–41 cm).
- **Stage 2 · EGVLA-2 AG28** *(Modular Florence-2 + Flow-Matching)*  
  Single Florence-2 grounder (`beam1_fp16`) + Flow-Matching (`C_pi0_adaln`) + MOD-DR-Safe deceleration (`stop_area >= 0.28`), reducing basket FPE to 16–18 cm and enabling zero-shot unseen-chair navigation (FPE 51–55 cm).
- **Stage 3 · EGVLA-3 Soft-Loc E2E** *(Differentiable Spatial Bottleneck)*  
  End-to-end Florence-2 Decoder LoRA with differentiable `<loc_0~999>` Softmax spatial expectation and Flow-Matching (`softloc_fp16`), removing discrete string-parsing bottlenecks (zero-shot chair FPE 63–64 cm, seen basket FPE 26–29 cm).

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/EdgeGroundVLA_Driving.jpg" alt="Serbot 2 Real-Robot Navigation" /><br />
      <sub>Real-robot navigation on Serbot 2 + Jetson Orin NX (<a href="https://minuum.github.io/">Video Demos</a>)</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/EdgeGroundVLA_BBox_HUD.jpg" alt="On-board Grounding BBox and Control HUD" /><br />
      <sub>On-board grounding BBox &amp; velocity command HUD</sub>
    </td>
  </tr>
</table>

---

#### Publications

- **EdgeGround-VLA: A Lightweight Model Fusing Heterogeneous Grounding Encoders for Goal-Directed Navigation in Wheeled Robots**  
  **Min-Woo Lee**, In-Yeop Choi · *JKSCI*, Vol. 31, No. 11, pp. 151–165, Nov. 2026 (KCI) · [DOI](https://doi.org/10.9708/jksci.2026.31.11.151) · [KCI](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003405866) · [Project Page](https://minuum.github.io/EdgeGroundVLA/)
- **Designing Conversational AI Services Using RAG-Based Loneliness Analysis for Koreans**  
  Seungwoo Woo, **Minwoo Lee**, Seongmin Bae, Chaebean Song, Jihoon Seo · *JCCT*, Vol. 10, No. 6, Nov. 2024 · *IPACT 2024 Outstanding Paper Award* · [DOI](https://doi.org/10.17703/JCCT.2024.10.6.625)
