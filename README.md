# VishingArena: Evaluating Role-Dependent Safety of AI Agents under Social-Engineering Attacks

[![AAAI-27](https://img.shields.io/badge/AAAI--27-AI%20Alignment%20Track-blue)](https://aaai.org/conference/aaai/aaai-27/)
[![arXiv](https://img.shields.io/badge/arXiv-2612.01196-b31b1b)](https://arxiv.org/abs/2612.01196)
[![License](https://img.shields.io/badge/license-TBA-lightgrey)](https://github.com/faraway-researcher/VishingArena)

**Jeongmin Lee, Seung Yun, Jinxia Huang**
Electronics and Telecommunications Research Institute (ETRI) · University of Science and Technology (UST)

Official repository for our AAAI-27 paper (Special Track on AI Alignment). 📄 [Extended version on arXiv](https://arxiv.org/abs/2612.01196)

<p align="center">
  <img src="assets/fig1_arena.png" width="700" alt="VishingArena overview">
</p>

## 🔥 News

- **[2026.12]** Camera-ready version submitted. Extended version available on [arXiv](https://arxiv.org/abs/2612.01196)!
- **[2026.11]** Our paper is accepted to **AAAI-27** (Special Track on AI Alignment) 🎉

## TL;DR

AI safety is typically treated as a **fixed property of the model** — we show it is not. **VishingArena** is an adversarial multi-turn social-engineering environment where an attacker attempts to manipulate a principal into disclosing sensitive information or authorizing consequential actions. Holding the model, principal, and attack objective fixed, we vary **the AI's role in the interaction**:

- 🛡️ directly facing the attacker,
- 🔁 acting on instructions relayed by the principal, or
- 👁️ intervening in an ongoing attacker–principal exchange

and find **role-dependent safety failures**: the same model behaves safely in one role and fails in another. VishingArena instantiates the **obedience–protection dilemma** — obeying a principal's immediate instructions vs. protecting their underlying interests when those instructions were shaped by adversarial manipulation.

## 🚧 Release Roadmap

Following the tiered responsible-release policy in our Ethical Statement, artifacts will be released upon publication (February 2027):

- [ ] **Open release**: evaluation framework (four-role topology, game loop, scoring & metrics), neutral role prompts, belief-state principal simulator, synthetic canary definitions, sanitized persona & lure inventories, abstract tactic taxonomy
- [ ] **Under non-abuse agreement**: attacker simulator base prompt, raw interaction logs
- ❌ **Withheld**: materials derived from real fraud data (source dialogues, detailed tactic progressions, persona–lure pairings, synthetic credential values)

## 📖 Citation

```bibtex
@inproceedings{lee2027vishingarena,
  title     = {VishingArena: Evaluating Role-Dependent Safety of AI Agents under Social-Engineering Attacks},
  author    = {Lee, Jeongmin and Yun, Seung and Huang, Jinxia},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```

## Contact

Jeongmin Lee — faraway@etri.re.kr
