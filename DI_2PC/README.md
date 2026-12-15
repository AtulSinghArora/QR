# How to analyse stateful device independent adversaries: improved coin flipping and oblivious transfer protocols

Obtaining optimal device independent variants of many information-theoretically secure cryptographic primitives is still an open problem. A glaring example is weak coin flipping (WCF)---a central primitive in (information-theoretic) quantum cryptography. There is a drastic gap between the security of the best known device-*dependent* and the best known device-*independent* weak coin flipping (DI-WCF) protocols. This is likely due to a lack of a general framework to study the security of device-independent protocols. This paper contributes towards filling this gap by proposing a systematic approach to analysing *stateful adversaries*---adversaries that keep state across several rounds of classical interaction. We generalise algebraic techniques introduced in the study of compiled non-local games and show how they can be used to model and obtain concrete bounds for such adversaries by the means of NPA-like hierarchies of semi-definite programmes. We show the practicality of these techniques by analysing the protocols in [ASV24] and, also study new variants that previous techniques could not handle. We obtain complete security proofs (sound against *infinite* dimensional adversaries) establishing DI-WCF protocols with a bias of 0.300, which is lower (better) than the current best [SCA+11] (with bias 0.336) and matches (up to numerical precision) the bias reported by [ASV24] which was proved under certain continuity conjectures (and even so, only held for *finite* dimensional adversaries). As a corollary, our result also yields strong coin flipping (SCF) protocols with improved bias. These protocols rely on *prior self-testing* (initially used for DI-WCF) that we capture algebraically by introducing what we call *ghost operators*. Finally, we employ prior self-testing to obtain better device-independent XOR oblivious transfer protocols (reducing cheating probabilities from the previous best (0.964,0.992) [KST22] to (0.836,0.982)).


### Article

<sub> [ [current](DI_2PC_1v0.pdf) | [arXiv](https://arxiv.org/abs/2612.22955) ] </sub>


| Version | arXiv | Changes | 
| -- | -- | -- |
| [1.0](DI_2PC_1v0.pdf) | v1 | arXiv version |


### Authors


| Name | Affiliation | Email | 
| -- | -- | -- | 
| Atul Singh *Arora* | CQST, IIIT Hyderabad | atul.singh.arora@gmail.com |
| Aryaman Manish *Kolhe* | CQST, IIIT Hyderabad | chasmiccoder@gmail.com |
| Dominik *Leichtle* | University of Edinburgh | dleichtle@perimeterinstitute.ca |
| Rishikesh *Singh* | IISER Mohali | flammarishi@gmail.com |


(Listed alphabetically)

(AI was only used for understanding existing results and for helping us convert hand-drawn diagrams into TikZ)