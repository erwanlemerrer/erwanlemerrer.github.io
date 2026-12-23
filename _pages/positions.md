---                                                                                                                                                                                      
layout: archive                                                                                                                                                                          
title: "Positions"                                                                                                                                                                       
permalink: /positions/                                                                                                                                                                   
author_profile: true                                                                                                                                                                     
---  

# Open positions

## 1. Postdoc: From AI audits to AI security, an information gain hierarchy

| | |
|---|---|
| **Position** | Postdoc, 12 to 18 months |
| **Status** | Available now |
| **Host** | Inria/IRISA, Rennes, France; [ARTISHAU](https://team.inria.fr/artishau/) team |
| **Funding** | SequoIA cluster, [chair FANG](https://cluster-sequoia.univ-rennes.fr/fr/ai-audits-offensive-information-gain-portee-par-erwan-le-merrer) |
| **Contact** | Erwan Le Merrer, [erwan.le-merrer@inria.fr](mailto:erwan.le-merrer@inria.fr) |
| **Posted** | December 2026 |
| **PDF** | [FANG_postdoc-dec26.pdf](https://github.com/erwanlemerrer/erwanlemerrer.github.io/blob/d987c893ffc8f9a23e3c4a3ac1041052d6140eba/files/FANG_postdoc-dec26.pdf) |


### Introduction

AI-based models are now core to a wide range of applications, including highly critical ones. The stakes are considerable for the companies or institutions deploying them, as the largest training runs are projected to cost more than a billion dollars by 2027 [[7]](https://arxiv.org/abs/2405.21015). This clearly calls for defending them against attacks, like copy or extraction [[2]](https://messervices.cyber.gouv.fr/guides/en-security-recommendations-generative-ai-system), [[17]](https://doi.org/10.1007/s00521-019-04434-z).

In parallel, institutions such as state regulators have to ensure that these models operate according to the law, in particular with regard to possible discrimination [[19]](https://doi.org/10.1007/s43681-023-00343-z). Researchers are then tasked with providing auditors with algorithms to assess important metrics. In such black-box audits, where an auditor has no access to the remotely operated model's internals, the goal is to stealthily (i.e., with a few queries only) estimate some metrics, such as fairness [[8]](https://doi.org/10.3233/faia240604), [[24]](https://proceedings.mlr.press/v162/yan22c.html) or shadow banning [[18]](https://doi.org/10.1109/infocom42981.2021.9488792). Platforms may also manipulate their answers [[9]](https://doi.org/10.1609/aaai.v34i01.5377), [[12]](https://doi.org/10.1109/satml59370.2024.00038), [[15]](https://doi.org/10.1038/s42256-020-0216-z). We recently studied when an auditor can prevent or detect this [[10]](https://proceedings.mlr.press/v267/garcia-bourree25a.html), [[11]](https://doi.org/10.1007/978-3-032-37654-1_24), and argued for audits that account for such antagonistic interests [[16]](https://doi.org/10.1145/3780103).

Interestingly, this audit setup is conceptually very close to offensive information gain, a link that the literature only starts to consider [[1]](https://arxiv.org/abs/2609.40034). Indeed, potential attackers are incentivized to leak information out of deployed models [[20]](https://arxiv.org/abs/2502.05206v6), [[21]](https://doi.org/10.1109/cvpr46437.2021.01029), [[22]](https://doi.org/10.1109/icassp43922.2022.9746293). Motivations range from economic intelligence, or obtaining implementation details, to simply avoiding development costs by copying deployed models. An auditor is interested in stealthy observation, to avoid disrupting the audited model with too many queries. Similarly, an attacker desires stealthiness to avoid being detected and cut off, and favors simple tactics in practice [[3]](https://doi.org/10.1109/satml54575.2023.00031). Yet auditors generally want a precise estimation of a single property (e.g., male/female fairness), while attackers aim at a global picture of the model.

Thus, there is an avenue to devise offensive methods in between stealthy audits and global attacks, to leak novel model characteristics. The ambition of our group is to bridge the gap between these two critical setups: legal auditing and offensive security, in the domain of modern deployed AI models. From this standpoint, and from the body of work in AI auditing, we expect new insights for attacking and defending these models.

For instance, we proposed a unified way to approach model fingerprinting [[13]](https://doi.org/10.1609/aaai.v39i16.33848), of interest for an auditor to guess which model she is observing on a platform. A few dozen queries can also distinguish known configurations of the same LLM (e.g., system prompt, quantization) [[23]](https://arxiv.org/abs/2606.03330v2). We can also measure the evolution in time of a model: we detect changes in LLM APIs from the log probabilities of a single output token [[6]](https://arxiv.org/abs/2512.03816), or from output tokens only [[5]](https://proceedings.mlr.press/v306/chauvin26a.html), and we track live models at [trackllm.net](https://www.trackllm.net/). We conjecture that such measurements are of core interest for an attacker, as she can derive what is at play at the company hosting the model. This provides ground for economic intelligence, and leaks precious information that the company has to defend.

### Postdoc goal

A striking remark when looking at the current types of attacks on AI models is their quantity and apparent independence (see [[20]](https://arxiv.org/abs/2502.05206v6), Fig. 3): each is treated as a separate domain. In addition to this list of attacks, we claim that an audit may be viewed as the leak of a feature from a production model, and must be considered as a potential threat. In that light, clarifications might come from a systematic study of how these attacks relate, with regard to the setup they operate in versus the information gain they permit.

We propose to work on a *hierarchy of attacks*, that will uncover the smallest attacks (in terms of assumptions and scope) and how they might be composed into larger attacks, and so on. This hierarchy will reveal unexplored configurations, where several simple attacks are combined to build richer ones. It will provide the missing formal link between audits and AI security. Our change detection methods give a first example: the same leak is obtained from log probabilities [[6]](https://arxiv.org/abs/2512.03816), then under a weaker assumption, from output tokens only [[5]](https://proceedings.mlr.press/v306/chauvin26a.html).

The postdoc candidate will leverage an algorithmic background to devise this hierarchy, in a parallel to, for instance, the Herlihy hierarchy in distributed algorithms [[14]](https://doi.org/10.1145/114005.102808). We intend to use the notion of *distinguishability* [[4]](https://doi.org/10.1145/3376902) as its backbone, to assess if an attack leaks data permitting strong or weak distinguishability of models. The field of *property testing* will also be related to it.

### Candidate profile

- Advanced machine learning background, and/or theory of machine learning.
- Python coding skills for experiments. AI-based coding experience is a plus.
- A good publication track record is mandatory: at least one A* conference.
- Willingness to collaborate with the Ph.D. students of the group.

### References

1. A. Ajarra and D. Basu. [Efficient active auditing of multi-group fairness with bias probes](https://arxiv.org/abs/2609.40034). *arXiv:2609.40034*, 2026.
2. ANSSI. [Security recommendations for a generative AI system](https://messervices.cyber.gouv.fr/guides/en-security-recommendations-generative-ai-system). Technical report, ANSSI-PA-102, 2024.
3. G. Apruzzese, H. S. Anderson, S. Dambra, D. Freeman, F. Pierazzi, and K. Roundy. [“Real attackers don't compute gradients”: bridging the gap between adversarial ML research and practice](https://doi.org/10.1109/satml54575.2023.00031). In *IEEE SaTML*, pages 339–364, 2023.
4. H. Attiya and S. Rajsbaum. [Indistinguishability](https://doi.org/10.1145/3376902). *Communications of the ACM*, 63(5):90–99, 2020.
5. T. Chauvin, C. Lalanne, E. Le Merrer, J.-M. Loubes, F. Taïani, and G. Trédan. [Token-efficient change detection in LLM APIs](https://proceedings.mlr.press/v306/chauvin26a.html). In *ICML*, pages 13247–13277, 2026.
6. T. Chauvin, E. Le Merrer, F. Taïani, and G. Trédan. [Log probability tracking of LLM APIs](https://arxiv.org/abs/2512.03816). In *ICLR*, 2026.
7. B. Cottier, R. Rahman, L. Fattorini, N. Maslej, T. Besiroglu, and D. Owen. [The rising costs of training frontier AI models](https://arxiv.org/abs/2405.21015). *arXiv:2405.21015*, 2024.
8. M. de Vos, A. Dhasade, J. Garcia Bourrée, A.-M. Kermarrec, E. Le Merrer, B. Rottembourg, and G. Trédan. [Fairness auditing with multi-agent collaboration](https://doi.org/10.3233/faia240604). In *ECAI*, 2024.
9. K. Fukuchi, S. Hara, and T. Maehara. [Faking fairness via stealthily biased sampling](https://doi.org/10.1609/aaai.v34i01.5377). In *AAAI*, pages 412–419, 2020.
10. J. Garcia Bourrée, A. Godinot, S. Biswas, A.-M. Kermarrec, E. Le Merrer, G. Trédan, M. de Vos, and M. Vujasinovic. [Robust ML auditing using prior knowledge](https://proceedings.mlr.press/v267/garcia-bourree25a.html). In *ICML*, pages 18794–18810, 2025.
11. J. Garcia Bourrée, E. Le Merrer, B. Rottembourg, and G. Trédan. [Leveraging imperfect sources to detect fairwashing in black-box auditing](https://doi.org/10.1007/978-3-032-37654-1_24). In *ECML PKDD*, pages 409–426, 2026.
12. A. Godinot, E. Le Merrer, G. Trédan, C. Penzo, and F. Taïani. [Under manipulations, are some AI models harder to audit?](https://doi.org/10.1109/satml59370.2024.00038) In *IEEE SaTML*, pages 644–664, 2024.
13. A. Godinot, E. Le Merrer, C. Penzo, F. Taïani, and G. Trédan. [Queries, representation & detection: The next 100 model fingerprinting schemes](https://doi.org/10.1609/aaai.v39i16.33848). In *AAAI*, pages 16817–16825, 2025.
14. M. Herlihy. [Wait-free synchronization](https://doi.org/10.1145/114005.102808). *ACM Transactions on Programming Languages and Systems*, 13(1):124–149, 1991.
15. E. Le Merrer and G. Trédan. [Remote explainability faces the bouncer problem](https://doi.org/10.1038/s42256-020-0216-z). *Nature Machine Intelligence*, 2(9):529–539, 2020.
16. E. Le Merrer and G. Trédan. [Fade to gray: From black-box to AI-antagonistic audits](https://doi.org/10.1145/3780103). *Communications of the ACM*, 69(8):36–38, 2026.
17. E. Le Merrer, P. Pérez, and G. Trédan. [Adversarial frontier stitching for remote neural network watermarking](https://doi.org/10.1007/s00521-019-04434-z). *Neural Computing and Applications*, 32(13):9233–9244, 2020.
18. E. Le Merrer, B. Morgan, and G. Trédan. [Setting the record straighter on shadow banning](https://doi.org/10.1109/infocom42981.2021.9488792). In *IEEE INFOCOM*, 2021.
19. E. Le Merrer, R. Pons, and G. Trédan. [Algorithmic audits of algorithms, and the law](https://doi.org/10.1007/s43681-023-00343-z). *AI and Ethics*, 4(4):1365–1375, 2024.
20. X. Ma et al. [Safety at scale: A comprehensive survey of large model and agent safety](https://arxiv.org/abs/2502.05206v6). *arXiv:2502.05206v6*, 2025.
21. T. Maho, T. Furon, and E. Le Merrer. [SurFree: a fast surrogate-free black-box attack](https://doi.org/10.1109/cvpr46437.2021.01029). In *CVPR*, pages 10425–10434, 2021.
22. T. Maho, T. Furon, and E. Le Merrer. [Randomized smoothing under attack: How good is it in practice?](https://doi.org/10.1109/icassp43922.2022.9746293) In *IEEE ICASSP*, pages 3014–3018, 2022.
23. G. Richardeau, G. Dashyan, E. Le Merrer, and G. Trédan. [FLIPS: Instance-fingerprinting for LLMs via pseudo-random sequences](https://arxiv.org/abs/2606.03330v2). In *ICML*, pages 38974–38993, 2026.
24. T. Yan and C. Zhang. [Active fairness auditing](https://proceedings.mlr.press/v162/yan22c.html). In *ICML*, pages 24929–24962, 2022.
