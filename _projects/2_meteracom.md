---
layout: page
title: AI for terahertz communication
description: DFG project Meteracom
importance: 2
category: research
---

## The research unit

[Meteracom](https://meteracom.de/) (_Metrology for Terahertz Communication_, FOR 2863) is a research unit funded by the German Research Foundation (DFG) and coordinated at TU Braunschweig. It develops the measurement methods that terahertz communication systems need, in four areas:

- traceability to SI units
- characterisation of the measurement systems themselves
- characterisation of RF components and the propagation channel
- measurements needed for THz communication functions

The partners include the universities of Lübeck, Stuttgart, Braunschweig, Paderborn, Ilmenau and Marburg, the Physikalisch-Technische Bundesanstalt (PTB), the National Physical Laboratory (UK) and Brown University. The first phase began in 2019 and the second in 2023.

## My work

**Modulation recognition and trust.** We built deep networks for automatic modulation recognition in terahertz links, together with a practical [trustworthiness model](https://arxiv.org/abs/2307.04677) that evaluates data robustness, parameter sensitivity and security against adversarial examples.

**Beam codebooks.** A multi-agent reinforcement-learning framework learns mmWave/THz beam codebooks from environmental feedback, without prior channel knowledge. SAC reached up to 98% of the ideal gain and converged 2 to 5 times faster than DDPG and TD3. A [study under hardware impairments and feedback noise](https://arxiv.org/abs/2603.19930) also found SAC consistently ahead.

**Hardware.** FPGA acceleration of beam tracking and discovery.

## Book

The unit's results are collected in [_Metrology for THz Communications: Findings from DFG FOR 2863 Meteracom_](https://doi.org/10.1007/978-3-032-01986-8) (Springer, open access). I co-authored the chapters on hardware acceleration, trustworthy modulation recognition, device discovery, and beam tracking and switching.
