---
layout: page
title: Efficient deep learning on FPGA
description: Compact networks and hardware acceleration
importance: 1
category: research
---

Deep networks are often too large and power-hungry for the devices that need them. This line of work makes them small and fast enough to run on reconfigurable hardware.

## RobWDM: near-field sensing for 6G

Near-field sensing with extremely large antenna arrays is computationally heavy: grid searches such as MUSIC are slow, and wavenumber-domain methods use a lot of memory. RobWDM is a hardware-accelerated wavenumber-domain framework built around LightCNN, a compact network designed for FPGA and edge inference.

LightCNN is a 4.7K-parameter convolutional network, over 400 times smaller than the baseline, chosen by a topology search over 192 architectures. Implemented in fixed point with Vivado HLS on an AMD Xilinx ZCU104, it runs with 51 µs latency at 0.157 W, over 70 times faster than on a CPU, with 0.09 m RMSE.

## Where do FPGA accelerators stand?

Our survey in _ACM Transactions on Reconfigurable Technology and Systems_ reviews more than 120 FPGA-based neural network accelerator designs against a matrix of performance and acceleration criteria. It proposes holistic benchmarking criteria and optimization techniques, and demonstrates them on ResNet- and LSTM-based accelerators.

## Publications

- [RobWDM: Hardware-Accelerated CNN Meeting Wavenumber-Domain Method for Robust Near-Field Sensing](https://doi.org/10.1109/wimob70978.2026.11777895), WiMob 2026
- [FPGA-based Deep Learning Inference Accelerators: Where Are We Standing?](https://doi.org/10.1145/3613963), ACM TRETS, 2023
