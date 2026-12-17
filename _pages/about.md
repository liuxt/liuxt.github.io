---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Hi, my name is Xutong (James) Liu. I am now a Tenure-Track Assistant Professor at the [University of Washington](https://directory.tacoma.uw.edu/employee/xutongl), affiliated with the Department of Computer Science & Systems at the Tacoma School of Engineering & Technology. 
At UW, I build the [**L**earning, **E**valuation, and **A**dvanced **D**ecision-making (**LEAD**)](https://xutongliu.me/group/) research lab, check [group information](https://xutongliu.me/group/) for details if you are interested in joining us.

Previously, I was a postdoctoral researcher in [LIONS research group](https://research.ece.cmu.edu/lions/) at [Carnegie Mellon University](https://www.ece.cmu.edu/), fortunately advised by [Prof. Carlee Joe-Wong](https://www.andrew.cmu.edu/user/cjoewong/). Before that, I was a visiting postdoc in [SOLAR Lab](https://solar.cs.umass.edu/people.html) at the University of Massachusetts Amherst, fortunately advised by Prof. [Mohammad Hajiesmaili](https://groups.cs.umass.edu/hajiesmaili/), and a postdoctoral fellow in [ANSR Lab](http://ansrlab.cse.cuhk.edu.hk/) at the Chinese University of Hong Kong (CUHK), advised by [Prof. John C.S. Lui](http://www.cse.cuhk.edu.hk/~cslui/) (IEEE/ACM Fellow). 
I received my Ph.D. degree from the Computer Science and Engineering Department at CUHK in 2022, proudly advised by [Prof. John C.S. Lui](http://www.cse.cuhk.edu.hk/~cslui/). Prior to that, I received my bachelor’s degree with an honored rank (top 5%) from the University of Science and Technology of China (USTC) in 2017. I am also fortunate to be advised by [Dr. Wei Chen](https://www.microsoft.com/en-us/research/people/weic/) (IEEE/ACM Fellow, Chair of [MSR Asia Theory Center](https://www.microsoft.com/en-us/research/group/msr-asia-theory-center/)) during my internship at Microsoft Research.



<!---I am also very excited to co-organize the 3rd Annual Workshop on Learning-Augmented Algorithms: Theory and Applications at ACM SIGMETRICS 2025, taking place in June at Stony Brook University, New York, USA. We warmly welcome posters/talks if you're interested. For more details, please visit the [official workshop website](https://learning-augmented-algorithms.github.io/).  -->

Research
======

My research focuses on developing **structure-aware reinforcement learning (RL) and online learning** algorithms that leverage inherent action, feedback, and agent structures—such as smoothness, sparsity, and clustering—to enable data-efficient, scalable, and robust decision-making.
I aim to bridge theory and practical applications for cost-effective **LLM serving** (multi-model routing, semantic caching, KV cache transfer), mobile/edge/cloud/satellite **co-optimization** (VR/AR immersive computing, CDNs), and robust **multi-agent learning systems** (federated learning systems), guided by three core questions:

1. **Data Efficiency:** How much offline and/or online data is needed to identify near-optimal policies?
2. **Scalability:** How can we design algorithms that scale efficiently across high-dimensional action spaces and multiple agents?
3. **Robustness:** How can learning remain stable and adaptive in dynamic, uncertain, and heterogeneous learning environments?

My recent projects focus on building:

🚀 **<font color="blue">Structure-aware Online/Reinforcement Learning (RL)</font>**: 

* **Hybrid Reinforcement Learning** with Fused Offline-Online Data:<br> [[NeurIPS '26]](https://arxiv.org/abs/2605.05745), [[NeurIPS '25]](https://openreview.net/forum?id=kThBNZTMaw), [[ICML '25b]](https://arxiv.org/abs/2504.15812), [[KDD '25]](https://arxiv.org/pdf/2505.22254), [[DEMO @ ICML '26]](https://arxiv.org/abs/2510.26301)

* **Reinforcement Learning with Large Action Spaces**:<br> [[AIJ '26]](https://xutongliu.me/publications/), [[ICML '25a]](https://arxiv.org/abs/2501.19300), [[ICML '24]](https://arxiv.org/abs/2406.01386), [[NeurIPS '22]](https://arxiv.org/abs/2208.14837), [[ICML '21](https://arxiv.org/abs/2106.05065), 🎤️**<font color="red">Long Oral</font>**]
<!--* **Scalable Combinatorial Decision-making** under Uncertainty:<br> [[NeurIPS '22](https://arxiv.org/abs/2208.14837)], [[ICML '21](https://arxiv.org/abs/2106.05065), 🎤️**<font color="red">Long Oral</font>**]-->
* **Generalizable Combinatorial Online Learning** with Function Approximation:<br> [[ICLR '27a]](https://openreview.net/forum?id=7gTi76hpVy), [[IEEE TON '26]](https://ieeexplore.ieee.org/abstract/document/11391544), [[SIGMETRICS '25](https://arxiv.org/abs/2410.17075), 🏆**<font color="red">Best Paper Runner-Up</font>**], [[INFOCOM '24]](https://ieeexplore.ieee.org/document/10621257), [[ICML '23]](https://arxiv.org/abs/2303.17110)
* **Robust Multi-agent Reinforcement Learning** in Heterogeneous and Unreliable Environments:<br> [[ICLR '27b]](https://openreview.net/forum?id=OTn4LX7KlD), [[KDD '26]](https://arxiv.org/pdf/2511.03074), [[UAI '26]](https://arxiv.org/pdf/2606.10124), [[SIGMETRICS '26]](https://mengfanxu1997.github.io/assets/pdf/2502.08003v1.pdf), [[IEEE TON '26]](https://www.computer.org/csdl/journal/nw/5555/01/11513419/2gkdGlOVjkA), [[ICLR '25]](https://arxiv.org/abs/2408.08859), [[SIGMETRICS '25]](https://dl.acm.org/doi/10.1145/3711696), [[INFOCOM '25]](https://ieeexplore.ieee.org/document/11044618), [[AAAI '24]](https://arxiv.org/abs/2402.16312), [[NeurIPS '23]](https://arxiv.org/abs/2310.02717), [[UAI '23]](https://proceedings.mlr.press/v216/wang23a/wang23a.pdf), [[AISTATS '23]](https://proceedings.mlr.press/v206/chen23c/chen23c.pdf), [[ICLR '23]](https://openreview.net/forum?id=QTXKTXJKIh), [[UAI '23]](https://arxiv.org/abs/2208.14865)


🛜 **<font color="blue">Learning and Optimization for Networked AI Systems</font>**:

* **Cost-efficient Multi-Model Routing** for LLM Serving:<br> [[NeurIPS '26a]](https://arxiv.org/abs/2603.15647), [[NeurIPS '26b]](https://arxiv.org/abs/2510.12266), [[AAAI '26]](https://arxiv.org/abs/2506.17670), [[INFOCOM '26c](https://ieeexplore.ieee.org/document/11571205), 🏆**<font color="red">Top 10 Papers</font>**]
* **Semantic Caching for Low-Cost LLM Inference**:<br> [[Preprint '26]](https://arxiv.org/abs/2611.01077), [[Mobihoc '26]](https://research.ece.cmu.edu/lions/Papers/Semantic_LLM_Caching.pdf), [[EMNLP '26]](https://arxiv.org/abs/2509.15515), [[INFOCOM '26a]](https://arxiv.org/abs/2508.07675)
* **KV Cache Transfer and Expert Merging** for MoE and Long-Context Inference:<br> [[INFOCOM '26b]](https://arxiv.org/abs/2509.19781)
* **Edge/Cloud/Satellite Computing**, Multimedia Networking, and IoT Systems:<br> [[INFOCOM '27]](https://xutongliu.me/publications/), [[IEEE JSAC '26]](https://xutongliu.me/publications/), [[IEEE TMC '26]](https://www.computer.org/csdl/journal/tm/5555/01/11509286/2ggMvIMvqyk), [[ACM MM '24]](https://arxiv.org/abs/2407.20124), [[IEEE/ACM TON '24]](https://research.ece.cmu.edu/lions/Papers/Variance_ToN.pdf), [[INFOCOM '23]](https://research.ece.cmu.edu/lions/Papers/PMC_INFOCOM.pdf), [[IEEE TMC '22]](https://doi.org/10.1109/TMC.2022.3173792), [[INFOCOM '18]](http://appsrv.cse.cuhk.edu.hk/~liuxt/lmg-infocom-18.pdf)
<!--* **Conversational Recommendation Systems** and Social Network Marketing:<br> [[KDD '26]](https://arxiv.org/pdf/2511.03074), [[KDD '25]](https://arxiv.org/pdf/2505.22254), [[IEEE TKDE '24]](https://ieeexplore.ieee.org/document/10586787), [[AAAI '23]](https://arxiv.org/abs/2303.00315), [[AISTATS '22]](https://proceedings.mlr.press/v151/zuo22a.html)-->

<!---Collaborations
=======
For my research, I am fortunate to collaborate with many outstanding researchers, including [Dr. Wei Chen](https://www.microsoft.com/en-us/research/people/weic/) (IEEE/ACM Fellow, Chair of [MSR Asia Theory Center](https://www.microsoft.com/en-us/research/group/msr-asia-theory-center/)), [Dr. Siwei Wang](https://www.microsoft.com/en-us/research/people/siweiwang/) from Microsoft Research, [Prof. Jinhang Zuo](https://jhzuo.github.io/) from City University of Hong Kong, [Prof. Shuai Li](https://shuaili8.github.io/) from Shanghai Jiao Tong University, [Prof. Enhong Chen](http://staff.ustc.edu.cn/~cheneh/) (IEEE Fellow), [Prof. Defu Lian](https://faculty.ustc.edu.cn/liandefu), [Prof. Hong Xie](https://hongxie.github.io/) from University of Science and Technology of China, Prof. [Don Towsley](https://www.cics.umass.edu/faculty/directory/towsley_donald) (IEEE/ACM Fellow), [Dr. Xuchuang Wang](https://xuchuangw.com/) from the University of Massachusetts Amherst. 

**<font color="red">I am always open to new research collaborations with both industry and academia. Please contact me if you are interested!</font>**-->


<!--Selected Recent Publications
======

- **<font color="blue">[AAAI '26]</font>** [**Online Multi-LLM Selection via Contextual Bandits under Unstructured Context Evolution**](https://arxiv.org/abs/2506.17670)<br>
Manhin Poon, XiangXiang Dai, **Xutong Liu**, Fang Kong, John C.S. Lui, Jinhang Zuo.<br>
Accepted by the 40th Annual AAAI Conference on Artificial Intelligence (**AAAI**), 2026.<br>
[[arXiv]](https://arxiv.org/abs/2506.17670)

- **[Preprint]** [**HiLoRA: Adaptive Hierarchical LoRA Routing for Training-Free Domain Generalization**](https://arxiv.org/abs/2510.12266)<br>
Ziyi Han, Huanyu Wang, Zeyu Zhang, Xiangxiang Dai, **Xutong Liu**, John C.S. Lui.<br>
[[arXiv]](https://arxiv.org/abs/2510.12266)


- **<font color="blue">[INFOCOM ' 26]</font>** [**Faster, Smaller, and Smarter: Task-Aware Expert Merging for Online MoE Inference**](https://arxiv.org/abs/2509.19781)<br>
Ziyi Han, **Xutong Liu**, Ruiting Zhou, Xiangxiang Dai, John C.S. Lui.<br>
Accepted by IEEE International Conference on Computer Communications (INFOCOM), 2026. <br>
[[arXiv]](https://arxiv.org/abs/2509.19781)

- **<font color="blue">[NeurIPS '25]</font>** [**Learning Across the Gap: Hybrid Multi-armed Bandits with Heterogeneous Offline and Online Data**](https://openreview.net/forum?id=kThBNZTMaw)<br>
Qijia He, Minghan Wang, **Xutong Liu**, Zhiyong Wang, Fang Kong.<br>
The Thirty-nineth Conference on Neural Information Processing Systems (**NeurIPS**), 2025.<br> 
[[Openreview]](https://openreview.net/forum?id=kThBNZTMaw)

 - **[ICML '25]** [**Offline Learning for Combinatorial Multi-armed Bandits**](https://arxiv.org/abs/2501.19300)<br>
**Xutong Liu**, Xiangxiang Dai, Jinhang Zuo, Siwei Wang, Xuchuang Wang, Carlee Joe-Wong, John C.S. Lui, and Wei Chen.<br>
Accepted by the Forty-second International Conference on Machine Learning (**ICML**), 2024.<br>
[[arXiv]](https://arxiv.org/abs/2501.19300) [[slides]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/EZh0jVc2gi5NukWm7JQFl5QBjszqifYXhkzNQnXjaZb4lg?e=uxQuPS)

- **[<font color="blue">SIGMETRICS '25</font>, 🏆<font color="orange">Best Paper Runner-Up</font>]** [**Combinatorial Logistic Bandits**](https://arxiv.org/abs/2410.17075)<br>
**Xutong Liu**, Xiangxiang Dai, Xuchuang Wang, Mohammad Hajiesmaili, John C.S. Lui.<br>
The ACM International Conference on Measurement and Modeling of Computer Systems (**SIGMETRICS**), 2025.<br>
**Best Paper Runner-Up at SIGMETRICS 2025.**<br>
[[arXiv]](https://arxiv.org/abs/2410.17075) [[code]](https://github.com/xiangxdai/Combinatorial-Logistic-Bandit) [[slides]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/ER42N3lmARJJtS6LHJP1lpQBgaXQHx_Zoa3BNO93WygQFw?e=DP0bjD)


- **[ICML '24]** [**Combinatorial Multivariant Multi-Armed Bandits with Applications to Episodic Reinforcement Learning and Beyond**](https://arxiv.org/abs/2406.01386)<br>
**Xutong Liu**, Siwei Wang, Jinhang Zuo, Han Zhong, Xuchuang Wang, Zhiyong Wang, Shuai Li, Mohammad Hajiesmaili, John C.S. Lui, and Wei Chen.<br>
The 41st International Conference on Machine Learning (**ICML**), 2024.<br>
[[arXiv]](https://arxiv.org/abs/2406.01386) [[poster]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/EdrOuEVOm8tJuhSSqBoPpYsBbrfI2MPgBhLq94sK5TNu2Q) [[slides]](https://shuaili8.github.io/Talks/20241207%20Fudan%20-%20MDP%20is%20a%20special%20case%20of%20CMAB.pdf) (By **Prof. Shuai Li**)

- **<font color="blue">[NeurIPS '22]</font>** [**Batch-Size Independent Regret Bounds for Combinatorial Semi-Bandits with Probabilistically Triggered Arms or Independent Arms**](https://openreview.net/forum?id=6hzH8pohyPY&referrer=%5Bthe%20profile%20of%20Xutong%20Liu%5D(%2Fprofile%3Fid%3D~Xutong_Liu1))<br>
**Xutong Liu**, Jinhang Zuo, Siwei Wang, Carlee Joe-Wong, John C.S. Lui, Wei Chen.<br>
The 36th Conference on Neural Information Processing Systems (**NeurIPS**), 2022.<br>
[[arXiv]](https://arxiv.org/abs/2208.14837) 
[[paper]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/EZRAy5Hb_7hPsyNqu3riOuYByO02k5YCv3Ygy8EMIFrOyA?e=cugQLE)
[[slides]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/Ean0PkfNnwNDg23cGZNLoRkBWF5kXd0zThviP_QsJQStIQ?e=bdMohQ)
[[poster]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/EQxJVhpK0b5HhL7myGALkFQBfatSRtDhZJ7qfoAVsnrs3w?e=SjAuDS)

- **<font color="blue">[UAI '22]</font>** [**Federated Online Clustering of Bandits**](https://openreview.net/forum?id=rKUgiU8iqeq)<br>
**Xutong Liu**, Haoru Zhao, Tong Yu, Shuai Li, John C.S. Lui.<br>
The 38th Conference on Uncertainty in Artificial Intelligence (**UAI**), 2022.<br>
[[paper]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/EauadOh7FsZAoE_tutVVmJEBio97Me5QChl-SmYUnGeLWw?e=7eKVyI)
[[arXiv]](https://arxiv.org/abs/2208.14865)
[[slides]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/ERAW3_6n1BBJnVglYqu92E0BhU0tZfCczwvrJjUZdLqn5Q?e=XIa6Lq) 
[[poster]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/EVCWIpmaXrdKg5q8U7XcD0UBcsH65ueCag_U-grR58PCgA?e=d0i4Yx) 
[[code]](https://github.com/ZhaoHaoRu/Federated-Clustering-of-Bandits)


- **[ICML '21, 🎤️<font color="red">Long Oral</font>]** [**Multi-layered Network Exploration via Random Walks: From Offline Optimization to Online Learning**](http://proceedings.mlr.press/v139/liu21ae.html)<br>
**Xutong Liu**, Jinhang Zuo, Xiaowei Chen, Wei Chen, John C.S. Lui. <br>
The 38th International Conference on Machine Learning (**ICML**), **Long Oral**, 2021.<br>
[[paper]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/EdwTW-6sVO5HoWYDrbrS8m4BPahbSqgrr7DPLYlVCTpGdQ?e=x24PYU) 
[[arXiv]](https://arxiv.org/abs/2106.05065)
[[slides]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/ET5VkPfqnzNIv1gkK_N84BEBiwnM_yX_dE2tNzKCVkHMUg?e=2mNdjK) [[poster]](https://mycuhk-my.sharepoint.com/:b:/g/personal/1155098137_link_cuhk_edu_hk/Eai2eAbPtk9JpMWqK6CPDMgBIaUqn5933gxZ1wkSVtivIQ?e=tQQ3WI) 
[[video]](https://icml.cc/virtual/2021/session/12068#sl-video-8750)
 -->

News
======
- **Dec 2026**: Two papers have been accepted by **ICLR 2027**: "[Contextual Combinatorial Bandits with Post-Serving Contexts](https://openreview.net/forum?id=7gTi76hpVy)" and "[Frequency-Agnostic Online Clustering of Bandits via Local Certification](https://openreview.net/forum?id=OTn4LX7KlD)". Special congratulations to our undergraduate intern, Shuhuan Hu from the Department of Applied Mathematics at UW Seattle, on his first paper acceptance!
- **Dec 2026**: Our project "[Collaborative Research: NeTS: MIRROR: Mutually-aware Intelligent RAN-App Resource Optimization for Real-time Mobile Applications](https://www.nsf.gov/awardsearch/show-award?AWD_ID=2615737)" has been awarded by the National Science Foundation (NSF), with a total budget of $752K. I serve as the PI at CSS@UW, in collaboration with Prof. Carlee Joe-Wong (ECE@CMU), Prof. Bo Ji (CS@VT), and Prof. Lingjia Liu (ECE@VT). Big thank you to NSF and my collaborators!
- **Oct 2026**: I am invited as an Area Chair for ICML 2027.
- **Aug 2026**: As one of the **top ten papers in INFOCOM '26**, our paper has been recommended as fast-track for IEEE Transactions on Networking. 
- **July 2026**: I am invited as an SPC for AAAI 2027.
- **May 2026**: Our incoming Ph.D. student, Junkai Wang, received the [2026 UW GSFEI Top Scholar Award](https://facstaff.grad.uw.edu/advising-resources/funding-management/awards-funding-support/gsfei-top-scholar-awards/). Congratulations, Junkai!
- **April 2026**: Our incoming Ph.D. student, Junkai Wang from Fudan University, received his first journal acceptance from **IEEE Transactions on Networking** (TON). Congratulations, Junkai!
- **April 2026**: Our undergraduate intern, Jingyuan Liu from Nanjing University, is admitted to the **IEOR PhD program @ UC Berkeley**. Congratulations, Jingyuan!
- **April 2026**: I am invited as a TPC for IEEE INFOCOM 2027 and ACM Mobihoc 2026.
- **Dec. 2025**: Our works on LLM caching, MoE model merging, and constraint-aware combinatorial bandits have been accepted by **INFOCOM** 2026. 
- **Nov. 2025**: I am invited as a web chair for the 32nd International European Conference on Parallel and Distributed Computing (**Euro-Par** 2026).
- **Sept. 2025**: I join the University of Washington - Tacoma as a Tenure-Track Assistant Professor In CSS.
- **June. 2025**: I am invited as a TPC for ACM SIGMETRICS 2026 and ACM e-Energy 2026!
- **May. 2025**: Our paper “**Combinatorial Logistic Bandits**” has been selected as one of the [Best Paper Runner-Up at SIGMETRICS 2025](https://www.sigmetrics.org/sigmetrics2025/)!
- **Dec. 2024**: We are excited to co-organize the **3rd Annual Workshop on Learning-Augmented Algorithms: Theory and Applications** at **ACM SIGMETRICS 2025**. The workshop will take place at Stony Brook University, New York, USA. For more details, visit the [official workshop website](https://learning-augmented-algorithms.github.io/).
- **Sept. 2024**: I join **Carnegie Mellon University** as a postdoctoral researcher advised by Prof. Carlee Joe-Wong.
- **Oct. 2023**: I am visiting the University of Massachusetts Amherst as a visiting scholar advised by Prof. Mohammad Hajiesmaili.
- **April. 2023**: I am awarded RGC Postdoctoral Fellowship (**one of 50 awardees globally**)!


